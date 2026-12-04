---
date: 2026-12-04
type: repo
subject: vuejs/core
tags: [frontend, typescript, vue, reactivity]
summary: 阅读 Vue 3 核心仓库，梳理其 pnpm monorepo 结构、版本号与响应式系统（Dep/Link/effect）的实现细节。
---

# vuejs/core：Vue 3 响应式系统的骨架

[Vue](https://github.com/vuejs/core) 的官方核心仓库是渐进式 JavaScript 前端框架的源码所在地，当前约 5.5 万 star（`stargazers_count=55302`）、9314 fork，主语言 TypeScript，MIT 许可，默认分支 `main`，`pushed_at` 为 2026-12-04，说明项目仍在高频迭代。

## 版本与工程化

根 `package.json` 显示版本 **3.5.47**，`packageManager` 固定为 `pnpm@12.25.1`，`engines.node` 要求 `>=20.0.0`。这是典型的 pnpm workspace monorepo，`packages/` 下按功能拆成 `reactivity`、`runtime-core`、`runtime-dom`、`compiler-core`、`compiler-dom`、`compiler-sfc`、`server-renderer`、`shared`、`vue` 等子包。常用脚本可直接复用：

```bash
pnpm install
node scripts/dev.js    # 开发态构建
node scripts/build.js  # 正式构建
pnpm test              # vitest 跑单测
pnpm check             # tsc --incremental --noEmit 类型检查
```

## 响应式核心：Dep 与 Link

Vue 3 的响应式不用 `Set` 存订阅者，而是用「双向链表 + 版本号」优化。`packages/reactivity/src/dep.ts` 里，`targetMap: WeakMap<object, KeyToDepMap>` 把 `目标对象 → key → Dep` 串起来；每个 `Dep` 带一个 `version` 计数器和由 `Link` 节点组成的双向链表（`nextDep/prevDep/nextSub/prevSub`）。`track()` 在被代理的 getter 调用时记录当前活跃 effect，`trigger()` 在 setter 时 `dep.version++` 并 `globalVersion++`，再批量通知订阅者。

这套设计的巧妙之处在 `effect.ts`：`ReactiveEffect` 用位掩码枚举 `EffectFlags` 管理状态（如 `ACTIVE = 1 << 0`、`RUNNING = 1 << 1`、`DIRTY = 1 << 4`），`effect()` 工厂返回一个可手动 `stop()` 的 runner；`batch()`/`startBatch()`/`endBatch()` 把同一轮变更里的多次 trigger 合并为一次 flush。computed 依赖 `globalVersion` 做快速路径——版本没变就直接跳过重算（`refreshComputed()`）。

## 运行时入口

`packages/vue/src/index.ts` 是「完整构建」入口，同时带上运行时与编译器。`compileToFunction()` 用 `@vue/compiler-dom` 的 `compile()` 把模板字符串编译成渲染函数，再经 `new Function('Vue', code)(runtimeDom)` 执行，并 `registerRuntimeCompiler()` 注册，以支持 `template` 选项的运行时编译。生产构建则走 AOT 编译好的 `dist/vue.runtime.esm-bundler.js`（见 `packages/vue/package.json` 的 `module` 字段）。

小结：Vue 3 把「响应式数据」与「编译渲染」彻底解耦，依赖追踪与批量调度只靠几百行 TypeScript 完成，是理解现代框架响应式设计的上佳范本。
