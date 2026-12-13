# Contributing

Use toolchain archive `1.0.0-rc2+ca74ebe6d` (Moon `0.1.20261207`, moonc `1.0.0-rc2`),
Node.js LTS `26.15.0`, and Bun `1.4.5` for the engineering and product gates.
Dependency versions in `moon.mod` must stay exact. Bun manages JavaScript
dependencies and package scripts; Node remains the JavaScript/Intl test host.
Commit `bun.lock` so local and CI installs use the same dependency graph.

## Roadmap and architectural changes

Before planning or implementing a public API, authoring format, MF2 profile,
catalog contract, runtime, generator, CLI, or supported-target change, read
both the [product roadmap](docs/roadmap.mbt.md) and the
[current MF2 profile](docs/mf2-profile.mbt.md).

The change description must identify the roadmap milestone and user problem,
the MoonBit package/target boundary, compatibility and migration impact, and
the acceptance gate it advances. Work outside the active milestone needs a
measured blocker or consumer requirement. A deliberate change in direction
must update `docs/roadmap.mbt.md` and
`docs/roadmap.zh-CN.mbt.md` together and synchronize the README and changelog.
Planned behavior must never be presented as implemented or conformant.

Before submitting a change, run:

```bash
moon update
moon check --deny-warn --target js
moon test --deny-warn --target native --build-only
moon info --frozen
moon fmt --check
moon check --frozen --deny-warn --target native
moon check --frozen --deny-warn --target wasm
moon check --frozen --deny-warn --target wasm-gc
moon check --frozen --deny-warn --target js
moon test --frozen --deny-warn --target native
moon test --frozen --deny-warn --target wasm
moon test --frozen --deny-warn --target wasm-gc
moon test --frozen --deny-warn --target js
bun install --frozen-lockfile
node scripts/check-coverage.mjs
node scripts/check-api-docs.mjs
node scripts/check-doc-sync.mjs
node scripts/check-mf2-requirements.mjs
node scripts/check-mf2-differential.mjs
node scripts/check-mf2-profile.mjs
node scripts/check-contract-snapshot.mjs
node scripts/version-contract.mjs check
node scripts/check-benchmarks.mjs
node scripts/package-smoke.mjs
moon run --frozen --target wasm cmd/i18n -- check \
  examples/rabbita_todo/localization/config.json \
  examples/rabbita_todo/localization/schema.json \
  examples/rabbita_todo/localization/locales \
  examples/rabbita_todo/i18n \
  examples/rabbita_todo/public/i18n
moon install moonbit-community/warren@0.5.0
bunx --no-install playwright install chromium firefox webkit
bun run test:browser
node scripts/check-web-size.mjs
```

Tests should cover the observable success and failure contract. Do not weaken
catalog limits, ownership checks, formatter error boundaries, coverage
thresholds, or performance budgets without documenting the measured reason in
the pull request and changelog.

Generated files are updated only through `cmd/i18n`; never hand-edit a
generated facade, catalog, or ownership manifest. Run `moon info` last when a
public interface changes and commit the resulting `pkg.generated.mbti` files.

Documentation synchronization is mandatory before every release. The English
and Chinese README, profile, migration, diagnostics, support-policy, and
roadmap documents plus `CHANGELOG.md` must be updated in the release commit;
`node scripts/check-doc-sync.mjs` and `node scripts/check-api-docs.mjs` are
blocking gates, not post-publish cleanup.

After publishing a stable release, manually dispatch the `Registry smoke`
workflow with its exact version, full 40-character source commit SHA, and
archive SHA-256. Operators using SSH without GitHub API authentication can
instead commit and push `.github/workflows/registry-request.yml` with those
same reviewed inputs after local Registry verification passes; see the release
checklist. Do not create release branches or tags. It validates `moon add`, pinned `moonx` execution,
directory-selected `moon install --bin`, generation, JavaScript execution, and dynamic
catalog installation on Linux, macOS, and Windows. Current `moon install`
builds a native executable named after the package directory; the smoke test
applies the documented rename from `i18n` to `moon-i18n` before executing it.

The recorded Moon / `mooncake-bin` pairs, including the `0.9.3` release baseline,
have a known dry-run exit-status mismatch. Follow the exact acceptance and no-automatic-retry
rules in the repository's release checklist; do not treat exit 255 as a
general success code. The exception is restricted to the exact recorded
client pairs that produced it. Maintainers should run
`node scripts/publish-dry-run.mjs`; the helper can only perform a dry run and
will reject every response that does not meet the documented conditions.
