---
name: advisor-codex
description: Add a Codex (GPT) advisor to the delegate skill's roster for this session. Only load when the user explicitly invokes /advisor-codex; never load automatically.
disable-model-invocation: true
---

Apply this skill only when the user explicitly invoked `/advisor-codex` in this session. Load the delegate skill if you have not, and add this row to its roster.

| Model ID | Effort | Task fit |
| --- | --- | --- |
| `gpt-6.3-astra` | `medium` | Advisor. Also root-cause hypotheses before you act. |

## Run

Save each brief as `<YYYYMMDD-HHMMSS>-<model>.brief.md` in `<home>/.local/state/delegation-log/<git root basename, else working directory basename>/` (create it), with the output beside it as `.out.md`; if any file with that stem exists, append `-2`, `-3` to the stem before launching. Run via `run_command` (`WaitMsBeforeAsync: 500`; wait until all parallel advisors finish before integrating) in the current shell's syntax (bash or PowerShell):

`codex exec -m <model> -c model_reasoning_effort="<effort>" -s read-only -o <out> -`, brief on stdin (UTF-8).

- Codex needs network access and writes under the user's home directory; in a sandboxed session, run this command outside the sandbox. In non-login bash, resolve `codex` if it is not on `PATH`. Outside a git repo, add `--skip-git-repo-check`.
- State in the brief that the advisor answers by itself without delegating and leaves every file unchanged.
- A nonzero exit status or an empty `<out>` means the run failed.

After integrating, append one line to `outcomes.md` in that directory: time, your model, advisor, what you adopted or rejected.
