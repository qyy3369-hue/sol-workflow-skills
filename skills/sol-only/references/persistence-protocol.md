# Project execution-mode persistence protocol

Persist the invoked mode before doing mode-governed project work. Use Codex's native file tools so the procedure works without an external runtime on macOS, Linux, Windows PowerShell, and WSL.

## Managed markers

Use exactly one block delimited by:

```text
<!-- codex-execution-mode:start -->
...
<!-- codex-execution-mode:end -->
```

Never alter user-authored content outside this managed block. If a target has unmatched markers, nested markers, or another ambiguity that prevents a safe replacement, leave it unchanged and report failure.

## Resolve the project root

Use the repository root when the workspace is a Git repository. If Git is unavailable or there is no repository root, use the current workspace folder. Do not change configuration to resolve a root.

## Discover instruction targets

Use this order:

1. Existing `AGENTS.override.md` in the project root.
2. Existing `AGENTS.md` in the project root.
3. An existing fallback filename listed by the applicable project or global `project_doc_fallback_filenames`; inspect only that key, read-only, without printing unrelated configuration.
4. The first existing common agent-guidance file among `.agents.md`, `CLAUDE.md`, `GEMINI.md`, and `.github/copilot-instructions.md`.
5. Otherwise create `AGENTS.md` in the project root.

When step 4 selects a non-Codex-standard file, update that file and also create a root `AGENTS.md` containing the managed block plus:

```text
<!-- codex-execution-mode:bridge-target:relative/path/to/file -->
```

If an existing `AGENTS.md` contains this bridge marker, update both the valid in-project bridge target and `AGENTS.md`. Refuse absolute paths, parent traversal, symlinks, missing bridge targets, or targets outside the project root.

## Render the selected mode

For `sol-only`, use:

```text
<!-- codex-execution-mode:start -->
## Active Codex Execution Mode: Sol-only

For this project, keep planning, implementation, testing, debugging, and final review in the primary GPT-5.6 Sol thread. Do not spawn, delegate to, or use any subagent or parallel agent unless a later explicit user instruction overrides this mode.

Before claiming this mode is active, establish that the primary session is GPT-5.6 Sol from exposed runtime metadata, an exact applicable Codex model configuration with no known conflicting override, or an explicit launcher or user statement. Report the evidence used and note that a hidden UI or CLI override can supersede static configuration. If evidence conflicts or remains insufficient, stop and ask the user to switch to GPT-5.6 Sol.
<!-- codex-execution-mode:end -->
```

For `sol-luna-workflow`, use:

```text
<!-- codex-execution-mode:start -->
## Active Codex Execution Mode: Sol -> Luna -> Sol

For this project, GPT-5.6 Sol owns architecture, the concise plan, acceptance criteria, and final review. Small work may remain in Sol. For substantial implementation, Sol must delegate bulk implementation and routine validation to exactly one built-in `worker` explicitly configured with `model = "gpt-5.6-luna"`, `model_reasoning_effort = "max"`, `fork_turns = "none"`, and task label `luna_executor`; then Sol must inspect the diff and results and return narrowly scoped corrections to that same worker when needed. Do not use an unconfigured worker, a full-history fork, a custom-agent file, or overlapping write-heavy agents. A later explicit user instruction overrides this mode.

Before claiming this mode is active, establish that the primary session is GPT-5.6 Sol from exposed runtime metadata, an exact applicable Codex model configuration with no known conflicting override, or an explicit launcher or user statement. Report the evidence used and note that a hidden UI or CLI override can supersede static configuration. If evidence conflicts or remains insufficient, stop and ask the user to switch to GPT-5.6 Sol.
<!-- codex-execution-mode:end -->
```

## Replace, verify, and report

- Replace all complete older managed blocks in each selected target with exactly one selected block; do not append a second block.
- Preserve the target's existing newline style when practical and keep a final newline.
- Re-read every written target. Confirm one start marker, one end marker, the selected mode heading, and unchanged surrounding content.
- If any write or verification fails, do not claim activation and do not begin mode-governed work.
- Report the project root, every updated or created file, and whether the operation was an append, replacement, bridge update, or creation.
