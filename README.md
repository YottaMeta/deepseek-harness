# dsh-desktop

DeepSeek Harness 桌面版（Tauri 桌面壳）

一个轻量桌面包装器：自动安装官方 npm 包 `@deepseek-ai/dsh`，启动 `dsh web` 服务并加载到原生窗口。

## 🔗 官方项目

- **官方 GitHub**：<https://github.com/deepseek-ai/deepseek-harness>
- **官方 npm 包**：`@deepseek-ai/dsh`
- **本仓库**：桌面版安装包见 Releases 页面

## 功能

- 全新机器开箱即用：安装包内置 Node.js，自动安装 dsh（国内源 npmmirror，无需代理）
- 无需克隆官方仓库：dsh 来自官方 npm 包
- 官方更新简单：`npm update -g @deepseek-ai/dsh` 即可
- 内置 Node 版本检测：已有满足版本自动跳过安装

## 📖 文档

| 文档 | 说明 |
|------|------|
| [docs/architecture-and-build.md](docs/architecture-and-build.md) | 架构原理 + 构建/更新/发布指南 |
| [docs/update-and-package-guide.md](docs/update-and-package-guide.md) | 官方更新 + 打包桌面版 |
| [docs/quick-reference.md](docs/quick-reference.md) | 速查手册 |

## 目录结构

```
dsh-desktop/
├── src-tauri/          # Tauri (Rust) 后端
│   ├── src/
│   │   ├── main.rs     # 主逻辑：启动 dsh web + 端口探测 + 导航
│   │   └── titlebar.rs # 自定义标题栏注入脚本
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

## 安装说明

全新电脑上运行 NSIS 安装包，安装过程自动完成：

| 依赖 | 处理方式 |
|------|---------|
| WebView2 运行时 | 安装器自动下载安装 |
| Node.js | 安装包内置，自动部署到用户目录 |
| npm 源 | 自动设为 npmmirror（国内源）|
| `@deepseek-ai/dsh` | 自动 `npm i -g`（国内源）|

安装完成后打开即可使用。若安装过程中断，运行安装目录下的
`runtime-setup.ps1` 或 `bootstrap.ps1` 补齐。

## 官方更新后如何更新

```sh
npm update -g @deepseek-ai/dsh
# 重启桌面版即可
```

## 配置

| 变量 | 默认值 | 说明 |
|------|--------|------|
| `DSH_PORT` | `3080` | dsh web 监听端口 |
