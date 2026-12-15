---
date: 2026-12-15
type: repo
subject: eslint/eslint
tags: [javascript, linter, ast, tooling]
summary: 读 ESLint 10.17.0：基于 Espree/AST 的可插拔 JS 检查器，核心是「ESLint 调度层 + Linter 规则引擎」两层架构。
---

# ESLint：把 lint 拆成两层，规则引擎只做一件事

`package.json` 里给 ESLint 的自述是「An AST-based pattern checker for JavaScript」：先用 Espree 解析源码得到 AST，再在 AST 上跑模式检查，而且「完全可插拔，每一条规则本身就是一个插件」（`README.md`）。当前版本 **10.17.0**（`package.json` 的 `version` 字段），npm `latest` 标签正指向它，发布于 2026-12-11，距今仅 4 天；近一周下载量约 **2.26 亿次**（api.npmjs.org），是 JS 生态事实标准的 linter。

## 上手与配置

安装走官方脚手架，运行走 CLI：

```shell
npm init @eslint/config@latest
npx eslint yourfile.js
```

配置用扁平式 `eslint.config.js`（README 示例）：

```js
import { defineConfig } from "eslint/config";
export default defineConfig([{
  files: ["**/*.js"], rules: { "prefer-const": "warn", "no-constant-binary-expression": "error" }
}]);
```

规则级别三种：`off`/`0`、`warn`/`1`、`error`/`2`，只有 `error` 会让退出码变 1。

## 源码里最有意思的两层

读 `lib/eslint/eslint.js`（文件头注释「Main class using flat config」）和 `lib/linter/linter.js`（「Main Linter Class」），能看清分工：

- **ESLint 类**只做编排：`require("node:worker_threads")` 起 Worker 并行 lint，用 `ConfigLoader` 加载配置、`eslint-helpers` 里的 `createLintResultCache` 做结果缓存，它不碰 AST。
- **Linter 类**才是真正的引擎：`MAX_AUTOFIX_PASSES = 10`（自动修复最多迭代 10 轮）、`DEFAULT_ECMA_VERSION = 5`（不显式指定时按 ES5 解析），再配合 `eslint-scope` 做作用域分析。

依赖清单印证了这条链路：`espree ^11.2.0` 解析、`eslint-scope ^9.1.3` 作用域、`esquery ^1.7.0` 规则选择器（`package.json` dependencies）。

## 我的判断

`MAX_AUTOFIX_PASSES = 10` 这个常量最能说明问题：`--fix` 不是一锤子买卖，两条规则可能互相改写、来回「拉锯」，所以要设上限防死循环。把「配置 / 文件 / 缓存 / 并行」和「纯规则计算」拆开，也让 lint 引擎能被编辑器等宿主复用，不必背 CLI 的全部包袱。运行要求也随大版本抬高：`engines` 限定 `node ^20.19.0 || ^22.13.0 || >=24`，放弃旧版 Node 已是 v10 的明确态度。
