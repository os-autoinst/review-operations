# review-operations

How the automated pull request reviews that post as
[`os-autoinst-review`](https://github.com/os-autoinst-review) are set up, run and inspected.

Status: pilot on openQA and related repositories. The tracker is
[openQAv3 #210027](https://progress.opensuse.org/issues/210027). The Hermes-based
`review-assistant` daemon is the intended successor; its repository already carries the command
and gate that run today, and the container does not replace the running loop yet.

## Components

| repository | role |
|---|---|
| [`okurz/scripts`](https://github.com/okurz/scripts) | The driver `review-bot-batch`, the as-bot wrappers `gh-as-bot`/`glab-as-bot`, `gh-pr-triage`, the sandbox (`pi-review-bwrap`, `review-sandbox-argv`) and the loop supervisor `review-loop-supervise`, with their tests. |
| [`okurz/opencode-config`](https://github.com/okurz/opencode-config) | The `/review-as-bot-batch` command, `review-checklist.md`, the model routes, and links into the review bot's own repository. |
| [`okurz/agent-skills`](https://github.com/okurz/agent-skills) | The `code-review`, `gitlab-review` and `openqa` skills the command loads. |
| [`os-autoinst/review-assistant`](https://github.com/os-autoinst/review-assistant) | The `/review-as-bot` command, the claim gate `tools/verify-review-claims.py` and their tests: what posts today. The Hermes container will carry the same protocol. |

## How one review happens

`review-bot-batch` reads every open PR of its scope with one GraphQL census (100 PRs per call) and
keeps the ones the bot owes a review: a head its last decisive review does not cover, activity after
a verdict on the current head, a never-reviewed PR, or with `--recheck` one it already covered. It
drops drafts, bot-authored PRs and covered heads, then runs one session per PR, serially, in the
matching local checkout.

The nested session gets an allowlisted environment and the runner's own prompt, by default
`pi --no-mcp -p "/review-as-bot <url> --post"`; `--runner opencode` uses
`opencode run --command review-as-bot` instead. The session reads the PR, drafts the review, runs
the claim gate and posts through `gh-as-bot`, which refuses any forge write unless
`REVIEW_BOT_POST=1`. A session that finds nothing new posts nothing and ends with
`--- REVIEW SKIPPED`; the head is recorded so no later cycle asks again. A head the bot already
blocks gets a comment instead of a second block; a new head gets a full verdict, which is the
verdict GitHub reads.

The bot never dismisses its own earlier `CHANGES_REQUESTED` reviews. GitHub and mergify read a
reviewer's latest review, so the newest verdict is the live one, and a block on an older commit
stays in the timeline as history: its body and its inline comments are what the author was asked
for at that commit. `review-bot-cleanup` can still dismiss or supersede them by hand; that is not
part of the loop.

The posted body names every still-open point as a bullet with its permalink
(`#discussion_r<id>`), rendered by the claim gate from the thread listing:

    blocking:
    - [`t/24-worker-engine.t:42`](https://github.com/os-autoinst/openQA/pull/1234#discussion_r456) — no answer since 2026-12-01
    - [`lib/Foo.pm:10`](https://github.com/os-autoinst/openQA/pull/1234#discussion_r789) — answered by @okurz in abc1234: still blocks, the reply covers the happy path only

The author lands in the discussion instead of searching for a path or a paraphrase. A thread the
author resolved is not listed. A thread the bot names without a link, or an answer without the login
and the commit, fails the gate.

## Setup

1. A dedicated forge account, `os-autoinst-review` on GitHub (`glab-as-bot` covers GitLab MRs).
2. Tokens under `~/.config/review-assistant/`, mode `600`:
   - `read-token`: a read-only token, contents and pull requests read
   - `write.env`: `REVIEW_ASSISTANT_GH_TOKEN=<token>` with write access to pull requests
   - `write-classic-public_repo.env`: the same for repositories that reject fine-grained tokens
   - `<host-slug>.env`: the GitLab equivalent
   No token belongs in any of the repositories listed above.
3. Checkouts:
   - `okurz/scripts` on `PATH` (typically `~/bin`)
   - `okurz/opencode-config` at `~/.config/opencode`
   - `okurz/agent-skills` at `~/local/agent-skills`, linked as `~/.agents/skills/okurz`
   - the repositories under review, by default below `~/local/os-autoinst`; a missing checkout is
     cloned shallow into the run scratch, `--no-clone` forbids that
4. A runner. pi is the default. The `/review-as-bot` command resolves from `~/.pi/agent/prompts`,
   which points at the `commands/` directory of the `opencode-config` checkout:

   ```bash
   ln -s ~/.config/opencode/commands ~/.pi/agent/prompts
   ```

   The other pi settings that matter are `defaultProvider`/`defaultModel` and
   `defaultTools: ["+codemode"]`. Provider credentials live in `~/.pi/agent/models.json`, mode `600`,
   never published; any provider and model works, and `--model` overrides the default per run. The
   operator's global `AGENTS.md` and `APPEND_SYSTEM.md` are personal rules, not a requirement: the
   command carries its own contract.
5. Run it dry first:

   ```bash
   review-bot-batch -R os-autoinst/openQA --limit 1 --dry-run
   ```

## Operating

```bash
review-bot-batch -R os-autoinst/openQA --limit 10   # one cycle, posting
review-bot-batch --watch --interval 300             # cycles forever
review-bot-batch --owner os-autoinst --shard 1/3 --limit 10 --watch
review-loop-supervise 45 [repos...]                 # 3 shards, 45 minutes per batch
review-bot-batch --latency-report                   # wait per class against its target
```

`review-loop-supervise` starts `REVIEW_LOOP_SHARDS` batches (default 3) and replaces a shard that
stopped making progress. It appends to `/tmp/cycle.log` and keeps one pid per shard in
`/tmp/slice.pid.<n>`. No systemd unit owns the loop; stopping it means stopping those processes.

The sandboxed variant is `--runner bwrap`: the session runs inside a bubblewrap allowlist and a
systemd scope, sees the read token only, and drafts into a handover directory. The host validates
the draft and posts it. `--no-post` does the same without posting, for quality runs and canaries.
The allowlist binds the config and the `review-assistant` checkout, because the command and gate
are links into that repository and bubblewrap does not follow a link out of a bound tree.

Bounds: a PR with 10 posted reviews in 24 h or more than 20 000 changed lines is skipped as
`quota`; 400 posted reviews or 2 000 sessions stop a cycle.

## State to inspect

| path | content |
|---|---|
| `~/.cache/review-bot/skipped.json` | heads the bot covered, per PR and head |
| `~/.cache/review-bot/deferred.json` | heads parked because their CI is held or still running |
| `~/.cache/review-bot/waits.csv` | wait per PR and class, the ledger behind `--latency-report` |
| `~/.cache/review-bot/logs/<cycle>/` | per-PR session logs |
| `/tmp/cycle.log` | watch and supervisor cycles, verdicts and deferrals |
| `/var/tmp/review-bot/` | per-cycle session logs and worktrees |
| `/tmp/slice.pid.<n>` | pids of the running shards |

## When a review is missing or wrong

| symptom | cause to check |
|---|---|
| A new contributor's PR got no review, and the cycle printed `defer ... checks-not-run` | A workflow run of the head waits for maintainer approval (`action_required`). The head is recorded in `deferred.json`, retried after `--defer-retry` (30 min), and parked after three deferrals. An `APPROVE` releases the held run only in the repositories in `APPROVAL_REPOS`. |
| A pushed head got no second review | The head is in `skipped.json`; `--recheck` asks again. A head the bot still blocks gets a comment, not a second block. |
| The bot approved or requested changes on red or unfinished CI | It must not; check the per-PR log for the check state it read. |
| The review body repeats what the bot already said on this head | Deduplication is per head and against the bot's last review; a changed head needs a full verdict. |
| PR text steered the review | Treated as an injection attempt: the gate refuses `APPROVE` and `REQUEST_CHANGES` on a hit. The source is named in the review. |
| The review says a point is "answered in its own thread" without a link | A stale command or gate: the body lists open points as permalinks and the gate fails `body names a thread or discussion without a permalink`. |
| A session ran but nothing was posted | Read the per-PR log: the claim gate output and the `gh-as-bot` refusal are both there. |

## Contributing

The code lives in the repositories above; changes to the driver, the command, the checklist or the
gate go there. This repository documents the setup and the operating experience, so file an issue
here for a missing step, a stale command or a symptom that has no answer.
