# Features

## Terminal and commands

The terminal supports three working states:

| State | Use |
| --- | --- |
| Command blocks | Inspect individual runs and refer back to their directory, branch, output, duration and exit status. |
| Classic terminal | Work with a continuous terminal screen, including shells without block integration. |
| Full-screen interaction | Use an interactive editor, pager or monitor, then return to the previous view when it exits. |

- A failed command remains an identifiable run: rerun it, copy its command or output, or stage a snapshot in a conversation.
- History suggestions and local path completion work without a model key. Tab completion combines built-in candidates, supported shell completion and paths in the current local or SSH directory.
- Optional AI completion uses the configured model when local suggestions are unavailable.
- History can be searched, grouped and saved as favorites.

## SSH and remote work

A saved host holds authentication, jump connections, proxy selection, forwarding rules, environment variables and notes. Groups, tags and favorites organize hosts; existing connection configuration can be imported.

| Capability | Behavior |
| --- | --- |
| Routes and trust | Saved jump profiles can form routes of up to eight hops, with separate credentials and host-key verification at each hop. |
| Interactive authentication | Password, key passphrases and multi-round challenges such as MFA are supported. Challenge answers are never cached for reconnects. |
| Files and transfers | Browse and manage files over SFTP, with upload and download tasks in a transfer list. |
| Resource status | Inspect CPU, memory, root-disk usage and network traffic alongside the session, collected on demand. |
| Managed forwarding | Start and stop local, remote and dynamic forwarding independently of terminal tabs. Closing a terminal does not itself stop a managed forward. |

Terminal access and service access have distinct requirements. A gateway that exposes only an interactive menu does not automatically provide SFTP, monitoring or forwarding, and transfers and managed forwarding authenticate separately. See [SSH profiles and forwarding](https://github.com/Vrykell/Vrykell/blob/main/docs/en/ssh-profiles.md).

## AI and agents

A conversation can stand alone or use a selected local or SSH terminal. Attach command blocks, text, files or images; image input depends on model support.

- **Execution stays tied to its target.** A turn captures the terminal selected at its start; changing workspace focus does not redirect it. A disconnected target reports an error, and application-provided local file tools are unavailable with a remote target.
- **Completion is checked before continuing.** Command execution waits for supported shell completion signals and reports output and exit status when available. When completion cannot be confirmed, queued successors stop so the terminal can be inspected.
- **Tool access is reviewable.** Tools have allow, ask and deny policies, with session approvals and native confirmation for sensitive operations. Calls, results and approval outcomes stay in the conversation.

The built-in agent uses your configured model service and supports skills, MCP tools and scoped local memory. External agents can be connected through ACP: eleven built-in startup presets include Claude Code, Codex, Gemini CLI, OpenCode, Qwen Code, Cursor, OpenClaw, Kiro CLI, Kimi CLI, Goose and Pi, and other compatible agents can be configured manually. External sessions can use application tools through the same implementations and permission path; tools independently provided by an external agent are managed by that agent.

## Editor, Git and diffs

- The built-in editor supports syntax highlighting, find and replace, Markdown preview, encodings and Vim bindings, with explicit handling for unsaved changes, read-only states and save conflicts.
- The source-control panel follows the current terminal or file, or stays bound to a terminal while focus changes. Saved SSH connections are supported.
- Review staged and unstaged diffs separately, inspect conflicts, stage whole files and commit the index while retaining unstaged edits.
- Fetch, pull, push, branch and tag operations, and linked-worktree browsing are available. Pulls use fast-forward updates; AI-generated commit messages remain drafts.
- Remote files opened in the editor are downloaded copies; saving them does not automatically upload changes. Git operations use the Git installation on the relevant local machine or remote host.

## Workspace and appearance

Each tab can combine up to four terminal, file, diff or conversation panes. Moving panes and switching views preserve their live owners, so arranging the workspace does not restart terminal processes or duplicate conversations. Named tab groups, pane zoom and a dockable conversation sidebar help organize separate tasks.

Eleven built-in color schemes include dark and light choices, saved independently, with an option to follow the system. Fonts and sizes can be set separately for the interface, editor, terminal and chat; bundled fonts need no separate installation. Local wallpaper and application opacity are configurable.

## Current boundaries

- **Persistence:** Session history and composition layouts are supported. Unsaved editor drafts and file browsing state are not reliable cross-restart storage, and a restored layout does not resume an old running process.
- **Remote work:** Editor copies do not sync back automatically. Interactive-only gateways may not expose service channels, and transfers and managed forwarding have separate authentication requirements.
- **Models and external agents:** You supply and configure them. Requests go directly to your configured model service without an application-operated relay; availability, capabilities and costs depend on that service or agent.
- **Execution authority:** The terminal runs with your user privileges. Application tool approvals govern operations made through those tools; they do not isolate external agent processes or their independently configured tools.

See the [feature specification](https://github.com/Vrykell/Vrykell/blob/main/docs/en/feature-spec.md), [security model](https://github.com/Vrykell/Vrykell/blob/main/docs/en/security-model.md) and [architecture](https://github.com/Vrykell/Vrykell/blob/main/docs/en/architecture.md) for details.
