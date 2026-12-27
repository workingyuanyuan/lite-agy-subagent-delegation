---
name: advisor-agy
description: Add AGY's built-in advisors (Gemini Carbon and Claude Opus 5.5) to the delegate skill's roster for this session. Only load when the user explicitly invokes /advisor-agy; never load automatically.
disable-model-invocation: true
---

Apply this skill only when the user explicitly invoked `/advisor-agy` in this session. Load the delegate skill if you have not, and add these rows to its roster.

| Model ID | Effort | Task fit |
| --- | --- | --- |
| `Gemini Carbon (Medium)` | in ID | Advisor. |
| `claude-opus-5-5-low` | in ID | Advisor from another model family. It runs on AGY's Claude quota, separate from the Gemini pool, so keep asking it when Gemini quota is exhausted. |

## Run

Give both advisors the same brief and do not mention the other advisor in it.

`Gemini Carbon (Medium)`: `invoke_subagent` with `TypeName: "research"`, `Model: "Gemini Carbon (Medium)"`, `Workspace: "inherit"`, passing the full brief inline in `Prompt` (including any relevant `git diff` or test output). Kill the subagent with `manage_subagents(Action: "kill")` after integrating its review.

`claude-opus-5-5-low`: `invoke_subagent` does not offer Claude models, so use the `agy` CLI. Save the brief as `<YYYYMMDD-HHMMSS>-<model>.brief.md` in `<home>/.local/state/delegation-log/<git root basename, else working directory basename>/` (create it), with the output beside it as `.out.md`; if any file with that stem exists, append `-2`, `-3` to the stem before launching. Run from the project directory via `run_command` (`WaitMsBeforeAsync: 500`) in the current shell's syntax:

`agy --model claude-opus-5-5-low --dangerously-skip-permissions --disable-slash-commands --print-timeout 20m -p "Read the brief at <brief path> and follow it."`, stdin closed (`</dev/null` in bash, `$null | agy ...` in PowerShell; otherwise it can hang), stdout and stderr to `<out>`.

- agy needs network access and writes under the user's home directory; in a sandboxed session, run this command outside the sandbox. In non-login bash, retry with `~/.local/bin/agy` if `agy` is not on `PATH`.
- The command lets agy edit files. State in the brief that the advisor answers by itself without delegating and leaves every file unchanged; in a git repo, check `git status --porcelain` and `git diff` before and after (avoid running concurrent writers in the same workspace while it runs).
- A nonzero exit status, an empty `<out>`, or an `AGY_ERROR` in it means the run failed. Rerun once on a retryable error; on `RESOURCE_EXHAUSTED` treat the advisor as unavailable.

After integrating the Opus review, append one line to `outcomes.md` in that directory: time, your model, advisor, what you adopted or rejected.
