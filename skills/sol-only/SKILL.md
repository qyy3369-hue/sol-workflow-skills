---
name: sol-only
description: Keep a project's planning, implementation, testing, debugging, and review in the primary GPT-5.6 Sol thread when explicitly requested.
---

# Sol-only execution mode

Use this skill only when the user explicitly invokes `@sol-only` in ChatGPT desktop, `$sol-only` in Codex CLI or IDE, or clearly asks to activate this named mode. Do not infer it from an ordinary request.

## Required first action

Before planning, editing project code, testing, or claiming the mode is active, read [references/persistence-protocol.md](references/persistence-protocol.md) completely and use Codex's native file-reading and file-editing tools to persist `sol-only`. Do not call Python, Node.js, a shell-specific persistence script, or a subagent for this step.

If persistence or its verification fails, stop and report that the mode was not activated. The file change records the mode for later sessions; apply the same rules immediately in the current session.

## Verify the primary model

Establish that the primary session is GPT-5.6 Sol before continuing:

1. Prefer exposed current-session or runtime metadata.
2. Otherwise inspect only the model- and profile-related keys in applicable project and global Codex configuration, read-only. Do not print or load unrelated configuration, paths, servers, plugins, or secrets. Exact `model = "gpt-5.6-sol"` with no known conflicting project, launcher, or user override is acceptable evidence for a default session.
3. An explicit launcher or user statement that this primary session uses GPT-5.6 Sol is also acceptable evidence.

Report which evidence was used. Static configuration may be superseded by a hidden UI or CLI override. Invoking this mode alone is not model evidence. If evidence conflicts or cannot establish Sol, stop and ask the user to switch to GPT-5.6 Sol.

## Current-session rules

- Keep planning, implementation, testing, debugging, and final review in the primary thread.
- Do not spawn, delegate to, or use any subagent or parallel agent.
- A later explicit user instruction overrides this mode; follow the newer instruction and persist another named mode when it is explicitly activated.

At the end, report the persisted instruction file or files, the model evidence, and that no subagent was used.
