---
name: delegate
description: Delegate work to subagents when it saves context or improves quality — large merge-bound implementation, performance or size optimization, mechanical edits, exploration, media inspection, or when the user says they are away.
---

User instructions override this skill. Delegate only when checking the result costs less than doing the work. Do not delegate evidence-backed research reports, or a chain of dependent steps that fits in your context. Treat every result as unverified.

## Roster

This roster is for a Gemini 4 Neon main agent. If you are another model, tell the user this skill has no roster for you and do not apply it. If you were invoked as a subagent, do not delegate further or consult advisors; complete your assigned task yourself.

| Model ID | Effort | Task fit |
| --- | --- | --- |
| `Gemini Neon (Medium)` | in ID | Merge-bound code too large for your context. Write other merge-bound code yourself. Performance and size optimization (speed, binary or bundle size) that takes long measured iteration: give it a benchmark it can run and `Workspace: "branch"`; it may run for hours. |
| `Gemini Helium (Medium)` | in ID | Fast codebase exploration and media or document inspection (audio/video, images, PDFs). Mechanical edits (renames, format conversion, boilerplate, tests that follow examples), bulk text or data passes, and code that will not be merged (repro scripts, data scripts, one-off tools) — only when a test, build, or script can check the result. |

## Advisors

With no Advisor row, skip this section. Ask advisors in parallel and read-only, and wait until all parallel advisors finish before integrating. Do not send an advisor implementation work unless another row lists it for that.

Before building from a new design (a new project, feature, or redesign; not small changes), ask every advisor. Report adopted points and disagreements to the user, and build only after the user decides the disagreements (in away mode, you decide them).

## Away mode

Off by default. It starts only when the user says they are away or going to sleep, and ends with their next message.

While it is on, do not stop or call `ask_question` for the user: keep going until the task is done. Put each question you would have asked them to every advisor, weigh the answers against what the user has told you and the evidence you have, and decide as the user most likely would; where advisors or workers disagree, the choice is yours. With no advisor reachable, decide alone. Leave for the user only a step that cannot be undone or that needs something only they have, such as a sign-in, and do the rest. In your final report, list each decision made for the user: the question, each advisor's position, your choice and why.

## Run

Rows without their own Run section use `invoke_subagent`. Always pass `Model` explicitly from the table, pass the full brief inline in `Prompt` (not a file path outside the workspace), and wait for completion without polling.

- Pure read-only inspection, media reading, or advice: `TypeName: "research"`, `Workspace: "inherit"`. It has `read_file` and read-only `run_command`, but cannot write files or run checks that write caches or temp files; run those checks yourself and include the output in the brief.
- Write-capable work, or read-only checks that must run commands writing temp files: `TypeName: "self"`. Use `Workspace: "branch"` for parallel writers in a git repository (merge or apply verified changes from the returned `workspaceUris` before calling `manage_subagents(Action: "kill")`, which deletes the worktree), or `Workspace: "inherit"` for a single writer while you do not edit its files (forbid file edits in the brief when read-only).

## Brief and integrate

Give each worker its objective, necessary context without your preferred answer, write scope, deliverable, and an acceptance check it can run itself (test, build, or script; for exploration or media inspection, verifiable file/line pointers or timestamps). Require it to do the work itself without delegating or committing, state at the top any tool failure, incomplete work, or change of method, and say "unknown" rather than invent sources, numbers, or dates.

Run write-capable workers without asking the user. While a writer runs in the shared workspace, do not edit its files; give parallel writers separate git worktrees. For a batch of similar briefs, run and check one before the rest. When a worker or advisor is unavailable (quota, login, or tool error), stop sending to it, tell the user once, and continue without it; all Gemini models share one AGY quota pool, so do not fall back to another Gemini model (such as Hydrogen) when that pool is exhausted.

Discard conclusions behind a failure notice. Check only the review points you adopt; verify implementations by diff and the acceptance check, and verify claims such as "unchanged", names, or counts before acting on them. When two workers' findings disagree, report the disagreement instead of picking or blending, unless away mode is on. For insufficient results, first make sure the worker could run the acceptance check, then clarify the brief via `send_message`. Use only the efforts in the roster; when a clearer brief does not fix it, take over. Kill finished native subagents with `manage_subagents(Action: "kill")` after integrating their work.
