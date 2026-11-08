# Development

## Technology

- **Desktop framework:** Tauri 2.
- **Frontend:** React 19, TypeScript and Vite.
- **Backend:** Rust for PTY handling, stream scanning, SSH/SFTP, the database, the updater and IPC.
- **Terminal:** xterm.js owns VT/ANSI parsing; xterm itself is never shown in the interface.
- **Testing:** Vitest unit tests, Playwright browser regressions and Cargo native tests.

## Repository layout

| Directory | Responsibility |
| --- | --- |
| `src-tauri/` | Rust backend: PTY, `StreamScanner`, SSH/SFTP, database, updater and IPC commands. |
| `src/features/` | Product domains: terminal, SSH, agent, chat, files, settings, workspace, search and session history. |
| `src/platform/` | Tauri IPC, PTY, filesystem and shell platform adapters. |
| `src/core/` | Cross-domain contracts. |
| `src/ui/` | Business-agnostic shared components. |
| `src/i18n/` | User-visible copy catalog. |
| `e2e/` | Playwright browser regressions; `tauri-mock.ts` mocks Tauri and Anthropic. |
| `docs/zh/`, `docs/en/` | Bilingual development documentation. |

Terminal pipeline: PTY output → Rust `StreamScanner` → `SessionController` (command blocks, classic terminal, full-screen interaction) → an offscreen xterm per block → rendered as real DOM. See the [architecture document](https://github.com/Vrykell/Vrykell/blob/main/docs/en/architecture.md).

## Common commands

```bash
npm ci                     # install from the lockfile
npm run dev                # frontend dev server on port 1420
npm run tauri dev          # full desktop app with hot reload
npm run build              # tsc + Vite production build
npx tsc --noEmit           # typecheck only
npm run test               # Vitest unit tests
npm run test:e2e           # Playwright browser tests, default port 1421
npm run check:architecture # import boundaries and IPC command registry
cd src-tauri && cargo test # Rust native tests
```

Build an installer with `npm run tauri -- build`. Package builds are opt-in; ordinary fixes, reviews and behavior verification do not require producing installers.

## Testing requirements

- Every feature gets Vitest unit tests in its owning `__tests__/` directory.
- Interactive features need Playwright browser regressions; assert user-visible behavior, not implementation details.
- Coverage gates: 80% statements, functions and lines; 75% branches.
- Before committing, run `npx tsc --noEmit`, `npm run test` and `npm run check:architecture`.
- Run `npm run test:e2e` for browser interactions and `cargo test` in `src-tauri/` for backend changes.
- The architecture guard checks import direction, view boundaries and the IPC command registry.

## Contribution flow

1. Contribution PRs target **`dev`**; `main` is used by maintainers for integration and version builds.
2. Create a `<type>/<short-description>` branch from current `dev`, using lowercase English and hyphens.
3. Use English commit messages with the agreed prefixes: `feat:`, `fix:`, `test:`, `refactor:` and `docs:`.
4. Read [AGENTS.md](https://github.com/Vrykell/Vrykell/blob/main/AGENTS.md), the [project conventions](https://github.com/Vrykell/Vrykell/blob/main/.agents/skills/vrykell-conventions/SKILL.md) and the [development rules](https://github.com/Vrykell/Vrykell/blob/main/docs/en/development-rules.md) before changing code.
5. Read the [security model](https://github.com/Vrykell/Vrykell/blob/main/docs/en/security-model.md) when touching IPC, rendering paths or third-party integrations.
6. Do not commit credentials, build artifacts or machine-specific paths; dependency changes must refresh third-party notices.

See the [contributing guide](https://github.com/Vrykell/Vrykell/blob/main/CONTRIBUTING.en.md) for the complete process.

## Continuous integration

- Pushes and pull requests run frontend checks and a native dependency security audit.
- A manual full run additionally executes backend tests on Windows, Ubuntu and macOS, browser tests and package builds.
- Browser tests run on Ubuntu; local visual assertions can be affected by platform fonts and window decorations.

See the [CI documentation](https://github.com/Vrykell/Vrykell/blob/main/docs/en/ci.md).

## Documentation and security

- Keep documentation bilingual: Chinese in `docs/zh/`, English in `docs/en/`.
- Code comments are English; user-visible copy is written in English in code and translated through the `src/i18n` catalog.
- For new IPC commands, rendering paths or third-party integrations, review permissions, scopes and input boundaries against the security model.
