# Fork: deepseek-harness edition

- **Upstream:** [erkamyaman/sleepytoken](https://github.com/erkamyaman/sleepytoken)
- **Pinned at:** commit [`069388870cdc2872d92fd074b396fa1f3529e5a7`](https://github.com/erkamyaman/sleepytoken/commit/069388870cdc2872d92fd074b396fa1f3529e5a7) (`main`, 2026-12-12 21:58 +0300)
- **This fork:** first-class [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (dsh) support and a local-first default pool.

## What changed vs upstream

1. **New `dsh` agent builtin** (`src/agents.rs`). sleepytoken detects `dsh` on `PATH` and runs it
   as an overnight builder with:

   ```
   dsh --profile headless --permission-mode workspace-write --approval-policy never {prompt}
   ```

   - `--profile headless` is dsh's one-shot mode: one task in, final answer out, exit code 0 on
     completion. It opens no ports and leaves nothing running.
   - `--permission-mode workspace-write` sandboxes file writes to the task's own worktree
     (seatbelt/bwrap/Landlock, per dsh's local sandbox provider).
   - `--approval-policy never` rejects any tool call that would pause for a human, so an
     unattended run can never escalate past the sandbox. This is not a yolo mode; compare
     upstream's `gemini --approval-mode yolo` or `qwen --yolo` rows.
   - The shipped headless profile reads credentials from the launch environment, then
     `<cwd>/.env`, then `$DSH_HOME/.env`; nothing is read from any GUI credential store.
   - Limit detection: the common patterns already catch rate-limit/429 replies; this builtin
     adds `insufficient balance` (DeepSeek API's out-of-credit error). dsh reports failures as
     `dsh: <code>: <message>` on stderr, which sleepytoken's merged run log already captures.
   - dsh sessions persist under `~/.dsh/sessions/` (`$DSH_HOME` overrides), one directory per
     project and session, as append-only JSONL (`.jsonl`, or Zstandard-compressed `.jsonl.zstd`
     by default).

2. **dsh session mining** (`src/sources/sessions.rs`, `src/util.rs`). dsh session logs are now an
   idea source:

   - `.zstd` files are decompressed (upstream only handled `.zst`).
   - dsh's namespaced events are parsed directly: `user/message` events with
     `data.source.kind == "user"` become idea candidates (plugin/goal/subagent and other
     synthetic sources are skipped, so machine text is never mined as your ideas), and the latest
     `assistant/message` text is recorded as how the session ended. The working directory comes
     from `workspace-root/change` events, so ideas still attach to their repository.
   - sleepytoken's own overnight prompts (`[SCHEDULED TASK ...]` and friends) are detected in dsh
     sessions too, so its own runs are never re-mined as ideas.

3. **Local-first default pool** (`src/init.rs`). The config that `sleepytoken init` writes now
   disables the vendor-cloud CLIs (claude, codex, gemini, agy, grok, cursor, copilot, amp, droid)
   with `[agents.<name>] enabled = false` blocks and a comment explaining why: with a local-only
   pool, your mined notes and sessions never leave the machine overnight. Endpoint-agnostic
   agents (dsh, opencode, qwen, goose, crush, aider) stay enabled and follow their own provider
   configuration. Re-enable any agent by deleting its block or setting `enabled = true`, for
   example if you run it behind a local proxy. This only affects newly generated configs;
   existing configs are untouched.

4. **README** (this file and the fork note at the top of [README.md](README.md)).

Nothing else differs from the pinned upstream commit. Upstream issues and PRs stay upstream;
this fork does not send them anything.

## Pointing dsh at a local endpoint

The headless profile resolves the DeepSeek route's base URL from `baseURL` config, then
`$DEEPSEEK_BASE_URL` (from the launching environment or `$DSH_HOME/.env`), then the public API,
and its API key from `$DEEPSEEK_API_KEY`. The base URL must be a Messages-compatible root
(HTTP(S), no credentials in the URL). For other providers and hand-declared gateways, dsh mounts
the `dsh-llm-pi-ai` adapter, which routes through pi-ai's provider catalogs. See
`packages/llm/llm-deepseek/README.md` and `packages/llm/llm-pi-ai/README.md` in the
deepseek-harness repo for the exact knobs, and `packages/bundle/headless/README.md` for the
headless profile's credential rules.

A minimal local setup exports the endpoint before the night run, for example in
`~/.dsh/.env` (which the headless profile reads):

```
DEEPSEEK_BASE_URL=http://127.0.0.1:8000   # your Messages-compatible gateway
DEEPSEEK_API_KEY=local-not-needed
```

Check that your local server actually speaks the Messages API (`/v1/messages`); plain
OpenAI-chat-completions-only servers need a gateway or the pi-ai route instead.

## Running

```
sleepytoken init          # writes the local-first config; dsh is used when found on PATH
sleepytoken night         # or: sleepytoken night --agents dsh
```

Verify a one-shot dsh run by hand first:

```
dsh --profile headless "say hello"
```

Exit code 0 means the task completed; 1 means it aborted or errored, with `dsh: <code>:
<message>` on stderr.
