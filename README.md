# dsh-desktop

DeepSeek Harness 桌面壳（Tauri v2）

一个轻量桌面包装器：自动安装官方 npm 包 `@deepseek-ai/dsh`（国内源），
启动 `dsh web` 服务并加载到原生窗口。
带自定义标题栏（隐藏系统原生标题栏，显示 `YottaMeta - DeepSeek Harness`）。

## 🔗 官方项目

- **官方 GitHub**：<https://github.com/deepseek-ai/deepseek-harness>
- **官方 npm 包**：`@deepseek-ai/dsh`（本壳的运行时引擎）
- **本仓库说明**：`YottaMeta/deepseek-harness` 仅用于发布桌面版**安装包**
  （Releases 页面），**不含源码**。桌面版源码在本地工程目录，不公开。

## 核心特性

- **全新机器开箱即用**：一个安装包，自动安装 Node.js + dsh（官方 npm 包），无需克隆官方仓库
- **国内源**：全部走 npmmirror，无代理机器也能装
- **官方更新简单**：`npm update -g @deepseek-ai/dsh` 即可，壳零修改
- **自定义标题栏**：YottaMeta 品牌，隐藏系统原生标题栏

## 📖 文档

| 文档 | 说明 |
|------|------|
| [docs/architecture-and-build.md](docs/architecture-and-build.md) | **架构原理 + 构建/更新/发布完整指南**（必读）|
| [docs/update-and-package-guide.md](docs/update-and-package-guide.md) | 官方更新 + 打包桌面版（详细指南）|
| [docs/quick-reference.md](docs/quick-reference.md) | 更新操作手册（速查版）|

## 目录结构

```
dsh-desktop/
├── src-tauri/          # Tauri (Rust) 后端
│   ├── src/
│   │   ├── main.rs     # 主逻辑：启动 dsh web + 端口探测 + 导航
│   │   └── titlebar.rs # 自定义标题栏注入脚本（YottaMeta 品牌）
│   ├── nsis/           # NSIS 安装钩子
│   └── tauri.conf.json # 窗口/打包配置
├── frontend/           # 启动占位页
├── scripts/
│   ├── runtime-setup.ps1  # 安装时自动执行：Node + dsh（国内源）
│   └── bootstrap.ps1      # 手动一键环境准备
└── docs/               # 文档
```

## 使用

```sh
# 开发模式
npm run dev

# 构建
npm run build
```

构建产物位于 `src-tauri/target/release/bundle/`。

## 全新环境安装（依赖自动处理，全部国内源）

在**全新的电脑**上安装时，依赖自动处理：

| 依赖 | 处理方式 | 说明 |
|------|---------|------|
| WebView2 运行时 | NSIS 安装器自动下载安装 | `webviewInstallMode: downloadBootstrapper` |
| Node.js LTS | 安装时从 npmmirror 下载绿色版 | 免管理员，装到用户目录 |
| npm 源 | 自动设为 npmmirror | 无代理可用 |
| `@deepseek-ai/dsh` | 安装时 `npm i -g`（国内源）| 官方 npm 包，无需克隆仓库 |

安装完成后打开壳即自动启动 `dsh web`。若安装器自动配置未完成
（如网络中断），运行安装目录下的 `bootstrap.ps1` 或
`runtime-setup.ps1` 一键补齐。

## 官方更新后，桌面版如何更新？

**无需克隆官方仓库**。官方发布 npm 包，更新方式：

```sh
# 更新 dsh 到最新版（国内源）
npm update -g @deepseek-ai/dsh

# 重启桌面壳即可（壳本身零修改）
```

> 只有壳自身代码变化（如标题栏/启动逻辑）才需要重新打包。

## 配置

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `DSH_PORT` | `3080` | dsh web 监听端口 |
