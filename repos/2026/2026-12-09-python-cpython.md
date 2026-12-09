---
date: 2026-12-09
type: repo
subject: python/cpython
tags: [python, interpreter, stdlib, c]
summary: 阅读 CPython 主分支，确认版本 3.16.0a2，梳理其 autoconf 构建体系与 functools/stat 两个标准库模块的实现。
---

# python/cpython：迈向 3.16 的参考实现

[CPython](https://github.com/python/cpython) 是 Python 语言的官方参考实现，当前约 7.8 万 star（`stargazers_count=78070`）、3.65 万 fork，主语言 Python（核心是 C），默认分支 `main`，`pushed_at` 为 2026-12-09，几乎每天都有提交。

## 版本：正在向 3.16 迈进

`Include/patchlevel.h` 把版本拆成宏：`PY_MAJOR_VERSION=3`、`PY_MINOR_VERSION=16`、`PY_MICRO_VERSION=0`、`PY_RELEASE_LEVEL=PY_RELEASE_LEVEL_ALPHA`、`PY_RELEASE_SERIAL=2`，字符串版 `PY_VERSION` 为 `"3.16.0a2+dev"`。`README.rst` 首行同样写着「Python version 3.16.0 alpha 2+dev」，发布计划见 [PEP 826](https://peps.python.org/pep-0826/)。

## 没有 package.json：autoconf 构建体系

CPython 根目录没有 `pyproject.toml`，构建依赖由 `configure.ac` 管理：头部 `m4_define([PYTHON_VERSION], [3.16])`，并要求 autoconf 2.72、autoconf-archive、aclocal 1.16、pkg-config。构建命令很直白：

```bash
./configure --enable-optimizations   # PGO 优化构建
make
make test
sudo make install
```

Windows 侧则走 `PCbuild/readme.txt` + Visual Studio。LTO 通过 `--with-lto` 打开，重跑单个失败测试可用 `make test TESTOPTS="-v test_os test_gdb"`。

## 标准库速览

`Lib/functools.py`（1173 行）是「函数工具」模块，`__all__` 导出 `update_wrapper`、`wraps`、`total_ordering`、`lru_cache`、`cache`、`partial`、`singledispatch` 等。`update_wrapper()` 把 `__module__/__name__/__qualname__/__doc__/__annotate__/__type_params__` 拷到包装函数并设置 `__wrapped__`；`total_ordering` 用一张 `_convert` 映射表，从已有的一个比较方法自动补齐其余几个。

`Lib/stat.py`（225 行）专门解释 `os.stat()` 的返回：`ST_MODE=0 … ST_CTIME=9` 定位结构体字段，`S_IFMT` 取模式里的文件类型位（`S_IFDIR=0o040000`、`S_IFREG=0o100000`），再用 `S_ISDIR/S_ISREG` 等谓词判断类型，权限位则是 `S_IRUSR=0o0400` 这类八进制常量。

小结：CPython 既有厚重的 C 解释器内核，也有大量用 Python 写成的标准库。`patchlevel.h` 单点维护版本、`configure.ac` 做可移植探测、标准库模块互相解耦，这套组织方式本身就值得一读。
