# Vrykell Wiki

**A terminal workbench for development and remote operations.**

Vrykell organizes development and remote work around live shell sessions: each command keeps its directory, output and result; SSH hosts, files, resource status and forwarding are managed in one place; and a conversation can explicitly select a local or remote terminal as its execution target.

<img src="https://raw.githubusercontent.com/Vrykell/Vrykell/main/docs/images/hero-workspace-en.png" width="100%" alt="Source code, a build terminal and an agent conversation in one workspace" />

## Start here

| I want to | Go to |
| --- | --- |
| Install and configure the app | [Getting Started](Quick-Start-EN) |
| Understand the terminal, SSH, agents, editor and Git | [Features](Features-EN) |
| Build from source, test or contribute | [Development](Development-EN) |
| Check common questions | [FAQ](FAQ-EN) |
| Download a package | [Releases](https://github.com/Vrykell/Vrykell/releases) |
| Ask a question or share a workflow | [Discussions](https://github.com/Vrykell/Vrykell/discussions) |

## Core capabilities

- **Command blocks.** Each run keeps its working directory, branch, output, duration and exit status; classic terminal and full-screen interaction are also supported.
- **SSH and remote work.** Saved hosts, routes of up to eight hops, interactive authentication, SFTP, resource status and managed forwarding.
- **AI and agents.** Use your own model service or connect 20+ external agents through ACP; each turn keeps the terminal selected at its start.
- **Editing and review.** The built-in editor, file diffs and Git panel follow the local or SSH environment; each tab can combine up to four panes.
- **Workspace.** Named tab groups, pane zoom, a dockable conversation sidebar, session history and layout restoration.

## Current release

The current stable release is **0.1.8**; see [Releases](https://github.com/Vrykell/Vrykell/releases) for the latest packages. The wiki and repository documentation follow the development branch and may be ahead of a packaged release.

## Authoritative documentation

This wiki is a quick guide. The repository's `docs/` directory is the authoritative description of behavior and implementation:

- [Feature specification and test checklist](https://github.com/Vrykell/Vrykell/blob/main/docs/en/feature-spec.md)
- [SSH profiles and forwarding](https://github.com/Vrykell/Vrykell/blob/main/docs/en/ssh-profiles.md)
- [Application tools for external agents](https://github.com/Vrykell/Vrykell/blob/main/docs/en/application-tools.md)
- [Security model](https://github.com/Vrykell/Vrykell/blob/main/docs/en/security-model.md)
- [Architecture](https://github.com/Vrykell/Vrykell/blob/main/docs/en/architecture.md)

[简体中文](Home)
