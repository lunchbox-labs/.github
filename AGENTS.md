# Repository guidance

This repository holds the org profile of My Lunchbox and the standards I want agents to follow in the org's repositories. Each repository's `AGENTS.md` links to the guidance that applies and documents its own commands and exceptions. My Lunchbox is the org's display name; its GitHub handle and npm scope are still `lunchbox-labs`.

- [Org profile](profile/README.md): the README that GitHub shows on the org's page. The root README is a brief introduction with a link to the site; describe the repository here, not in either README.
- [Common agent guidance](agent-guidance/common.md): conventions for every repository, this one included. Read it first.
- [Workflows](agent-guidance/workflows.md): GitHub Actions names and defaults for fast checks.
- [Releases](agent-guidance/releases.md): manually started release workflows that publish only when the `publish` box is checked.
- [npm packages](agent-guidance/npm-packages.md): conventions for npm package repositories.
- [Agent tooling](agent-guidance/agent-tooling.md): shared layout for Codex, Claude Code and OpenCode procedures and reviewer roles.
- [Colors](brand/colors.md): the pink, its light and dark theme colors, and how to use them.
- [Voice](brand/voice.md): the communications policy for the org profile, the site and the commits, issues and pull requests behind them.

Write shared guidance as the organization's decisions and the facts an agent cannot find for itself, and leave out general good practice. Keep it broadly applicable within its category; project-specific commands, versions, and exceptions belong in the adopting repository.

For documentation changes, check relative links, that the list above matches the files, and `git diff --check`. This repository currently has no build or test suite.
