---
name: delegate-claude
description: Add Claude Code subagents to the delegate skill's roster for this session. Only load when the user explicitly invokes /delegate-claude; never load automatically.
disable-model-invocation: true
---

Apply this skill only when the user explicitly invoked `/delegate-claude` in this session. Load the delegate skill if you have not, and add these rows to its roster.

| Model ID | Effort | Task fit |
| --- | --- | --- |
| `opus` | `high` | Meticulous, verifiable engineering where a missed detail is costly and step-by-step iteration pays off (prefer over native Neon when detail accuracy is the main risk). State the scope limit in the brief: Opus tends to widen the scope. |
| `fable` | `medium` | Breaking a deadlock: unconventional approaches, several alternative solutions, and creative, visual, or architectural leaps. A ship-or-iterate verdict on code that is already good enough. Check the small details of its work. |

## Run

Save each brief as `<YYYYMMDD-HHMMSS>-<model>.brief.md` in `<home>/.local/state/delegation-log/<git root basename, else working directory basename>/` (create it), with the output beside it as `.out.md`; if any file with that stem exists, append `-2`, `-3` to the stem before launching. Run from the worker's directory via `run_command` (`WaitMsBeforeAsync: 500`; wait for completion without polling) in the current shell's syntax (preserve UTF-8 on stdin and `<out>`; on Windows PowerShell 5.1 avoid `>` UTF-16LE mangling, e.g., wrap redirection with `cmd /c`):

`claude -p --model <model> --effort <effort> [--permission-mode bypassPermissions]`, brief on stdin, stdout and stderr to `<out>`.

- For read-only work, say so in the brief and omit `--permission-mode` (leaving Claude Code's configured permissions in effect).
- Use `--permission-mode bypassPermissions` only for workers making authorized changes, consistent with the user's permission preferences.
- Claude Code needs network access and writes under the user's home directory; in a sandboxed session, run this command outside the sandbox. In non-login bash, retry with `~/.local/bin/claude` if `claude` is not on `PATH`.
- Claude Code follows its own global instructions: state in the brief that the worker does the work itself without delegating and leaves commits to the coordinator.
- A nonzero exit status or an empty `<out>` means the run failed.

After integrating, append one line per delegation or batch to `outcomes.md` in that directory: time, your model, worker, what you adopted or rejected, acceptance result.
