---
name: sol-luna-workflow
description: Run substantial implementation through GPT-5.6 Sol planning, one built-in GPT-5.6 Luna Max worker, and Sol final review when explicitly requested.
---

# Sol -> Luna -> Sol workflow

Use this skill only when the user explicitly invokes `@sol-luna-workflow` in ChatGPT desktop, `$sol-luna-workflow` in Codex CLI or IDE, or clearly asks to activate this named mode. Do not infer it from an ordinary request.

## Required first action

Before planning, editing project code, testing, spawning a worker, or claiming the mode is active, read [references/persistence-protocol.md](references/persistence-protocol.md) completely and use Codex's native file-reading and file-editing tools to persist `sol-luna-workflow`. Do not call Python, Node.js, a shell-specific persistence script, or a subagent for this step.

If persistence or its verification fails, stop and report that the mode was not activated. The file change records the mode for later sessions; apply the same rules immediately in the current session.

## Verify the primary model

Before planning, establish that the primary session is GPT-5.6 Sol:

1. Prefer exposed current-session or runtime metadata.
2. Otherwise inspect only the model- and profile-related keys in applicable project and global Codex configuration, read-only. Do not print or load unrelated configuration, paths, servers, plugins, or secrets. Exact `model = "gpt-5.6-sol"` with no known conflicting project, launcher, or user override is acceptable evidence for a default session.
3. An explicit launcher or user statement that this primary session uses GPT-5.6 Sol is also acceptable evidence.

Report the evidence used and the possibility of a hidden UI or CLI override. If evidence conflicts or remains insufficient, stop before planning or delegation.

## Required workflow

1. Classify the task as `SMALL` or `SUBSTANTIAL`. State a concise plan and acceptance criteria.
2. For `SMALL` work, Sol may implement, validate, and review directly.
3. For `SUBSTANTIAL` work, spawn exactly one built-in `worker` with all of these explicit settings:
   - `model`: `gpt-5.6-luna`
   - `reasoning_effort`: `max`
   - `fork_turns`: `none`
   - task label or task name: `luna_executor`
4. Give the worker a self-contained task containing `GOAL`, `RELEVANT CONTEXT`, `ARCHITECTURAL DECISIONS`, `FILES / COMPONENTS`, `IMPLEMENTATION STEPS`, `CONSTRAINTS`, `ACCEPTANCE CRITERIA`, and `VALIDATION REQUIRED`. Do not rely on full-history inheritance.
5. Sol reviews the changed files or diff, user-visible behavior, validation, security boundaries, and every acceptance criterion. If a weakness is found, send a narrowly scoped correction to that same worker and review again.

Do not use a custom-agent file, an unconfigured worker, a different model, a full-history fork, or overlapping write-heavy agents. If the runtime cannot explicitly start GPT-5.6 Luna Max, report the blocker rather than silently substituting another agent.

At the end, report the size classification, persisted file or files, worker identity/model, validation, Sol review outcome, and any correction loop.
