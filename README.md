# dsh-desktop

DeepSeek Harness 桌面版（Tauri 桌面壳）

一个轻量桌面包装器：自动安装官方 npm 包 `@deepseek-ai/dsh`，启动 `dsh web` 服务并加载到原生窗口。

## 🔗 官方项目

- **官方 GitHub**：<https://github.com/deepseek-ai/deepseek-harness>
- **官方 npm 包**：`@deepseek-ai/dsh`

## 下载

桌面版安装包见 [Releases 页面](https://github.com/YottaMeta/deepseek-harness/releases)。

- **NSIS 安装包**（推荐）：`DeepSeek Harness Desktop_*.x64-setup.exe`
- **MSI 安装包**：`DeepSeek Harness Desktop_*.x64_en-US.msi`

## 功能

- 全新机器开箱即用：安装包内置 Node.js，自动安装 dsh（国内源，无需代理）
- 无需克隆官方仓库：dsh 来自官方 npm 包
- 官方更新简单：`npm update -g @deepseek-ai/dsh` 即可
- 内置 Node 版本检测：已有满足版本自动跳过安装

## 安装

运行安装包，安装过程自动完成：

| 依赖 | 处理方式 |
|------|---------|
| WebView2 运行时 | 安装器自动下载安装 |
| Node.js | 安装包内置，自动部署到用户目录 |
| npm 源 | 自动设为 npmmirror（国内源）|
| `@deepseek-ai/dsh` | 自动 `npm i -g`（国内源）|

安装完成后打开即可使用。若安装过程中断，运行安装目录下的
`runtime-setup.ps1` 或 `bootstrap.ps1` 补齐。

## 使用

安装后桌面版会自动启动 `dsh web` 服务并加载界面。
数据目录默认位于用户目录下的 `.dsh` 与 `.agents`，可通过环境变量
`DSH_HOME`、`DSH_AGENTS_HOME` 修改位置。

迁移、备份、重装系统恢复等详细说明见
[dsh-data-migration-guide.md](docs/dsh-data-migration-guide.md)。

## 官方更新后如何更新

```sh
npm update -g @deepseek-ai/dsh
# 重启桌面版即可
```
