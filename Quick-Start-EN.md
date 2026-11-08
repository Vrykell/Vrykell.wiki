# Getting Started

## Requirements

- A Windows, macOS or Linux desktop.
- Building from source requires Node.js **22.12+**, a stable Rust toolchain and your platform's [Tauri desktop build prerequisites](https://v2.tauri.app/start/prerequisites/).
- The built-in agent requires your own model service URL, key and model. A compatible local model service is also supported.

## Download

Download the current stable release from [Releases](https://github.com/Vrykell/Vrykell/releases):

| Platform | Package |
| --- | --- |
| Windows x64 | `.exe` |
| macOS Apple silicon | `.dmg` |
| macOS Intel | `.dmg` |
| Linux amd64 | `.deb` / `.AppImage` |

Update signatures verify updater payloads; they do not replace operating-system distribution signing or notarization.

## Run from source

```bash
git clone https://github.com/Vrykell/Vrykell.git
cd Vrykell
npm ci
npm run tauri dev
```

Frontend-only development:

```bash
npm run dev
```

The default port is `1420`. Build an installer with:

```bash
npm run tauri -- build
```

Package builds are opt-in; use development mode or the test commands when you only need to verify behavior.

## Platform preparation

- **Windows**: C++ build tools, Perl, the system WebView2 runtime and the desktop SDK needed by the native context menu. Native SSH cryptography builds from source.
- **macOS**: command-line development tools, Perl and Make. Native SSH dependencies build from source.
- **Linux**: desktop WebView, GUI and application-indicator development dependencies; see the Tauri prerequisites link above.

## First configuration

### Built-in agent

1. Open **Settings → Model configuration**.
2. Add the model service URL, key and model.
3. Select the active configuration, then choose it in a conversation.

Native Messages, generation and compatible chat-completion interfaces are supported. Requests go directly to the model service you configure; there is no application-operated relay.

### External agents (ACP)

1. Open **Settings → ACP**.
2. Choose a built-in preset, or add a custom startup command, arguments, environment and project directory.
3. Install and authenticate the selected agent.
4. Choose a project folder when opening a conversation; leave it empty to create a folder under the app's private ACP workspace.

Select an execution terminal in the conversation when the agent should use the application's terminal tools. Tools independently provided by an external agent are managed by that agent.

## Updates

The application checks for new versions through its updater. Update signatures verify the payload; they do not replace operating-system distribution signing or notarization. You can also download packages manually from [Releases](https://github.com/Vrykell/Vrykell/releases).

## Next

- [Features](Features-EN)
- [FAQ](FAQ-EN)
- [SSH profiles and forwarding](https://github.com/Vrykell/Vrykell/blob/main/docs/en/ssh-profiles.md)
- [Application tools for external agents](https://github.com/Vrykell/Vrykell/blob/main/docs/en/application-tools.md)
