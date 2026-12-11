---
date: 2026-12-11
type: repo
subject: microsoft/vscode
tags: [vscode, electron, typescript, ai-agent]
summary: 从 package.json 与 workbench 组合根看，VS Code 正从代码编辑器演化为以 Copilot/Agent 为核心的开发平台。
---

# 微软 VS Code（Code - OSS）：一个编辑器如何变成 Agent 平台

`microsoft/vscode` 是微软维护的开源仓库 "Code - OSS"，即 Visual Studio Code 产品的开源内核，MIT 许可。README 里特别区分了两者：Visual Studio Code 是带微软定制、按产品许可发布的发行版，而本仓库是社区可自由获取的 OSS 代码。

## 版本与构建工具链

`package.json` 里 `name` 为 `code-oss-dev`、`version` 为 `1.152.0`、`packageManager` 为 `pnpm@12.26.0`、`main` 指向 `./out/main.js`，且声明 `"type": "module"`。运行依赖 Electron，`nativeBuild.target` 是 `43.8.13`，`buildFromSource: true`。

构建侧有两个明显的现代化信号：devDependencies 把 `typescript` 别名为 `npm:@typescript/typescript6@^6.0.2`，另引入 `@typescript/native` 指向 `typescript@7.1.0-dev`（名字里的 native 暗示原生编译器方向，具体差异待验证）；同时出现 rspack 与 vite 的组件探查插件，lint 也换成了 oxlint 1.90.0。这显示上游正在从 gulp+tsc 的老工具链向更快的打包/原生方案迁移。

## 架构：薄入口 + 服务组合

`src/main.ts` 只有 10 行：调用 `enableNodeCompileCache('main')` 后动态 `import('./mainImpl.js')`，是极薄的入口。真正的桌面工作台组合根在 `src/vs/workbench/workbench.desktop.main.ts`：它先 import `workbench.common.main.js`，再按区域注册大量 electron-browser 服务（fileDialogService、updateService、extensionManagementService、secretStorageService、userDataSyncService 等）与 contribution（terminal、chat、mergeEditor、remoteTunnel、mcp 等），是典型的分层服务 + 依赖注入架构。

## AI/Agent 已渗透进核心

依赖清单里 AI 相关密度很高：`@microsoft/copilot-sdk 2.0.12-preview.1`、`@vscode/copilot-api`，dev 侧还有 `@anthropic-ai/claude-agent-sdk 0.3.304`、`@openai/codex 0.170.0`、`@modelcontextprotocol/sdk 1.32.2`，根上另有一行 `copilotRuntimeVersion: 1.0.125-1`；组合根里也出现了 agentHost、mcp、copilot 相关服务与贡献。我的判断：VS Code 早已不是单纯编辑器，Agent 能力是当前迭代主线。

## 其他工程细节

- 终端用 `@xterm/xterm 6.1.0-beta.337`；搜索 vendored 了 `@vscode/ripgrep-universal 1.18.0`；状态存储用 `@vscode/sqlite3 5.1.12-vscode`，日志用 `@vscode/spdlog 0.15.8`。
- 常用命令：`pnpm install` 装依赖；`pnpm run watch` 本地开发（并行 watch-client / watch-extensions / watch-copilot）；`pnpm run smoketest` 跑冒烟测试。README 提示完整构建建议 Docker/Codespaces 至少 4 核 + 6GB 内存（8GB 推荐）。
