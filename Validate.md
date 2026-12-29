# `Maintain Validate` — the Rust static validation harness

`Script/Validate/**` (ten Node validators, their hand-written TOML reader, regex
extractors, property tests and ratchet baseline) has been
replaced by one reusable Rust framework under
`Element/Maintain/Configuration/Source/Validate/`. There is no Node validation
shard left; `Script/Validate/` is removed.

## Commands

```powershell
cargo run -q -p Maintain -- Validate                       # hard errors fail; tracked debt is a warning
cargo run -q -p Maintain -- Validate --Strict              # warnings fail too
cargo run -q -p Maintain -- Validate --Only profiles,defines --Json
cargo run -q -p Maintain -- Validate --Only shared-framework --UpdateBaseline
cargo run -q -p Maintain -- Validate --Only bundle-dce --Dir Element/Sky/Target/Static --MaxTotalBytes 5242880 --Require --Production
cargo test -q -p Maintain --test Validate                  # extractor/property/TOML/helper and synthetic-fixture negative tests
```

Exit codes: `0` pass; `1` hard error (or any warning with `--Strict`); `2` bad
flags (clap). `--Json` prints `{ name, ok, strict, counts, results }`. Flags are
PascalCase on the `Validate` verb (`--Only`, `--Strict`, `--Json`, `--Quiet`,
`--UpdateBaseline`, `--Dir`, `--MaxTotalBytes`, `--MaxFileBytes`,
`--Require`, `--Production`, `--Changed`, `--Affected`, `--Owner`,
`--Generator`, `--Plan`).

## Change-impact selection

`Validate --Changed`, `--Affected <paths>`, `--Owner <names>` and
`--Generator <ids>` select only the checks impacted by a change set during
iteration; the plain `Validate` run remains the full matrix for checkpoints.
The selector (`Validate::Select`) reads the existing metadata and adds no
second registry:

- a changed file that matches a `VerificationMatrix::Registry::Rows` row
  `Source` (or the module directory of a `*.rs` source), a unit/vitest anchor,
  an evidence path or a built-in scenario definition selects that row's
  structural gates, unit/vitest tests, packaged probes and negative controls;
- a changed file that matches a `Registry::Generators`,
  `Registry::Derivations` or `Registry::Other_Artifacts` `Source`, `Inputs`
  (paths, directories, globs) or `Outputs` selects that generator/ledger row,
  its `Gate`, and ledger rows that consume its outputs;
- a validator expands to every matrix row that declares it; a ledger `Gate`
  that names a registered validator selects that validator and a named gate
  selects the gate;
- any changed file with no matrix row, generator, ledger or scenario mapping
  selects the complete matrix and is listed under `unmapped`; the fallback is
  explicit and never guesses that an unmapped file is unaffected.

`--Changed` reads `git status --porcelain --untracked-files=all` in the Land
root and every nested `.gitmodules` submodule (read-only). The plan is
deterministic and every selected check carries its reasons: text mode prints
`SELECT` lines before the validator report, and `--JSON` adds a `selection`
key (`Land.ImpactSelection/1`) to the existing report object. `--Plan` prints
the plan (or the full matrix plan when no selection filter is given) and runs
no validator. `--Only` still intersects the selected validators and keeps
unknown names so they are reported as before. Selected validators run
in-process; the selected unit/vitest anchors, scenarios and packaged probes are
reported with their reasons and run through their existing owners (`cargo
test`, vitest, `Maintain Test --Scenario <id>`), so iteration can run only the
impacted subset while checkpoints run the full `Validate` and full test matrix.

Root `package.json` scripts now call the Rust verb:

| Script            | Command                                                       |
| ----------------- | ------------------------------------------------------------- |
| `Validate`        | `cargo run -q -p Maintain -- Validate`          |
| `Validate:Strict` | `cargo run -q -p Maintain -- Validate --Strict` |
| `Validate:Self`   | `cargo test -q -p Maintain --test Validate`     |

## Framework API

`Element/Maintain/Configuration/Source/Validate.rs` declares the shared harness:

- `Validate::Report::Report` — `{ Name, Results }`; `Report::New`,
  `.Check(Check, Condition, Detail)`, `.Error`, `.Warn`, `.Info`, `.Pass`,
  `.Extend`, `.Counts`, `.Ok(Strict)`, `.To_Json(Strict)`,
  `.Print(Json, Quiet, Strict)`. `Level::{Error, Warning, Info, Pass}`.
- `Validate::Options::Struct` — the shared option bag; `Root_Path()` resolves
  the Land root through `Runtime::Root::Fn::Fn`, `Only_Names()` splits `--Only`.
- `Validate::Registry::{Checker, All, Find}` — the static view over the one
  validator table, `crate::Registry::Validators()`. A checker is
  `{ Name: &'static str, Run: fn(&Options::Struct) -> Report }`, projected from
  the registry row that owns name, description and runner. Add a validator once
  to `Registry::Validators()` and the CLI, the aggregated run and the tests all
  see it.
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
  `Write_Json` used only by `--UpdateBaseline`.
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

## Validators

The validator set, names and execution order are owned by
`crate::Registry::Validators()` in
`Element/Maintain/Configuration/Source/Registry.rs`; `Validate::Registry::All()`
projects that table to `{ Name, Run }` and is the only list the CLI, the
aggregated run, the `verification-matrix` validator and the tests read. Each
registry row owns its `Name` (the `--Only` spelling), its `Description` and its
`Run` entry point, including the tool-owned validators adapted through
`Validate::Registry`. Read `Registry::Validators()` for the current registry
instead of maintaining a second hand-written list here.

## Update modes

- Intentional generator/profile change: generated artifacts are checked by
  their owning gate (`Maintain Gate`, `Maintain Codegen --Check`,
  `Maintain Provenance --Check` and the freshness commands); there is no
  snapshot update switch.
- Ratchet debt went down:
  `cargo run -q -p Maintain -- Validate --Only shared-framework --UpdateBaseline`,
  then review
  `git diff -- Element/Maintain/Configuration/Validate/Baseline/shared-framework.json`.
  Debt going **up** is an error until the new occurrence is fixed.
- Never update a baseline to silence a real finding without checking the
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
