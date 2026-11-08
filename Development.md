# 开发与测试

## 技术栈

- **桌面框架：** Tauri 2。
- **前端：** React 19、TypeScript、Vite。
- **后端：** Rust，负责 PTY、流扫描、SSH/SFTP、数据库、更新器和 IPC。
- **终端：** xterm.js 负责 VT/ANSI 解析；xterm 本身不显示在界面上。
- **测试：** Vitest 单元测试、Playwright 浏览器回归测试、Cargo 原生测试。

## 代码结构

| 目录 | 职责 |
| --- | --- |
| `src-tauri/` | Rust 后端：PTY、`StreamScanner`、SSH/SFTP、数据库、更新器、IPC 命令。 |
| `src/features/` | 业务域：终端、SSH、Agent、对话、文件、设置、工作区、搜索、会话历史等。 |
| `src/platform/` | Tauri IPC、PTY、文件系统和 Shell 的平台封装。 |
| `src/core/` | 跨功能域的契约。 |
| `src/ui/` | 与业务无关的共享组件。 |
| `src/i18n/` | 界面文案目录。 |
| `e2e/` | Playwright 浏览器回归测试，`tauri-mock.ts` 模拟 Tauri 和 Anthropic。 |
| `docs/zh/`、`docs/en/` | 双语开发文档。 |

终端主链路：PTY 输出 → Rust `StreamScanner` → `SessionController`（命令块、经典终端、全屏交互三种场景）→ 每个命令块独立的离屏 xterm → 以 DOM 呈现。详见[架构文档](https://github.com/Vrykell/Vrykell/blob/main/docs/zh/architecture.md)。

## 常用命令

```bash
npm ci                    # 按锁文件安装依赖
npm run dev               # 前端开发服务器，端口 1420
npm run tauri dev         # 启动完整桌面应用
npm run build             # tsc + Vite 生产构建
npx tsc --noEmit          # 只做类型检查
npm run test              # Vitest 单元测试
npm run test:e2e          # Playwright 浏览器测试，默认端口 1421
npm run check:architecture # 导入边界和 IPC 命令注册表检查
cd src-tauri && cargo test # Rust 原生测试
```

构建安装包使用 `npm run tauri -- build`。发布包构建是按需操作，普通的修复、评审或行为验证不需要生成安装包。

## 测试要求

- 每个功能都要在所属的 `__tests__/` 目录中提供 Vitest 单元测试。
- 交互功能需要 Playwright 浏览器回归测试；测试断言用户可见行为，而不是实现细节。
- 覆盖率门槛：语句、函数和行 80%，分支 75%。
- 提交前至少运行 `npx tsc --noEmit`、`npm run test` 和 `npm run check:architecture`。
- 涉及浏览器交互时运行 `npm run test:e2e`；涉及后端时在 `src-tauri/` 中运行 `cargo test`。
- 架构检查同时验证导入方向、视图边界和 IPC 命令注册表。

## 贡献流程

1. 贡献 PR 以 **`dev`** 为目标分支；`main` 由维护者用于版本构建和集成。
2. 从当前 `dev` 创建 `<type>/<short-description>` 分支，使用小写英文和连字符。
3. 提交信息使用英文和约定前缀：`feat:`、`fix:`、`test:`、`refactor:`、`docs:`。
4. 改动前阅读 [AGENTS.md](https://github.com/Vrykell/Vrykell/blob/main/AGENTS.md)、[项目约定](https://github.com/Vrykell/Vrykell/blob/main/.agents/skills/vrykell-conventions/SKILL.md) 和[开发规则](https://github.com/Vrykell/Vrykell/blob/main/docs/zh/development-rules.md)。
5. 涉及 IPC、渲染路径或第三方集成时，阅读[安全模型](https://github.com/Vrykell/Vrykell/blob/main/docs/zh/security-model.md)。
6. 不要提交密钥、构建产物或机器相关路径；依赖变更需要同步更新第三方声明。

完整说明见[贡献指南](https://github.com/Vrykell/Vrykell/blob/main/CONTRIBUTING.md)。

## 持续集成

- 推送到仓库或创建 PR 时运行前端检查和原生依赖安全审计。
- 手动触发完整模式时，额外运行 Windows、Ubuntu、macOS 后端测试、浏览器测试和安装包构建。
- 浏览器测试在 Ubuntu 上运行；本地视觉断言可能受平台字体和窗口装饰影响。

详见 [CI 文档](https://github.com/Vrykell/Vrykell/blob/main/docs/zh/ci.md)。

## 文档与安全

- 文档保持双语同步：中文在 `docs/zh/`，英文在 `docs/en/`。
- 代码注释使用英文；用户可见文案使用英文键并在 `src/i18n` 提供中文翻译。
- 新增 IPC 命令、渲染路径或第三方集成时，按安全模型检查权限、作用域和输入边界。
