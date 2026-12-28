# `Maintain Validate` — the Rust static validation harness

`Script/Validate/**` (ten Node validators, their hand-written TOML reader, regex
extractors, property tests, golden snapshot and ratchet baseline) has been
replaced by one reusable Rust framework under
`Element/Maintain/Configuration/Source/Validate/`. There is no Node validation
shard left; `Script/Validate/` is removed.

## Commands

```powershell
cargo run -q -p Maintain -- Validate                       # hard errors fail; tracked debt is a warning
cargo run -q -p Maintain -- Validate --Strict              # warnings fail too
cargo run -q -p Maintain -- Validate --Only profiles,defines --Json
cargo run -q -p Maintain -- Validate --Only golden --Update
cargo run -q -p Maintain -- Validate --Only shared-framework --UpdateBaseline
cargo run -q -p Maintain -- Validate --Only bundle-dce --Dir Element/Sky/Target/Static --MaxTotalBytes 5242880 --Require --Production
cargo test -q -p Maintain --test Validate                  # extractor/property/TOML/helper/smoke tests
```

Exit codes: `0` pass; `1` hard error (or any warning with `--Strict`); `2` bad
flags (clap). `--Json` prints `{ name, ok, strict, counts, results }`. Flags are
PascalCase on the `Validate` verb (`--Only`, `--Strict`, `--Json`, `--Quiet`,
`--Update`, `--UpdateBaseline`, `--Dir`, `--MaxTotalBytes`, `--MaxFileBytes`,
`--Require`, `--Production`).

Root `package.json` scripts now call the Rust verb:

| Script            | Command                                                       |
| ----------------- | ------------------------------------------------------------- |
| `Validate`        | `cargo run -q -p Maintain -- Validate`                        |
| `Validate:Strict` | `cargo run -q -p Maintain -- Validate --Strict`               |
| `Validate:Golden` | `cargo run -q -p Maintain -- Validate --Only golden --Update` |
| `Validate:Self`   | `cargo test -q -p Maintain --test Validate`                   |

## Framework API

`Element/Maintain/Configuration/Source/Validate.rs` declares the shared harness:

- `Validate::Report::Report` — `{ Name, Results }`; `Report::New`,
  `.Check(Check, Condition, Detail)`, `.Error`, `.Warn`, `.Info`, `.Pass`,
  `.Extend`, `.Counts`, `.Ok(Strict)`, `.To_Json(Strict)`,
  `.Print(Json, Quiet, Strict)`. `Level::{Error, Warning, Info, Pass}`.
- `Validate::Options::Struct` — the shared option bag; `Root_Path()` resolves
  the Land root through `Runtime::Root::Fn::Fn`, `Only_Names()` splits `--Only`.
- `Validate::Registry::{Checker, All, Find}` — the one validator table. A
  checker is `{ Name: &'static str, Run: fn(&Options::Struct) -> Report }`. Add
  a validator here once and the CLI, the aggregated run and the tests all see
  it.
- `Validate::Run(&Options)` — runs the selected checkers in registry order,
  prefixes each row with `[<validator>]`, reports unknown `--Only` names as
  errors and isolates a panicking validator as
  `[<validator>] validator crashed`.
- `Validate::Command::Fn(...)` — the `Maintain Validate` handler wired from
  `CLI::Verb::Enum::Validate` and `CLI::Run::Contract::Dispatch::Fn` (those two
  files are owned by the CLI migration agent; the arm calls
  `crate::Validate::Command::Fn`).
- `Validate::Repository` — read-only helpers: lossy UTF-8 read with BOM strip,
  strict JSON, SHA-256 through `Hosted::Digest::File::Fn`, name-sorted walk,
  diff/sample/line/byte formatting and the deterministic tab-indented
  `Write_Json` used only by `--Update` / `--UpdateBaseline`.
- `Validate::Parse` — real parsers, no regex/text extraction of AST data: `toml`
  crate for TOML, `serde_json` for JSON, `syn::parse_file` for Rust
  (descriptors, presets, icon keys, define tables, generated handler lists, key
  arrays, language match arms, runtime call sites, Tauri plugin paths, the fact
  generator's `Table!` calls), the shared `Syntactic::TypeScript::Parse::File`
  OXC boundary for TypeScript/JavaScript (define tables, env reads,
  `__LandTiers` reads, runtime TS API usage, Tier unions/Pick rows,
  ChannelRouteTier, `ResolveDefines` and astro define blocks), plus the
  byte-length-preserving `Strip_Comments`, `Mask_Strings` and `Astro_Masked`
  lexical helpers.
- `Validate::Derivation` — typed derivation facade: `Provider` (`Facts`,
  `Certificate`, `Profile_Matrix`) returns `Fact_Inventory`,
  `Certificate_Report`, `Matrix_Report`.
  `Derivations::Run_With(Options, Option<&dyn Provider>)` consumes a typed
  provider directly and only falls back to serialized artifacts when `Shared()`
  is `None`. `Shared()` is the wiring point for `Hosted::Derivation::Machine`
  and `crate::Derivation::{FactKeys, KnowledgeDce}::Domain`; it returns `None`
  until those land (see Deferred).

## Validators (registry order)

| Name                                                                                                                   | Owns                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| ---------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `profiles`                                                                                                             | 48 source pairs → 96 profiles: generated profile TOMLs, `pairings.toml`, `aliases.toml`, `Profile_Descriptors.rs`, `Presets.rs`, icon keys/art, Cargo profile agreement                                                                                                                                                                                                                                                                                                                                               |
| `golden`                                                                                                               | Byte-exact SHA-256 snapshot of `.config/land/generated/**` (excluding `knowledge-dce/**`)                                                                                                                                                                                                                                                                                                                                                                                                                             |
| `defines`                                                                                                              | `Build::Define::Table` ↔ Wind `Defines.ts`; Sky `vite.define`; forbidden `process.env` / dynamic `import.meta.env`; `__LandTiers` `__DEV__` gating                                                                                                                                                                                                                                                                                                                                                                    |
| `tauri-config`                                                                                                         | Tauri configs/assets, enabled tauri features vs vendored manifest, required/forbidden features, plugin crate wiring, `[patch.crates-io]` paths                                                                                                                                                                                                                                                                                                                                                                        |
| `dto-contracts`                                                                                                        | `Common/Configuration/DTO.json` and `Mountain/Configuration/DTO.json` structure, source paths, generated outputs                                                                                                                                                                                                                                                                                                                                                                                                      |
| `runtime-ts`                                                                                                           | Parser/compiler crates in Mountain's normal dependency closure; runtime TS bind/transpile call sites; client `typescript` imports/APIs; runtime `typescript` dependencies                                                                                                                                                                                                                                                                                                                                             |
| `fact-keys`                                                                                                            | Delegates freshness/parity of fact-derived `Generated/Fact/Keys.rs` + `Keys.certificate.json` to the owning `crate::Derive::FactKeys::Check::At::Fn` (recomputes via `Compute::Fn` and compares committed artifacts); keeps only consumer re-export checks                                                                                                                                                                                                                                                            |
| `knowledge-dce`                                                                                                        | Knowledge-DCE `Plan.json`/`Certificate.json`/`State.json`: profile/variant tier values vs `Tier.ts`, capability/shared define coverage, route dispatch vs `ChannelRouteMap.ts`, certificate counts/digests/input hashes                                                                                                                                                                                                                                                                                               |
| `shared-framework`                                                                                                     | `.fcd` zero, `PartZIndex` disabled, generated placeholders, JSON manifest parsing, Substrate→Element layering, defensive anti-pattern ratchets                                                                                                                                                                                                                                                                                                                                                                        |
| `bundle-dce`                                                                                                           | Post-build JS budget and DCE markers (`__LandTiers`, `__LAND_DEFINES__`, unresolved `import.meta.env`, `process.env`); skips cleanly when no build output exists                                                                                                                                                                                                                                                                                                                                                      |
| `derivations`                                                                                                          | Structured derivation freshness/coverage/parity: certificate checks are driven from `crate::Derivation::Catalog::All` (the one registry) and `Catalog::Validate()` is reported; `Element/Maintain/Configuration/Validate/Derivations.json` holds only fact-source and profile-matrix metadata. Covers fact tables derived from `FactTable/Tree.rs` `Table!` calls, fact-keys and knowledge-DCE certificates, Plan descriptor ↔ generated descriptor parity, pairings/descriptor/Mountain `[features]` matrix coverage |
| `tauri-surface`, `tauri-scripts`, `tauri-global-api`, `tauri-patch-boundary`, `build-config`, `nls`, `coverage-matrix` | Registered from `crate::Tools::*::Check(Root) -> Report` (owned by the Tauri tools migration); ACL/CSP/MIME/generated freshness, embedded scripts, lazy global API, patch boundary, build config, NLS artefacts, coverage matrix                                                                                                                                                                                                                                                                                      |
| `service-graph`                                                                                                        | Registered from `crate::ServiceGraph::Check::Run(Root) -> Report` (owned by migrate-keys-servicegraph-rust); static DI/service-graph findings, no suppression                                                                                                                                                                                                                                                                                                                                                         |
| `provenance`                                                                                                           | Registered from `crate::Validate::Check::Provenance::Run` (added by the provenance migration in the shared registry)                                                                                                                                                                                                                                                                                                                                                                                                  |

## Update modes

- Intentional generator/profile change:
  `cargo run -q -p Maintain -- Validate --Only golden --Update`, then review
  `git diff -- Element/Maintain/Configuration/Validate/Golden/GeneratedArtifacts.json`.
- Ratchet debt went down:
  `cargo run -q -p Maintain -- Validate --Only shared-framework --UpdateBaseline`,
  then review
  `git diff -- Element/Maintain/Configuration/Validate/Baseline/shared-framework.json`.
  Debt going **up** is an error until the new occurrence is fixed.
- Never update a golden/baseline to silence a real finding without checking the
  owning generator or source first.

## Ownership and reuse (consolidation)

The harness extends the existing Rust owners instead of creating parallel
validation shards:

- `Derive::Define::Extract::Fn` (syn) is reused for `Build::Define::Table` by
  `defines`, `knowledge-dce` and `derivations` — no second Rust define
  extractor.
- `Hosted::Digest::File::Fn`, `Hosted::Digest::Bytes::Fn`, `Runtime::Root`,
  `Syntactic::TypeScript::Parse::File` (the one OXC boundary),
  `Syntactic::TypeScript::Parse::Diagnostics`, `Derive::Define::Project::Row`
  and the `crate::Tools::*::Check` reports are consumed directly.
- The `tools`-owned validators return the same `Validate::Report::Report`; they
  are registered in `Validate::Registry::All()` and are no longer
  standalone-only.
- Existing semantic gates stay the owners where they already are:
  `Gate::Check::Surface::Profile_Matrix_Check` and
  `Template::Profiles::Validate` own buildability/profile-feature invariants
  (`profiles` only checks generated-artifact agreement);
  `Gate::Check::State::DTO_Parity` owns DTO field parity and regeneration
  (`dto-contracts` checks manifest structure/source/output presence);
  `Derive::FactKeys::Check::At::Fn` / `Maintain FactKeys --Check` is the one
  FactKeys derivation machine; `fact-keys` calls it (no second protocol/Route
  derivation) and keeps only consumer re-export checks;
  `Maintain KnowledgeDce --Check` / `crate::KnowledgeDce` owns stage-key
  freshness, canonical PlanDigest and the 17 invariants (`knowledge-dce` is a
  thin adapter over `KnowledgeDce::Run::Fn`/`Check::Fn`, no independent decision
  re-derivation); Tauri ACL/CSP/MIME/command-registry checks stay with the Tauri
  surface tooling (`tauri-config` deliberately excludes them and now reads the
  three configs through the shared `Tools::TauriConfig::Configs::Read` model);
  `Gate::Fn` remains the build-time gate list and is not duplicated.
- `derivations` consumes the generators' own outputs (`FactTable/Tree.rs`
  tokens, `Plan.json`, `Profile_Descriptors.rs`, `pairings.toml`, Mountain
  `Cargo.toml`) instead of hardcoded fact or feature lists; its certificate ids
  come from `crate::Derivation::Catalog::All`, and the JSON file carries only
  fact-source and profile-matrix metadata (no second certificate registry).
- `profiles` calls the shared pure invariant module
  `Build::Resolution::Profile_Descriptor::Invariants::Check_All` (the same
  predicates `Gate::Check::Surface::Profile_Matrix_Check` runs) over
  `Profile_Descriptor::All()`; no profile-invariant logic is duplicated in the
  validator.
- `knowledge-dce` was converted by migrate-knowledge-dce-rust into a thin
  adapter over `crate::KnowledgeDce` (`Run::Fn` with `Write:false` once, `Check`
  freshness, one 17-invariant set); the old independent Plan/decision
  re-derivation is gone.

## Deferred / wiring points

- `Validate::Derivation::Shared()` is wired to the landed
  `Hosted::Derivation::Machine` and the typed Maintain domains:
  `Shared_Provider` holds one machine and resolves the root through
  `Runtime::Root::Fn::Fn` (returning `None` only when the root cannot be
  resolved, which keeps the file-reader fallback). `Facts()` uses the file
  fallback (no typed fact-scan domain yet); `Certificate("fact-keys")` derives
  through `crate::Derivation::FactKeys::Domain` and compares the committed
  `Keys.rs`/certificate; `Certificate("knowledge-dce")` derives through
  `crate::Derivation::KnowledgeDce::Domain` and checks Plan/Certificate/State
  texts, invariants, PlanDigest, plan-stage digest and direct input digests;
  `Profile_Matrix()` takes the Plan from the typed KnowledgeDce output and reads
  generated descriptors/pairings/manifest for the matrix parity. The machine's
  memory cache is reused across certificate and matrix calls. `Derivations::Run`
  now takes this typed path whenever the root resolves.
- `fact-keys` now calls `crate::Derive::FactKeys::Check::At::Fn(&Root)` and maps
  its `Err` into one finding; it no longer re-derives protocol methods or
  `Route.rs` channels. `Check::At::Fn` is silent (keys owner removed its status
  prints), so `--Json` output is clean.
- `service-graph` is registered from `crate::ServiceGraph::Check::Run(Root)`
  (errors → `Error`, warnings → `Warning`, a pass row when there are no errors);
  it is wired without suppression, so the real stale-fact
  `di-unresolved-registration` error fails `Maintain Validate` until the Rest
  facts are regenerated. `Gate::Fn` no longer carries a duplicate
  `FactKeysCheck` outcome.
- `profiles` still reads generated pairings/descriptors; once a typed
  profile/feature matrix domain exists in the shared Deriver, it can read the
  matrix through `Derivation::Provider` instead.
- No builds or tests were run while this landed (builds paused); `rustfmt`
  parsed every changed Rust file cleanly. Rebuild/test steps: see the migration
  report.
