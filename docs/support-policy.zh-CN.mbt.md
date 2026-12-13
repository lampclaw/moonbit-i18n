# 支持与兼容政策

[English](support-policy.mbt.md)

本文档定义 `0.x` Web 发布线的支持范围。只有在这里列出且由发布门槛持续验证的目标，
才属于受支持目标。

下表描述尚未发布的 `0.9.5` 源码版本。编译器使用候选版，库继续遵循 `0.9.x`
兼容政策，受支持目标、API、profile、CLI 与数据契约保持不变。
已发布的 `0.9.4` 使用 MoonBit `0.10.20+65efd5b93` 和 Node `26.13.1`。

## 支持矩阵

| 界面 | 发布门槛 | 支持级别 |
|---|---|---|
| MoonBit 工具链 | archive `1.0.0-rc2+ca74ebe6d`、Moon `0.1.20261207`、moonc `1.0.0-rc2` | 固定的兼容性与 CI 发布门槛 |
| JavaScript runtime | Node.js `26.15.0` | 唯一的服务端/runtime 与产品门槛 |
| JavaScript 包管理器 | Bun `1.4.5` | 精确 packageManager 版本与冻结 `bun.lock` 安装 |
| 浏览器 runtime | 锁定 Playwright `1.66.0` 提供的 Chromium、Firefox、WebKit | 生成 facade、上游 MF2 suite、differential case 与应用场景 |
| CLI 操作系统 | Ubuntu 24.04、macOS 15、Windows 2025 | Wasm `moonx`、Native CLI 和安装 launcher |
| 可移植 core | Native、Wasm、Wasm-GC、JavaScript | 编译与目标无关行为 |
| locale-sensitive formatter | JavaScript | 使用宿主 `Intl` 的产品后端 |

Playwright engine 是可复现的浏览器契约，并不表示支持基于这些 engine 的每一个品牌
浏览器版本。Native、Wasm 与 Wasm-GC 的 locale-sensitive formatting 仍然有限，
不属于 JavaScript 产品 conformance 声明。

## `0.x` 兼容性

- 每个 `0.x` 依赖都应精确固定。路线图 minor 可以有意改变公共或生成契约；其
  changelog 与迁移诊断定义边界。已批准的 `0.2.x–0.9.x` 序列直接发布 stable，
  不经过 release candidate。
- 同一 minor 线内的 patch 默认保持已经记录的公共 API 与生成源码兼容。安全修复可以
  立即拒绝此前接受的不安全输入。
- 语义扩展或不兼容的收紧必须改变 message profile，并重新生成产物。只有 wire shape
  或 decoding contract 改变时才改变 catalog version。
- 生成源码、CLI 与库必须使用同一个精确版本；升级时必须重新生成并提交产物。
- 在 `1.0` 前，不可避免的公共破坏通常要在更早的 minor version 提供诊断与迁移路径。
  `0.9.0` 中省略 `messageProfile` 是 error `I18N1003`；稳定 authoring 显式选择
  `unicode-mf2-ldml48.2-js-v2`。Legacy standards v1 作为带 warning `I18N1004` 的迁移
  桥梁保留，Draft date/time 必须使用独立版本化的 experimental profile。私有
  `:lampclaw:datetime` 只保留在兼容 profile，并报告 `I18N3003`。
- 公开 MoonBit interface hash、生成 template、CLI surface、wire version、profile 与
  diagnostic 记录在 `docs/contracts/1.0-candidate.json`；CI 会把未经审查的漂移视为发布失败。
  `0.9.3` 审查过的编译器表示单独记录在 `docs/contracts/0.9.3-toolchain.json`。
  只移除已有派生 Eq/Debug 方法的显式声明后，接口必须恢复为原始 hash；不覆盖原始
  candidate 快照。
  `docs/contracts/current-toolchain.json` 记录当前编译器表示和 host fingerprint。
  CI 先将前缀 `#derive(...)` 与编译器对 `Int` 别名使用的 `Int32` 拼写还原为精确的
  `0.9.3` 字节，再应用此前的兼容处理，还原原始 candidate。

库固定 XML `0.6.1`、x `0.5.10`、parser `0.4.10` 和 async `0.22.11`。
CLI 使用 `moonbitlang/core/path` 并报告路径解析错误。
仅示例依赖 Rabbita `0.18.0`。`bun run build:browser` 先用 Warren `0.5.0` 构建，
再用 Bun 压缩 JavaScript。
`moonbit-community/normalization@0.5.2` 替换原来的 package 坐标，但继续使用相同的
Unicode 16.0.0 normalization 数据。本次构建迁移不推进 MF2/CLDR/IANA 规范输入。
当前 Node `Intl` fingerprint 为 ICU 78.3、CLDR 48.0、Unicode 17.0、tz 2026e；
原始 Node 26.7.0 fingerprint 保留在历史 standards 快照中。

仓库只保留 `main`，不再使用发布标签。每次发布记录完整源码 commit SHA、精确包版本
及归档 SHA-256；Registry smoke 手动触发，并要求同时提供这三个值。

精确的已发布消息语法与语义由 [MF2 派生 profile](mf2-profile.zh-CN.mbt.md) 定义，
不能以路线图中的规划能力为准。
