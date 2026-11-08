# 常见问题

## Vrykell 是免费开源的吗？

是。项目使用 [Apache-2.0](https://github.com/Vrykell/Vrykell/blob/main/LICENSE) 许可证。你可以从 [Releases](https://github.com/Vrykell/Vrykell/releases) 下载安装包，或从源码构建。

## 支持哪些平台？

Windows、macOS 和 Linux。具体安装包和平台要求见 [Releases](https://github.com/Vrykell/Vrykell/releases) 与[快速开始](Quick-Start)。

## 不配置模型可以使用吗？

可以。终端、命令块、SSH/SFTP、文件管理、编辑器和 Git 功能不依赖模型。内置 Agent、AI 补全和 AI 提交信息需要你配置模型服务。

## 内置 Agent 和 ACP 外部 Agent 有什么区别？

- **内置 Agent** 使用你在设置中配置的模型服务地址、密钥和模型，支持技能、MCP 工具和按范围管理的本地记忆。
- **ACP 外部 Agent** 是独立进程，通过 ACP 接入，例如 Claude Code、Codex、Gemini CLI 等。你需要安装并认证该 Agent，可以配置启动命令、参数、环境变量和项目目录。

两者都可以使用应用提供的终端和文件工具；外部 Agent 自带的独立工具由该 Agent 管理。详见[功能概览](Features)。

## 我的命令和数据会上传吗？

应用不运营模型请求中转：请求直接发往你配置的模型服务，是否记录、保留或用于训练取决于该服务的政策。会话历史、设置和本地记忆保存在本机；诊断日志主要记录元数据，并对命令文本、终端输出和密钥载荷做脱敏。详见[安全模型](https://github.com/Vrykell/Vrykell/blob/main/docs/zh/security-model.md)。

## 为什么远程文件保存后没有自动上传？

远程文件在编辑器中打开的是下载副本，保存不会自动上传，避免在未确认的情况下覆盖远端内容。需要同步时使用文件面板或明确的传输操作。详见[功能概览](Features)中的远程工作说明。

## 为什么有些命令没有命令块？

命令块依赖 Shell 集成标记（OSC 133/7）。没有集成、或使用不受支持的 Shell 时，命令会以经典终端或全屏交互方式显示。经典模式仍然可以正常使用终端。详见[架构文档](https://github.com/Vrykell/Vrykell/blob/main/docs/zh/architecture.md)。

## 为什么第二次启动没有打开新窗口？

应用使用单实例模式：第二次启动会把参数交给已运行的实例，由它打开对应目录或标签，而不是再启动一个进程。如果希望并排工作，可以在应用内新建标签或窗格。

## 如何反馈问题？

在 [Issues](https://github.com/Vrykell/Vrykell/issues) 中报告问题，请附上：

- 应用版本和操作系统。
- 复现步骤。
- 期望行为和实际行为。
- 相关日志或截图（先移除密钥、主机地址和其他私密信息）。

一般问题、使用经验和功能讨论适合放在 [Discussions](https://github.com/Vrykell/Vrykell/discussions)。

## 如何参与贡献？

贡献 PR 以 `dev` 为目标分支。先阅读[贡献指南](https://github.com/Vrykell/Vrykell/blob/main/CONTRIBUTING.md)，从当前 `dev` 创建分支，运行类型检查、单元测试和架构检查。交互改动需要浏览器回归测试，后端改动需要原生测试。详见[开发与测试](Development)。

## 如何更新？

应用通过更新器检查新版本。更新签名验证更新载荷，但不替代操作系统的分发签名或公证。也可以从 [Releases](https://github.com/Vrykell/Vrykell/releases) 手动下载安装包。

## 为什么 Wiki 的功能和已安装版本不一致？

Wiki 和仓库文档跟随开发分支，可能描述尚未进入稳定版的功能。安装包以 [Releases](https://github.com/Vrykell/Vrykell/releases) 和发布说明为准；需要最新改动时请从源码构建。

## 在哪里交流？

- [GitHub Discussions](https://github.com/Vrykell/Vrykell/discussions)
- [Discord](https://discord.gg/ZqKPd5DW)
- 交流群：**1130135497**
