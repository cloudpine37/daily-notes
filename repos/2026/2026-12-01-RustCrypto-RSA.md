---
date: 2026-12-01
type: repo
subject: RustCrypto/RSA
tags: [RSA, Rust, 密码学, 后量子]
summary: 借「RSA 被破解」传言读一个真实 RSA 实现：纯 Rust、no_std、默认 3072 位密钥，0.10.0 修复 Marvin Attack 侧信道。
---

# RustCrypto/RSA：一个还在生产环境里扛着 RSA 的库

最近「RSA 被破解」的说法又传开了，源头是量子退火实验只分解了 50 位整数、却被夸大成
「RSA-2048 已沦陷」。与其纠结传言，不如看看一个真实、活跃的 RSA 实现——
[RustCrypto/RSA](https://github.com/RustCrypto/RSA)（678 star，最近提交 2026-12-01）。

## 它是什么

纯 Rust 的 RSA 实现，`src/lib.rs` 第一行就是 `#![no_std]`，`Cargo.toml` 里还写了
`unsafe_code = "forbid"`。当前版本 `rsa = "0.10.0"`，MSRV 是 Rust 1.87、2024 edition。
它实现了 RFC8017（PKCS#1 v2.2）的四种方案：RSAES-OAEP、RSAES-PKCS1-v1_5（加密）与
RSASSA-PSS、RSASSA-PKCS1-v1_5（签名）。

## 用法与真实片段

README 里的示例可以直接跑：

```rust
use rsa::{Generate, PrivateKey, sha2::Sha256};

let private_key = PrivateKey::generate();
let public_key = private_key.to_public_key();

let data = b"hello world";
let enc_data = public_key.oaep_encrypt::<Sha256>(data).expect("failed to encrypt");
let dec_data = private_key.oaep_decrypt::<Sha256>(&enc_data).expect("failed to decrypt");
assert_eq!(&data[..], &dec_data[..]);
```

引入方式：`cargo add rsa`。`src/lib.rs` 写明，`Generate` 默认生成 **3072 位**密钥、
公钥指数 65537，对应约 128 位安全强度。

## 它自己就是「被破解」过的活教材

README 顶部挂着 Security Warning：这个 crate 曾被 [Marvin Attack](https://rustsec.org/advisories/RUSTSEC-2023-0071.html)
（RUSTSEC-2023-0071）影响，可能让网络攻击者恢复私钥；0.10.0（2026-11-08 发布）修掉了这批问题。
`CHANGELOG.md` 显示，它把 `num-bigint-dig` 换成 `crypto-bigint 0.7.11` 做常数时间模幂，
并按 draft-irtf-cfrg-rsa-guidance 加固私钥运算。

## 回到传言

真正被「攻破」的从来不是 RSA-2048 的数论难度，而是实现里的侧信道（padding 错误、时序泄露）。
所以 0.10.0 把 PKCS#1 v1.5 设为需显式开启的 `pkcs1v15` feature，并把默认公钥模数上限提到
8192 位。盯版本、跟安全公告，比转发「RSA 完了」有用得多。

## 参考
- [RustCrypto/RSA](https://github.com/RustCrypto/RSA)
- [RUSTSEC-2023-0071（Marvin Attack）](https://rustsec.org/advisories/RUSTSEC-2023-0071.html)
- [中国的量子计算机并没有破解军事级加密系统（网易/cnBeta）](https://www.163.com/dy/article/JEVHCPGF0511BLFD.html)
