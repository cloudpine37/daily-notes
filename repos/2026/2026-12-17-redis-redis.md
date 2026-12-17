---
date: 2026-12-17
type: repo
subject: redis/redis
tags: [database, redis, cache, c]
summary: Redis 8.12 核心源码仓库：用 C 编写的内存数据存储，构建链已转向 LLVM21 + CMake 3.25~3.31.6 + Rust 1.94 的模块化构建，许可证切换为 RSALv2/SSPLv1/AGPLv3 三选一。
---

## 一句话定位

`redis/redis` 是 Redis 的核心源码仓库（约 7.8 万 star，主语言 C，默认分支 `unstable`）。截至 2026-12-17，最新稳定版为 **8.12.2**（发布于 2026-12-08）。我通过 `raw.githubusercontent.com` 直接读了 `README.md`、`src/server.c`、`src/db.c`、`src/commands.def`、`src/version.h` 五个文件，以下事实均来自这些文件。

## 许可证与 fork 背景

`src/server.c` 头部注释显示，Redis 采用三选一许可证：**Redis Source Available License 2.0 (RSALv2)**、**SSPLv1**、**AGPLv3**，并注明 "Copyright (c) 2024-present, Valkey contributors"。这印证了 2024 年 Redis 从 BSD 切换到 source-available 许可、社区分叉出 Valkey 后双方代码又回流的现状——分叉时间线等背景我未逐条核对，细节标注「待验证」。

## 构建链的变化

8.10 起 Redis 的构建依赖明显变重。`README.md` 明确要求 GCC/Clang、**LLVM 21**、**CMake 3.25–3.31.6**（明确不支持 CMake 4.x）、**Rust 1.94**、OpenSSL 与 Python 3。官方首选 `make bootstrap` 自动探测 OS 并安装依赖，`make bootstrap dry-run` 可预览要执行的安装命令。

可运行命令：

```bash
make modules-update                 # git 检出后拉取 bundled modules
make -j "$(nproc)"                  # 编译
./src/redis-server redis-full.conf  # git 检出时用自动生成的模块配置
make install PREFIX=/usr/local      # 安装 redis-server / redis-cli / redis-benchmark
```

## 源码结构

- `src/server.c`（8845 行）：主服务器入口，头部 include 了 cluster、slowlog、bio、functions 等大量子系统头文件。
- `src/db.c`（4167 行）：C 层 DB API，定义了 `expireIfNeeded` 的过期标志位（`EXPIRE_FORCE_DELETE_EXPIRED` 等）。
- `src/commands.def`（13835 行）：由 `generate-command-code.py` 自动生成的命令表，按命令组分类（string/list/set/hash/pubsub/transactions 等）。
- `src/version.h`：`unstable` 分支上是占位版本 `"255.255.255"`，正式版本号只出现在发布 tag 上（如 8.12.2）。

## 我的判断

Redis 8 把 JSON、时间序列、Bloom/cuckoo/count-min/top-k、t-digest、查询引擎等能力以 bundled modules 形式并入核心仓库，`redis-full.conf` 与 `loadmodule` 机制让「核心 + 模块」的编译/打包变成一条链。对普通开发者而言，过去一句 `make` 就能跑起来的时代已经结束——现在最省事的路径反而是 `README.md` 推荐的 Docker 构建环境（`docker/Dockerfile.noble`，Ubuntu 24.04）。
