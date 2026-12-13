# Support and compatibility policy

[中文](support-policy.zh-CN.mbt.md)

This document defines the supported `0.x` Web release line. A target is supported
only when it is named here and exercised by the release gates.

The matrix describes the unreleased `0.9.5` checkout. The compiler is a
release candidate. The library stays on the `0.9.x` compatibility line with
unchanged targets, APIs, profiles, CLI and wire contracts. Published `0.9.4`
uses MoonBit `0.10.20+65efd5b93` and Node `26.13.1`.

## Supported matrix

| Surface | Release gate | Support level |
|---|---|---|
| MoonBit toolchain | archive `1.0.0-rc2+ca74ebe6d`, Moon `0.1.20261207`, moonc `1.0.0-rc2` | Pinned compatibility and CI release gate |
| JavaScript runtime | Node.js `26.15.0` | Sole server/runtime and product gate |
| JavaScript package manager | Bun `1.4.5` | Exact packageManager pin and frozen `bun.lock` install |
| Browser runtime | Chromium, Firefox, and WebKit supplied by locked Playwright `1.66.0` | Generated facade, upstream MF2 suites, differential cases, and application scenarios |
| CLI operating systems | Ubuntu 24.04, macOS 15, Windows 2025 | Wasm `moonx`, native CLI, and installed launcher |
| Portable core | Native, Wasm, Wasm-GC, JavaScript | Compile and target-independent behavior |
| Locale-sensitive formatter | JavaScript | Product backend, using the host `Intl` implementation |

Playwright engines are the reproducible browser contract. They do not imply a
claim about every branded browser version derived from those engines. Native,
Wasm, and Wasm-GC locale-sensitive formatting remains limited and is outside
the JavaScript product-conformance statement.

## `0.x` compatibility

- Pin every `0.x` dependency exactly. Roadmap minors may intentionally change
  public or generated contracts; their changelog and migration diagnostics
  define the boundary. The approved `0.2.x–0.9.x` sequence uses direct stable
  releases rather than release candidates.
- Patch releases within the same minor line preserve documented public APIs
  and generated-source compatibility by default. A security correction may
  immediately reject previously accepted unsafe input.
- A semantic expansion or incompatible tightening changes the message profile
  identifier and requires regeneration. The catalog version changes only when
  its wire shape or decoding contract changes.
- Generated source, the CLI, and the library must use the same exact version.
  Regenerate committed output when upgrading.
- Before `1.0`, an unavoidable breaking public change normally receives a
  diagnostic and migration path in an earlier minor version. In `0.9.0`,
  omitting `messageProfile` is error `I18N1003`; stable authoring explicitly
  selects `unicode-mf2-ldml48.2-js-v2`. Legacy standards v1 remains a warned
  migration bridge (`I18N1004`), and Draft date/time requires the separately
  versioned experimental profile. The private `:lampclaw:datetime` function
  remains compatibility-only and reports `I18N3003`.
- The public MoonBit interface hashes, generated template, CLI surface, wire
  versions, profiles, and diagnostics are recorded in
  `docs/contracts/1.0-candidate.json`. CI treats unreviewed drift as a release
  failure.
  The reviewed `0.9.3` compiler representation is recorded separately in
  `docs/contracts/0.9.3-toolchain.json`. Removing only the explicit declarations
  of existing derived Eq/Debug methods must recover the original interface
  hashes; the original candidate snapshot is not overwritten.
  `docs/contracts/current-toolchain.json` records the current representation
  and host fingerprint. CI first normalizes prefix `#derive(...)` and the
  compiler's `Int32` spelling of the `Int` alias back to the exact `0.9.3`
  bytes, then applies that older bridge to the original candidate.

The library pins XML `0.6.1`, x `0.5.10`, parser `0.4.10` and async `0.22.11`.
The CLI uses `moonbitlang/core/path` and reports path resolution errors.
Rabbita `0.18.0` is confined to the example. Warren `0.5.0` builds it and
Bun minifies the resulting JavaScript through `bun run build:browser`.
`moonbit-community/normalization@0.5.2` replaces the earlier package coordinate
while retaining the same Unicode 16.0.0 normalization tables. This build migration
does not advance the normative MF2/CLDR/IANA inputs. The current Node `Intl`
fingerprint is ICU 78.3, CLDR 48.0, Unicode 17.0, and tz 2026e; the original
Node 26.7.0 fingerprint remains in the historical standards snapshot.

The repository retains only `main` and has no release tags. Record each release
with its full source commit SHA, exact package version, and archive SHA-256.
Registry smoke is manual and requires those three values.

The exact shipped message syntax and semantics are defined by the
[MF2-derived profile](mf2-profile.mbt.md), not by planned roadmap work.
