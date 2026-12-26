# Agent tooling conventions

Repositories that add contributor procedures or reviewer roles for Codex, Claude Code and OpenCode share one layout, so each procedure has a single source and each tool only registers it.

## Layout

- Write each procedure once in `.agents/skills/<procedure>/SKILL.md`, where Codex and OpenCode discover it. That file is canonical; adapters point to it and add only the no-edit instruction.
- Claude Code reads skills from `.claude/skills`, so add a forwarder at `.claude/skills/<procedure>/SKILL.md` whose body is: "Read `.agents/skills/<procedure>/SKILL.md` from the repository root and follow it." OpenCode scans that folder too and lists the procedure twice, which is harmless while the forwarder points at the canonical file.
- Register a named role, such as a reviewer, with one thin adapter per tool: `.codex/agents/<role>.toml`, `.claude/agents/<role>.md` and `.opencode/agents/<role>.md` (with `mode: subagent`). The adapter body is: "Read `.agents/skills/<procedure>/SKILL.md` from the repository root and follow it. Report findings without editing files." A role may share its procedure's name or use its own.
- Give a role's skill, forwarder and adapters the same `description`. Each tool uses it to decide when the role applies, so the copies are required and must stay identical.
- Keep instructions in `AGENTS.md`. A `CLAUDE.md`, where a repository has one, contains only `@AGENTS.md`.
- In `AGENTS.md`, document only the repository's routing (which changes go to which role) and its exceptions, and link here for the mechanics.

## Reviewer permissions

- Claude Code adapters set `tools: Read, Glob, Grep`.
- OpenCode adapters deny everything except reading and searching:

  ```yaml
  permission:
    "*": deny
    read: allow
    glob: allow
    grep: allow
    list: allow
  ```

- Sandbox and approval settings in a Codex custom agent file don't override the parent; a reviewer inherits the parent session's settings. Not editing is an instruction, not an enforced boundary. When a review must be read-only, run the parent session with a read-only sandbox.
- Claude Code and OpenCode reviewers cannot run checks, so give them the diff, test output, screenshots and runtime evidence they need.
