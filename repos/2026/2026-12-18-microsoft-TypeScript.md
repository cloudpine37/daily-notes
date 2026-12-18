---
date: 2026-12-18
type: repo
subject: microsoft/TypeScript
tags: [typescript, go, compiler, native]
summary: TypeScript 7 是 Go 原生化重写（代号 Corsa）后的编译器，已并入主仓库，最新 v7.1.2，构建链从 JS 工具切到 Go 1.27 工作区。
---

## 一句话定位

`microsoft/TypeScript` 是 TypeScript 语言与编译器的官方仓库（112,085 star，主分支 `main`）。截至 2026-12-18，仓库主语言已变为 **Go**，最新 release 为 **v7.1.2**（发布于 2026-12-17）。我通过 `raw.githubusercontent.com` 直接读了 `README.md`、`go.work`、`tsc/go.mod`、`tsc/cmd/tsc/main.go`、`tsc/internal/parser/parser.go`、`packages/typescript/package.json` 六个文件，以下事实均来自这些文件。

## TypeScript 7 = 原生 Go 编译器

这个仓库最大的变化是 TypeScript 7 的原生化：JS 版编译器与 Go 原生编译器已经合到同一个仓库。`go.work` 只有两行：

```
go 1.27
use (
	./tools
	./tsc
)
```

`tsc/go.mod` 里 module 名是 `github.com/microsoft/TypeScript/tsc`，依赖 `github.com/Microsoft/go-winio`、`github.com/zeebo/xxh3`、`golang.org/x/sync` 等。`tsc/internal/` 下有 53 个子包，名字几乎照搬经典编译器管线：`parser`、`scanner`、`binder`、`checker`、`transformers`、`printer`、`sourcemap`、`lsp`、`ls`。

## 代号与行为取舍

`tsc/CHANGES.md` 开头就写明，它记录的是 **Strada（JS 版编译器）与 Corsa（Go 版编译器）之间的有意差异**。Corsa 砍掉了一批用得太少的功能，最大的删除是 Closure header file 支持；JavaScript 的声明生成（`.d.ts` emit）也整体重写。`tsc/cmd/tsc/main.go`（1781 字节）是 CLI 入口：`run()` 里先判断 `args[0] == "--lsp"` 就转去 `runLSP`，否则走常规编译；信号处理用「第一次 SIGINT 请求取消、第二次直接退出」的 `runWithSignals`。`tsc/internal/parser/parser.go` 单文件约 273 KB（280,399 字节），定义了 `ParsingContext` 与 `PCSourceElements`、`PCBlockStatements` 等解析上下文常量。

## 构建链与命令

根 `package.json` 的构建切到 hereby 任务运行器（`Herebyfile.mjs` 约 144 KB），`npm run build` 实际执行 `hereby build`，Node 要求 `>=22.18`。旧 JS 编译器仍以 `packages/typescript` 存在，版本 7.1.0，`bin` 指向 `./bin/tsc.js`。可运行命令：

```bash
npm install -D typescript   # README 推荐
npm run build               # = hereby build
go run ./tsc/cmd/tsc        # 在 go.work 工作区根下运行原生 tsc
```

## 我的判断

把原生编译器并回主仓库、同时保留 Strada 作为兜底，是一次「渐进式替换」而非推倒重来。对用户可见的是 `tsc` 跑得更快，对维护者可见的是两套实现并行时语义差异必须显式写进 `CHANGES.md`。分叉/合并的具体时间线与性能对比数据我未逐条核对，标注「待验证」。
