# 快速开始

## 系统要求

- Windows、macOS 或 Linux 桌面环境。
- 从源码构建需要 Node.js **22.12+**、Rust 稳定工具链，以及对应平台的 [Tauri 桌面构建依赖](https://v2.tauri.app/start/prerequisites/)。
- 使用内置 Agent 需要你自己的模型服务地址、密钥和模型；也可以连接提供兼容接口的本地模型服务。

## 下载安装

从 [Releases](https://github.com/Vrykell/Vrykell/releases) 下载当前稳定版：

| 平台 | 安装包 |
| --- | --- |
| Windows x64 | `.exe` |
| macOS Apple silicon | `.dmg` |
| macOS Intel | `.dmg` |
| Linux amd64 | `.deb` / `.AppImage` |

更新签名用于验证更新载荷，不替代操作系统的分发签名或公证。

## 从源码运行

```bash
git clone https://github.com/Vrykell/Vrykell.git
cd Vrykell
npm ci
npm run tauri dev
```

只开发前端：

```bash
npm run dev
```

默认端口为 `1420`。构建安装包：

```bash
npm run tauri -- build
```

发布包构建是按需操作；只做功能验证时使用开发模式或测试命令即可。

## 平台准备

- **Windows**：需要 C++ 构建工具、Perl、系统 WebView2 运行时，以及原生上下文菜单构建所需的桌面 SDK。SSH 原生加密库从源码构建。
- **macOS**：需要命令行开发工具、Perl 和 Make。SSH 相关原生库由依赖工具链从源码构建。
- **Linux**：需要桌面 WebView、图形界面和应用指示器等系统开发依赖，详见上方 Tauri 依赖链接。

## 第一次配置

### 内置 Agent

1. 打开 **设置 → 模型配置**。
2. 添加模型服务地址、密钥和模型。
3. 选择当前配置，然后在对话中选择它。

支持原生 Messages、生成接口和兼容的聊天补全接口。请求直接发往你配置的模型服务，不经过应用运营的中转。

### 外部 Agent（ACP）

1. 打开 **设置 → ACP**。
2. 选择内置预设，或添加自定义启动命令、参数、环境变量和项目目录。
3. 安装并认证所选 Agent。
4. 新建对话时选择项目文件夹；留空会在应用私有的 ACP 工作区下新建目录。

需要让 Agent 调用应用的终端工具时，在对话中选择执行终端。外部 Agent 自带的独立工具由该 Agent 管理。

## 更新

应用通过更新器检查新版本。更新签名验证更新载荷；它不替代操作系统的分发签名或公证。也可以从 [Releases](https://github.com/Vrykell/Vrykell/releases) 手动下载安装包。

## 接下来

- [功能概览](Features)
- [常见问题](FAQ)
- [连接配置与转发](https://github.com/Vrykell/Vrykell/blob/main/docs/zh/ssh-profiles.md)
- [外部 Agent 的应用工具](https://github.com/Vrykell/Vrykell/blob/main/docs/zh/application-tools.md)
