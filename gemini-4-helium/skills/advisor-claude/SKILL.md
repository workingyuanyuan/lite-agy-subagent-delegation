---
name: advisor-claude
description: Add a Claude Code advisor to the delegate skill's roster for this session. Only load when the user explicitly invokes /advisor-claude; never load automatically.
disable-model-invocation: true
---

Apply this skill only when the user explicitly invoked `/advisor-claude` in this session. Load the delegate skill if you have not, and add this row to its roster.

| Model ID | Effort | Task fit |
| --- | --- | --- |
| `fable` | `medium` | Advisor. Also a way out when you are stuck, alternative solutions, and a ship-or-iterate verdict on code that is already good enough. |

## Run

Save each brief as `<YYYYMMDD-HHMMSS>-<model>.brief.md` in `<home>/.local/state/delegation-log/<git root basename, else working directory basename>/` (create it), with the output beside it as `.out.md`; if any file with that stem exists, append `-2`, `-3` to the stem before launching. Run from the project directory via `run_command` (`WaitMsBeforeAsync: 500`; wait until all parallel advisors finish before integrating) in the current shell's syntax (preserve UTF-8 on stdin and `<out>`; on Windows PowerShell 5.1 avoid `>` UTF-16LE mangling, e.g., wrap redirection with `cmd /c`):

`claude -p --model <model> --effort <effort>`, brief on stdin, stdout and stderr to `<out>`.

- Claude Code needs network access and writes under the user's home directory; in a sandboxed session, run this command outside the sandbox. In non-login bash, retry with `~/.local/bin/claude` if `claude` is not on `PATH`.
- Claude Code follows its own instructions and permissions, which may allow edits. State in the brief that the advisor answers by itself without delegating and leaves every file unchanged; in a git repo, check `git status --porcelain` and `git diff` before and after (avoid running concurrent writers in the same workspace while it runs).
- A nonzero exit status or an empty `<out>` means the run failed.

After integrating, append one line to `outcomes.md` in that directory: time, your model, advisor, what you adopted or rejected.
