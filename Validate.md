# `Maintain Validate` - the Rust static validation harness

`Script/Validate/**` (ten Node validators, their hand-written TOML reader, regex
extractors, property tests and ratchet baseline) has been replaced by one
reusable Rust framework under `Element/Maintain/Configuration/Source/Validate/`.

## Commands

```powershell
cargo run -q -p Maintain -- Validate                       # hard errors fail; warnings stay warnings unless --Strict
cargo run -q -p Maintain -- Validate --Strict              # warnings fail too
cargo run -q -p Maintain -- Validate --Only dto-contracts,runtime-ts --JSON
cargo run -q -p Maintain -- Validate --Only bundle-dce --Dir Element/Sky/Target/Static --MaxTotalBytes 5242880 --Require --Production
cargo test -q -p Maintain --test Validate                  # extractor, parser, selection, proactor and synthetic-fixture validator tests
```

Exit codes: `0` pass; `1` hard error (or any warning with `--Strict`); `2` bad
flags (clap). `--JSON` prints `{ name, ok, strict, counts, results }`. Flags are
PascalCase on the `Validate` verb (`--Only`, `--Strict`, `--JSON`, `--Quiet`,
`--UpdateBaseline`, `--Dir`, `--MaxTotalBytes`, `--MaxFileBytes`, `--Require`,
`--Production`, `--Changed`, `--Affected`, `--Owner`, `--Generator`, `--Shard`,
`--Plan`). No retained validator writes a ratchet baseline; the generic
`--UpdateBaseline` path stays sequential and bypasses reuse.

## Change-impact selection

`Validate --Changed`, `--Affected <paths>`, `--Owner <names>`, `--Generator <ids>`
and `--Shard <names>` select only the checks impacted by a change set. The
selector (`Validate::Select`) reads the existing metadata and adds no second
registry:

- a changed file matching a `VerificationMatrix::Registry::Rows` row `Source`,
  unit/vitest anchor, evidence path or scenario selects that row's structural
  gates, tests, probes and negative controls;
- a changed file matching a `GeneratorRegistry` generator/derivation/artifact
  `Source`, `Inputs` or `Outputs` selects that entry, its `Gate` (named gate or
  validator), and validators/gates whose declared inputs match;
- declared validator and gate inputs come from `Registry::Validators::Fn` (row
  `Inputs`) and `Validate::Shard` groups them by the canonical Store shard;
- unmapped files fall back to the full matrix, and every selected check carries
  a reason in JSON/text output.

## Framework

- `Validate::Run` runs selected `Registry::All` validators in registry order,
  prefixes each result with `[<validator>]`, reports unknown `--Only` names and
  isolates panicking validators. Independent validators run concurrently on the
  Maintain pool through `Runtime::Pool::Ordered::Fn::Fn` with settled outcomes
  folded in registry order; pool workers inherit full/release bypass scope.
- `Validate::Incremental` caches passing reports in `Hosted::Stage::Cache` by
  declared input/owner/generator/configuration digests; failures and update
  runs are never cached.
- `Validate::Select` / `Validate::Impact` / `Validate::Shard` own change-impact
  selection, the persisted impact closure and shard mapping without a second
  registry.
- `Validate::Registry` projects `Registry::Validators::Fn` to `{ Name, Run }`;
  tool-owned validators are adapted there (`ServiceGraph`, `TauriSurface`,
  `NLS`).
- `Validate::Proactor` (Reactor feature) owns the single-owner validation
  session; `Validate::Run_Gated` dispatches through it when enabled.
- `Validate::Command` is the CLI handler; `Validate::Certificate` owns
  certificate outcome checks; `Validate::Check::Generated_Projection_Freshness`,
  `JSON_Boundary`, `Provenance` and `Stage_Descriptors` remain shared helper
  leaves (the first is consumed by `CodegenCheck`, `JSON_Boundary` by
  `Ownership/Collect`, `Provenance` by its fixtures, `Stage_Descriptors` by the
  Build pipeline tests).

## Validators (13 retained rows)

Names, descriptions and execution order are owned by
`crate::Registry::Validators()` in
`Element/Maintain/Configuration/Source/Registry/Validators.rs`; read that table
for the live list. Task-380 classified the 22-row set and removed the process/
convention-only checks; conventions now live in the `~/.dsh` skills
(`canonical-code-emission`, `nameless-module-decomposition`,
`land-fast-refactoring`), not in code validators.

| Validator | Kind | Purpose / retained value |
| --- | --- | --- |
| `tauri-config` | product config | Tauri config, feature, icon, entitlement, binary and plugin wiring invariants |
| `dto-contracts` | product schema/codec | DTO manifest structure, wire-name/alias uniqueness, output presence and DTO certificate contract |
| `runtime-ts` | product/build boundary | Runtime dependency closure excludes TypeScript parser/transpiler crates; generated runtime TypeScript parses and matches its owners |
| `bundle-dce` | product output | Built Sky/Rest Static bundle budget limits and forbidden dead-code/environment markers |
| `tauri-surface` | product security schema | Tauri command/ACL/CSP/MIME surface and per-profile capability facts |
| `nls` | product data | Generated NLS message/key projections parse and agree with each other |
| `service-graph` | product data/wiring | Static workbench DI, service bag and Tauri state graph over Rest facts |
| `object-ownership` | product data | Per-object ownership contract, runtime registry paths/symbols, generated projections and command-ID uniqueness |
| `duplicate-identity` | product data | Provider-registration/ownership identity tables carry one row per key; static shell document ids stay unique |
| `surface-descriptor` | product schema/data | Canonical SurfaceDescriptor rows validate and match both generated Rust/TS projections and owner family counts |
| `surface-capability` | product boundary/data | Every routed capability/tier carries derived Service/IPC/surface attribution, guard, owner and anchors |
| `carrier-knowledge` | product store data | Persisted Container/Carrier knowledge families satisfy row, facet/measurement-subject, channel and placeholder laws |
| `functionality-registry` | product data | Functionality Catalog/Validate/Measure and Claims anchors; duplicate/empty/invalid rows and unresolved anchors fail closed |

Removed in task-380 (process/convention-only, with their rows, modules, input arms,
wrappers, tests and docs): `facts`, `knowledge-dce`, `derivations`,
`tauri-patch-boundary`, `build-config`, `dependency-pins`, `rest-cli-registry`,
`boundary-tokens` and `main-thread-policy`. Their owner implementations remain
(`Facts::Check`, `KnowledgeDCE`, `Derivation::Catalog`, `ToolsCore::BuildConfig`,
`Dependency::Manifest`, `Rest::CLI::Parser::Registry`,
`CodegenMainThreadProtocol`) and product freshness/provenance is owned by the
Build pipeline and the retained Gate/Checks rows. `ToolsCore::BuildConfig` is live
through the `Maintain Tools BuildConfig` CLI verb, the
`Tools::Derive::BuildConfigurationDomain` adapter and the `tools.build-config`
derivation row. The `derivations` helper modules `Validate::Derivation` and
`Registry::Derivation::Inputs` were deleted with the validator;
`Configuration/Validate/Derivations.json` and its JSON-boundary allowlist rule
were removed.

Task-419 removed the remaining dead owner helpers and CLI: the orphan `Fixture`
crate and its `Environment` tree (with the workspace member/dependency and the
FeatureConformance scan root), `Dependency::Check`, the
`Derivation::Catalog::Ledger_Findings` trampoline and the
`Tools TauriPatchBoundary` CLI verb/module/tests. `Derivation::Catalog::Validate`
and `ToolsCore::BuildConfig` stay because both have live derivation/test
consumers. Generated `Derivation::CargoTable`, migration Manifest rows, rustdoc and
root `Cargo.lock` must be refreshed by their owners (never hand-edited).

Task-438 removed the dead `Dependency::Drift` and `Dependency::Provenance`
modules (no callers or tests after task-419) and the callerless
`Registry::Drift::Findings` wrapper (`Findings_From` and its tests stay), and
retargeted the `Maintain.Codegen.Identity` renderer row to
`CodegenIdentity/Source/Identity/BuildInfo/RenderTypeScript.rs`. The `ValidateModel`
docs no longer describe a retained shared-framework ratchet; the generic
`--UpdateBaseline` flag stays sequential and uncached, and no retained validator
currently writes a baseline. Generated `Derivation::CargoTable`, stale Carrier
migration manifest rows and FeatureConformance artifacts remain owner-regenerated.

Task-380 also removed the Fixture baseline and `Test/Knowledge/FixtureEnvironment`
target, removed the unused `GeneratorRegistry::Input::Derived::Profile_Base`
fragment, retargeted dead GeneratorRegistry Gate labels to retained
gates/validators, trimmed unused `functionality-registry` inputs, renamed the
selected-validator Gate aggregate outcome from `ValidationHarnessCheck` to
`Validate`, and updated the Format exclusion header to name `CodegenCheck`.

## Gates

`Maintain Gate` (`CLI::Run::Inspect::Report::Gate::Fn`) runs `Gate::Fn()`, then
appends `Gate::Shell::Fn(&LandRoot)` and `MaintainBoundary`/`ElementBoundary`.
`Gate::Fn()` runs the retained `Gate::Checks::All()` rows (3: `CodegenCheck`,
`TypeScriptValidity`, `KnowledgeDCECheck`) and all `Registry::Derivation::Gates`
rows (8: `FeatureMatrixCheck`, `FeatureCoreCheck`, `FeatureConformanceGate`,
`ReactorDescriptorsCheck`, `LanguageAssociationsGate`, `AssetTablesGate`,
`CommandWireCheck`, `DecisionPolicyCheck`). Selected validators passed through
change-impact selection collapse into one `Validate` outcome from
`Gate::Incremental::Run_Validators`.

The former process gates (`FixtureEnvironment`, `GenerationCollisionCheck`,
`ProfileMatrixCheck`, `VariantCoverageCheck`, `ShardProvenanceCheck`,
`StructuralIntegrityCheck`, `StateAuthorityCheck`, `FeatureCoverageCheck`,
`FunctionalityRegistryCheck`, `BuildOrderCheck`, `WorkspaceTopologyCheck`,
`PerformanceBudgetCheck`) were removed in tasks 370/379/380.

## Regeneration after validator/gate cleanup

Generated artifacts/rustdoc are never hand-edited; regenerate through their owners:

- Maintain rustdoc tree: `cargo run -q -p Maintain -- Documentation` (Documentation owner; `Documentation/Rust/doc/**` is stale after the gate/validator removals).
- SurfaceDescriptor projections/derived rows: `cargo run -q -p Maintain -- Codegen Transport` (or `Maintain Build --Profile <profile>` for the full derivation/codegen pipeline).
- Ownership and size baseline: `cargo run -q -p Maintain -- Ownership`, then `cargo run -q -p Maintain -- Ownership --Check`; use `Ownership --AcceptSizeBaseline` only when the size baseline legitimately changes after review.
- Format/Template exclusion mirrors (header text now names `CodegenCheck`): `cargo run -q -p Maintain -- Format` (or `Maintain Template`), then `--Check`.
- Generated registry projections: `cargo run -q -p Maintain -- Build --Profile <profile>` (runs the RegistryProjectionPublish stage).

## Deferred verification (not run in the static-only cleanup)

- `cargo check -p Maintain --tests`; `cargo fmt --check`.
- `cargo test -q -p Maintain --test Validate`; targeted tests `Test/Validate`,
  `Test/ValidateProactor`, `Test/Gate`, `Test/Derivation`, `Test/Provenance`,
  `Test/VerifyCacheGc`, `Test/KnowledgeDCE`.
- `cargo run -q -p Maintain -- Validate --Only dto-contracts,runtime-ts`;
  `cargo run -q -p Maintain -- Gate` smoke when authorized.
