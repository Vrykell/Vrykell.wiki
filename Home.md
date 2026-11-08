# Vrykell Wiki

**面向开发与远程运维的终端工作台。**

Vrykell 围绕真实的 Shell 会话组织开发与远程工作：命令保留执行目录、输出和结果；SSH 主机、文件、资源状态和转发集中管理；对话可以明确选择本地或远程终端作为执行目标。

<img src="https://raw.githubusercontent.com/Vrykell/Vrykell/main/docs/images/hero-workspace-zh.png" width="100%" alt="同一工作区中的源代码、构建终端与 Agent 对话" />

## 从这里开始

| 目标 | 页面 |
| --- | --- |
| 安装并完成第一次配置 | [快速开始](Quick-Start) |
| 了解终端、SSH、Agent、编辑器和 Git | [功能概览](Features) |
| 从源码构建、测试和贡献 | [开发与测试](Development) |
| 查找常见问题 | [常见问题](FAQ) |
| 下载安装包 | [Releases](https://github.com/Vrykell/Vrykell/releases) |
| 提问、分享工作流 | [Discussions](https://github.com/Vrykell/Vrykell/discussions) |

## 核心能力

- **命令块。** 每条命令保留工作目录、分支、输出、耗时和退出状态；同时支持经典终端和全屏交互。
- **SSH 与远程。** 保存主机、最多八跳的跳板路由、交互认证、SFTP、资源状态和托管转发。
- **AI 与 Agent。** 使用自己的模型服务，或通过 ACP 接入 20+ 外部 Agent；每轮执行固定使用所选终端。
- **编辑与审查。** 内置编辑器、文件差异和 Git 面板跟随本地或 SSH 环境；每个标签最多混排四个窗格。
- **工作区。** 标签分组、窗格放大、可停靠的对话侧栏，以及会话历史和布局恢复。

## 当前版本

当前稳定版为 **0.1.8**，以 [Releases](https://github.com/Vrykell/Vrykell/releases) 为准。Wiki 和仓库文档跟随开发分支，可能领先于已发布安装包。

## 权威文档

本 Wiki 是快速指南。仓库中的 `docs/` 是行为和实现的权威说明：

- [功能规格与测试清单](https://github.com/Vrykell/Vrykell/blob/main/docs/zh/feature-spec.md)
- [连接配置与转发](https://github.com/Vrykell/Vrykell/blob/main/docs/zh/ssh-profiles.md)
- [外部 Agent 的应用工具](https://github.com/Vrykell/Vrykell/blob/main/docs/zh/application-tools.md)
- [安全模型](https://github.com/Vrykell/Vrykell/blob/main/docs/zh/security-model.md)
- [架构](https://github.com/Vrykell/Vrykell/blob/main/docs/zh/architecture.md)

[English](Home-EN)
