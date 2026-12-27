---
name: delegate-codex
description: Add Codex (GPT) subagents to the delegate skill's roster for this session. Only load when the user explicitly invokes /delegate-codex; never load automatically.
disable-model-invocation: true
---

Apply this skill only when the user explicitly invoked `/delegate-codex` in this session. Load the delegate skill if you have not, and add these rows to its roster.

| Model ID | Effort | Task fit |
| --- | --- | --- |
| `gpt-6.2-sol` | `medium` | Review of merge-bound code, yours or a worker's, before you deliver it, including large or risky diffs; non-merged backend work: repro scripts, load tests, one-off tools, backend investigation. |
| `gpt-6.3-astra` | `medium` | End-to-end from-scratch builds, including frontend visuals and 3D interaction; cross-architecture or engine migrations and refactors. |

## Run

Save each brief as `<YYYYMMDD-HHMMSS>-<model>.brief.md` in `<home>/.local/state/delegation-log/<git root basename, else working directory basename>/` (create it), with the output beside it as `.out.md`; if any file with that stem exists, append `-2`, `-3` to the stem before launching. Run via `run_command` (`WaitMsBeforeAsync: 500` for background execution; wait for completion without polling) in the current shell's syntax (bash or PowerShell):

`codex exec -m <model> -c model_reasoning_effort="<effort>" -s <read-only|workspace-write> [-C <worktree>] -o <out> -`, brief on stdin (UTF-8).

- Codex needs network access and writes under the user's home directory; in a sandboxed session, run this command outside the sandbox. In non-login bash, resolve `codex` if it is not on `PATH`.
- Codex follows its own global instructions: state in the brief that the worker does the work itself without delegating and leaves commits to the coordinator.
- A nonzero exit status or an empty `<out>` means the run failed.
- Review through `codex exec` with the diff range in the brief; `codex review` rejects `-m`. Outside a git repo, add `--skip-git-repo-check`.
- Tests that write temp files fail under `read-only`: run them yourself and put the results in the brief.
- A build or migration can take hours: give it its own git worktree and start it detached, recording exit status alongside `<out>` so completion can be verified.

After integrating, append one line per delegation or batch to `outcomes.md` in that directory: time, your model, worker, what you adopted or rejected, acceptance result.
