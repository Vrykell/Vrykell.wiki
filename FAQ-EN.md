# FAQ

## Is Vrykell free and open source?

Yes. The project is licensed under [Apache-2.0](https://github.com/Vrykell/Vrykell/blob/main/LICENSE). Download a package from [Releases](https://github.com/Vrykell/Vrykell/releases) or build from source.

## Which platforms are supported?

Windows, macOS and Linux. See [Releases](https://github.com/Vrykell/Vrykell/releases) for packages and [Getting Started](Quick-Start-EN) for requirements.

## Can I use it without configuring a model?

Yes. The terminal, command blocks, SSH/SFTP, file management, editor and Git features do not require a model. The built-in agent, AI completion and AI commit messages require a configured model service.

## What is the difference between the built-in agent and an ACP agent?

- **The built-in agent** uses the model service URL, key and model configured in settings, and supports skills, MCP tools and scoped local memory.
- **An ACP agent** is a separate process connected through ACP, such as Claude Code, Codex or Gemini CLI. You install and authenticate that agent and can configure its command, arguments, environment and project directory.

Both can use the application's terminal and file tools. Tools independently provided by an external agent are managed by that agent. See [Features](Features-EN).

## Is my data uploaded?

The application does not operate a relay for model requests: requests go directly to the model service you configure, and its retention and training policies apply. Session history, settings and local memory stay on the machine. Diagnostic logs primarily record metadata and redact command text, terminal output and secret payloads. See the [security model](https://github.com/Vrykell/Vrykell/blob/main/docs/en/security-model.md).

## Why does saving a remote file not upload it automatically?

Remote files opened in the editor are downloaded copies; saving does not upload them automatically, which avoids overwriting remote content without confirmation. Use the file panel or an explicit transfer to synchronize changes. See the remote-work notes in [Features](Features-EN).

## Why do some commands not appear as command blocks?

Command blocks rely on shell integration markers (OSC 133/7). Without integration, or with a shell that does not support it, commands are shown in the classic terminal or full-screen interaction instead. Classic mode remains fully usable. See the [architecture document](https://github.com/Vrykell/Vrykell/blob/main/docs/en/architecture.md).

## Why does a second launch not open a new window?

The application runs as a single instance: a second launch forwards its arguments to the running instance, which opens the requested directory or tab instead of starting another process. Use a new tab or pane for side-by-side work.

## How do I report a bug?

Open an issue in [Issues](https://github.com/Vrykell/Vrykell/issues) and include:

- Application version and operating system.
- Reproduction steps.
- Expected and actual behavior.
- Relevant logs or screenshots, with keys, host details and other private information removed.

General questions, workflows and feature discussions belong in [Discussions](https://github.com/Vrykell/Vrykell/discussions).

## How can I contribute?

Contribution PRs target `dev`. Read the [contributing guide](https://github.com/Vrykell/Vrykell/blob/main/CONTRIBUTING.en.md), branch from current `dev`, and run the typecheck, unit tests and architecture check. Interactive changes need browser regressions; backend changes need native tests. See [Development](Development-EN).

## How do updates work?

The application checks for new versions through its updater. Update signatures verify the payload but do not replace operating-system distribution signing or notarization. Packages can also be downloaded manually from [Releases](https://github.com/Vrykell/Vrykell/releases).

## Why does the wiki differ from my installed version?

The wiki and repository documentation follow the development branch and may describe features that are not in a stable release yet. Packages and release notes in [Releases](https://github.com/Vrykell/Vrykell/releases) are authoritative; build from source for the newest changes.

## Where can I ask questions?

- [GitHub Discussions](https://github.com/Vrykell/Vrykell/discussions)
- [Discord](https://discord.gg/ZqKPd5DW)
