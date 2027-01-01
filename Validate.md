# `Maintain Validate` - the Rust static validation harness

`Script/Validate/**` (ten Node validators, their hand-written TOML reader, regex
extractors, property tests and ratchet baseline) has been replaced by one
reusable Rust framework under `Element/Maintain/Configuration/Source/Validate/`.
There is no Node validation shard left; `Script/Validate/` is removed.

## Commands

```powershell
cargo run -q -p Maintain -- Validate                       # hard errors fail; tracked debt is a warning
cargo run -q -p Maintain -- Validate --Strict              # warnings fail too
cargo run -q -p Maintain -- Validate --Only derivations,defines --JSON
cargo run -q -p Maintain -- Validate --Only shared-framework --JSON
cargo run -q -p Maintain -- Validate --Only shared-framework --UpdateBaseline
cargo run -q -p Maintain -- Validate --Only bundle-dce --Dir Element/Sky/Target/Static --MaxTotalBytes 5242880 --Require --Production
cargo test -q -p Maintain --test Validate                  # extractor/property/TOML/helper and synthetic-fixture negative tests
```

Exit codes: `0` pass; `1` hard error (or any warning with `--Strict`); `2` bad
flags (clap). `--JSON` prints `{ name, ok, strict, counts, results }`. Flags are
PascalCase on the `Validate` verb (`--Only`, `--Strict`, `--JSON`, `--Quiet`,
`--UpdateBaseline`, `--Dir`, `--MaxTotalBytes`, `--MaxFileBytes`, `--Require`,
`--Production`, `--Changed`, `--Affected`, `--Owner`, `--Generator`, `--Shard`, `--Plan`).

## Change-impact selection

`Validate --Changed`, `--Affected <paths>`, `--Owner <names>` and
`--Generator <ids>` select only the checks impacted by a change set during
iteration; the plain `Validate` run remains the full matrix for checkpoints. The
selector (`Validate::Select`) reads the existing metadata and adds no second
registry:

- a changed file that matches a `VerificationMatrix::Registry::Rows` row
  `Source` (or the module directory of a `*.rs` source), a unit/vitest anchor,
  an evidence path or a built-in scenario definition selects that row's
  structural gates, unit/vitest tests, packaged probes and negative controls;
- a changed file that matches a `Registry::Generators`, `Registry::Derivations`
  or `Registry::Other_Artifacts` `Source`, `Inputs` (paths, directories, globs)
  or `Outputs` selects that generator/ledger row, its `Gate`, and ledger rows
  that consume its outputs;
- explicit validator/gate input declarations (`Registry::Validators`,
  `Registry::Derivation_Gates`, `VerificationMatrix::Registry::Gate_Inputs`)
  declare `File` (path, directory or glob), `Owner` (`Registry::Owners` name)
  and `Digest` (ledger input/output selector, `path#Section`) inputs. A changed
  file or explicit `--Owner` that matches a declared input selects that
  validator or gate directly; a selected generator/ledger row matches
  declarations by its `Source`, `Inputs`, `Outputs`, owner and selectors, so a
  broad generator change narrows to the validators and gates that declare its
  inputs instead of falling back to the full matrix. `Maintain Validate`
  (`verification-matrix`) refuses a validator, derivation gate or named gate
  with no declared inputs, an unregistered owner, an unknown digest selector or
  an unreferenced named-gate declaration;
- a validator expands to every matrix row that declares it; a ledger `Gate` that
  names a registered validator selects that validator and a named gate selects
  the gate;
- `--Shard <names>` selects the checks mapped to `Store::Shard` knowledge
  shards (the closed `Foundation`, `Contract`, `Interface`, `Inventory`,
  `Lifecycle`, `Projection`, `Workflow`, `Runtime`, `Flow`, `Build`,
  `Knowledge`, `Upstream` and `Derived` shards); `Validate::Shard` reuses the
  single `Store::Shard` taxonomy and the existing declared inputs and paths, so
  a changed file under `Substrate/Store/Source/<Domain>/...`, a
  `Target/Knowledge.redb#<Section>` selector or a ledger entry touching a shard
  expands to every validator, gate and matrix row whose declared inputs map to
  that shard. `Plan.Shards` lists the selected shards in `Store::Shard::All`
  order, the full plan lists every shard and an unchanged plan lists none;
- any changed file with no matrix row, generator, ledger, scenario or declared
  input mapping selects the complete matrix and is listed under `unmapped`; the
  fallback is explicit and never guesses that an unmapped file is unaffected.

`--Changed` reads `git status --porcelain --untracked-files=all` in the Land
root and every nested `.gitmodules` submodule (read-only). The plan is
deterministic and every selected check carries its reasons: text mode prints
`SELECT` lines before the validator report, and `--JSON` adds a `selection` key
(`Land.ImpactSelection/1`) to the existing report object. `--Plan` prints the
plan (or the full matrix plan when no selection filter is given) and runs no
validator. `--Only` still intersects the selected validators and keeps unknown
names so they are reported as before. Selected validators run in-process; the
selected unit/vitest anchors, scenarios and packaged probes are reported with
their reasons and run through their existing owners (`cargo test`, vitest,
`Maintain Test --Scenario <id>`), so iteration can run only the impacted subset
while checkpoints run the full `Validate` and full test matrix.

Root `package.json` scripts now call the Rust verb:

| Script            | Command                                         |
| ----------------- | ----------------------------------------------- |
| `Validate`        | `cargo run -q -p Maintain -- Validate`          |
| `Validate:Strict` | `cargo run -q -p Maintain -- Validate --Strict` |
| `Validate:Self`   | `cargo test -q -p Maintain --test Validate`     |

## Framework API

`Element/Maintain/Configuration/Source/Validate.rs` declares the shared harness:

- `Validate::Report::Report` - `{ Name, Results }`; `Report::New`,
  `.Check(Check, Condition, Detail)`, `.Error`, `.Warn`, `.Info`, `.Pass`,
  `.Extend`, `.Counts`, `.Ok(Strict)`, `.To_JSON(Strict)`,
  `.Print(JSON, Quiet, Strict)`. `Level::{Error, Warning, Info, Pass}`.
- `Validate::Options::Struct` - the shared option bag; `Root_Path()` resolves
  the Land root through `Runtime::Root::Fn::Fn`, `Only_Names()` splits `--Only`.
- `Validate::Registry::{Checker, All, Find}` - the static view over the one
  validator table, `crate::Registry::Validators()`. A checker is
  `{ Name: &'static str, Run: fn(&Options::Struct) -> Report }`, projected from
  the registry row that owns name, description and runner. Add a validator once
  to `Registry::Validators()` and the CLI, the aggregated run and the tests all
  see it.
- `Validate::Run(&Options)` - runs the selected checkers in registry order,
  prefixes each row with `[<validator>]`, reports unknown `--Only` names as
  errors and isolates a panicking validator as
  `[<validator>] validator crashed`.
- `Validate::Command::Fn(...)` - the `Maintain Validate` handler wired from
  `CLI::Verb::Enum::Validate` and `CLI::Run::Contract::Dispatch::Fn` (those two
  files are owned by the CLI migration agent; the arm calls
  `crate::Validate::Command::Fn`).
- `Validate::Repository` - read-only helpers: lossy UTF-8 read with BOM strip,
  strict JSON, SHA-256 through `Hosted::Digest::File::Fn`, name-sorted walk,
  diff/sample/line/byte formatting and the deterministic tab-indented
  `Write_Json` used only by `--UpdateBaseline`.
- `Validate::Parse` - real parsers, no regex/text extraction of AST data: `toml`
  crate for TOML, `serde_json` for JSON, `syn::parse_file` for Rust
  (descriptors, presets, icon keys, define tables, generated handler lists, key
  arrays, language match arms, runtime call sites, Tauri plugin paths, the fact
  generator's `Table!` calls), the shared `Syntactic::TypeScript::Parse::File`
  OXC boundary for TypeScript/JavaScript (define tables, env reads,
  `__LandTiers` reads, runtime TS API usage, Tier unions/Pick rows,
  ChannelRouteTier, `ResolveDefines` and astro define blocks), plus the
  byte-length-preserving `Strip_Comments`, `Mask_Strings` and `Astro_Masked`
  lexical helpers.
- `Validate::Derivation` - typed derivation facade: `Provider` (`Facts`,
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

The snapshot below is the current execution order (45 rows). If it ever
disagrees with `Registry::Validators()`, the registry wins; update this table
when a validator row is added or removed.

| Validator               | Purpose                                                                                                                                                                                                                                                                                                                               |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `defines`               | Runtime build-define tables agree with their authored owners                                                                                                                                                                                                                                                                          |
| `tauri-config`          | Tauri configuration invariants                                                                                                                                                                                                                                                                                                        |
| `dto-contracts`         | DTO wire-name, alias, optionality and certificate contract checks                                                                                                                                                                                                                                                                     |
| `runtime-ts`            | Generated runtime TypeScript parses and matches its owners                                                                                                                                                                                                                                                                            |
| `fact-keys`             | Derived fact key tables agree with protocol facts and `Route.rs`                                                                                                                                                                                                                                                                      |
| `facts`                 | Rest fact snapshot exists and is fresh                                                                                                                                                                                                                                                                                                |
| `knowledge-dce`         | Knowledge DCE plan, certificate, state and route dispatch parity                                                                                                                                                                                                                                                                      |
| `shared-framework`      | Shared-framework hard rules and ratchet baselines (see below)                                                                                                                                                                                                                                                                         |
| `bundle-dce`            | Bundle DCE decisions agree with their owners                                                                                                                                                                                                                                                                                          |
| `derivations`           | Derivation catalog metadata, generation ledger, certificates and profile/feature matrix                                                                                                                                                                                                                                               |
| `provenance`            | Generated-artifact provenance manifest digests are fresh; declared generated outputs (including directory outputs, JSON certificates and TOML metadata) carry no stale source/module paths or template markers (findings include the owning ledger row's exact regeneration command)                                                                                                                                                                                                                                                                              |
| `tauri-surface`         | Tauri command/ACL/CSP/MIME surface and per-profile capabilities                                                                                                                                                                                                                                                                       |
| `tauri-scripts`         | Embedded Tauri runtime scripts parse and carry no unresolved placeholders                                                                                                                                                                                                                                                             |
| `tauri-global-api`      | Tauri global API stays lazy                                                                                                                                                                                                                                                                                                           |
| `tauri-patch-boundary`  | Vendored Tauri/Tao/Wry patch registry and helper wiring                                                                                                                                                                                                                                                                               |
| `build-config`          | Cargo/Tauri build configuration invariants                                                                                                                                                                                                                                                                                            |
| `nls`                   | NLS localization artifacts and typed projections are current                                                                                                                                                                                                                                                                          |
| `coverage-matrix`       | Derived coverage summary tables                                                                                                                                                                                                                                                                                                       |
| `service-graph`         | Static workbench DI, service bag and Tauri state graph                                                                                                                                                                                                                                                                                |
| `oxc-facade`            | OXC parser facade boundaries                                                                                                                                                                                                                                                                                                          |
| `acronym-naming`        | Canonical acronym casing in first-party names                                                                                                                                                                                                                                                                                         |
| `dependency-graph`      | Dependency graph policy and layering                                                                                                                                                                                                                                                                                                  |
| `dependency-pins`       | Typed upstream/dependency pin manifest agrees with Cargo, package, pnpm, product and gitlink pins                                                                                                                                                                                                                                     |
| `test-applicability`    | Upstream test applicability overlay and owners                                                                                                                                                                                                                                                                                        |
| `inventory-drift`       | Authored inventory drift                                                                                                                                                                                                                                                                                                              |
| `generator-scripts`     | No maintained generator or wrapper scripts under `Element`                                                                                                                                                                                                                                                                            |
| `json-boundary`         | JSON is only used at wire, fixture or report boundaries                                                                                                                                                                                                                                                                               |
| `boundary-tokens`       | Protocol handlers decode JSON through the shared boundary runtime, not raw `JSON.parse`/`serde_json`                                                                                                                                                                                                                                  |
| `certificate-literals`  | Certificates are built and rendered through `Hosted::Provenance::Emit`, not literal builders                                                                                                                                                                                                                                          |
| `silent-failure`        | No swallowed failures in first-party source                                                                                                                                                                                                                                                                                           |
| `main-thread-policy`    | MainThread protocol policy invariants                                                                                                                                                                                                                                                                                                 |
| `ownership`             | Generated artifact ownership map, declared consumers and internal-JSON drift                                                                                                                                                                                                                                                          |
| `build-order`           | Build-order producer/stage dependency graph: acyclic and no new unowned generated inputs                                                                                                                                                                                                                                              |
| `workspace-topology`    | Workspace topology projection: package exports/dependencies, tsconfig paths, source aliases, Cargo members/workspace dependencies and ownership inputs                                                                                                                                                                                |
| `environment-registry`  | Environment registry rows are unique and raw `std::env::var`/`process.env` reads stay ratcheted outside `Hosted::Environment::Read` (Rust) and the generated `EnvironmentRegistry/Reader.ts` read/write helpers (TypeScript); accessor freshness is owned by `CodegenCheck` and the raw-read scan/baselines by `Build_Env_Read_Check` |
| `verification-matrix`   | Typed verification matrix: every invariant has a check, every probe has a negative control, and every registered validator and packaged conformance scenario is mapped                                                                                                                                                                |
| `object-ownership`      | Per-object ownership family contract, runtime registries, generated projections and command-ID uniqueness                                                                                                                                                                                                                             |
| `readiness-literals`    | Readiness timeout/retry values come from the authored policy and raw polling timers are ratcheted                                                                                                                                                                                                                                     |
| `port-channel-literals` | Fixed endpoint ports and canonical channel wires come from generated owners, not raw literals                                                                                                                                                                                                                                         |
| `duplicate-identity`    | Provider-registration, ownership, channel and static DOM identity tables carry one row per key                                                                                                                                                                                                                                        |
| `doc-links`             | Authored Markdown generated-path references resolve to existing or declared artifacts                                                                                                                                                                                                                                                 |
| `session-scope`         | Module-level mutable maps in bridge/relay paths are registered session state or ratcheted legacy rows                                                                                                                                                                                                                                 |
| `execution-spawn`       | Raw spawn, runtime, pool and process construction live in `Hosted::Execution`, not per-Element sites                                                                                                                                                                                                                                  |
| `reload-lifecycle`      | Reload and restart flows use the ordered lifecycle owner phases                                                                                                                                                                                                                                                                       |
| `bbtree-adoption`       | First-party stateful/derived collections use bbtree BBTreeMap/BBTreeSet; std BTreeMap/BTreeSet/HashMap/HashSet are rejected with documented exceptions only, and generated-code templates and generated Rust outputs must emit bbtree maps                                                                                                                                                                              |

The `golden` validator and `Validate --Update` were removed; `provenance` owns
output digests and headers and `ownership` owns unowned generated artifacts.

## bbtree adoption guard

`bbtree-adoption` (`Validate/Check/BBTree_Adoption.rs`) rejects new std
`BTreeMap`/`BTreeSet`/`HashMap`/`HashSet` code and imports under `Substrate`,
`Element` and `Container`; first-party stateful/derived collections use
`bbtree::unsync::{BBTreeMap, BBTreeSet}`. The scanner masks comments and
string/char/raw-string literals, so external/upstream type-name mappings,
`#[schemars(with = "...")]` schema annotations, validator token tables and doc
prose stay allowed. String/raw-string literals in non-test first-party source
are scanned for generated-code templates that inject std map types (for
example `std::collections::BTreeMap` or `BTreeMap<`/`BTreeMap::`); a justified
`Template_Exception` covers non-template literals such as the `schemars`
schema annotation in `Policy/Registry.rs`. Generated Rust outputs under
`Element/**/Generated/**` and `.config/land/generated/**` are also scanned;
stale artifacts fail `no-generated-std-map` until regenerated from their
bbtree-emitting template (`Generated_Exceptions` is empty). There is no legacy ratchet:
task-471 migrated the remaining Elements and the baseline is zero; a
deliberate non-fit std collection needs a justified `Exception` row in the
validator source. Verification is deferred
under the current build hold (`Maintain Validate --Only bbtree-adoption`, the
`bbtree_adoption` unit tests in `Maintain Test --Validate`, `Maintain Gate`).

### Generated artifact marker and path guidance

The `provenance` validator also scans declared generated outputs from the
generator ledger: code, Markdown, protocol files, npm configuration (`.npmrc`),
JSON certificates, TOML metadata and declared output directories walked
recursively. It reports stale
first-party source/module paths (`generated-stale-path`) and stale markers
(`generated-stale-marker`): std map names in comments/strings (code tokens stay
with `bbtree-adoption`) and retired crate/module paths such as
`Maintain::Codegen::`, `Codegen::Generator::Surface::Policy::` and
`Codegen::Generator::Services::Record::Manifest`. Marker scanning applies to
every scanned text output, including JSON certificates and TOML metadata. Path
scanning covers file, module and directory references, including brace selectors on an existing base
path, and treats an extensionless module reference as current when the path or
its `.rs`/`.ts`/`.tsx` sibling exists. Each finding names the owning producer,
ledger row ID and exact regeneration command; `Generated_Scan::Regen_Commands`
returns the distinct non-empty commands in finding order and `Regen_Summary`
joins them for the single `Info` row `Run` emits when generated findings remain.
Generated artifacts are never hand-edited. Build-output `Target` paths,
placeholders, globs and non-file ledger selectors (including `#` section outputs)
are skipped; non-declared
generated files are not scanned (they belong to other owners and fixtures).
Negative controls in `Element/Maintain/Test/Validate.rs` cover stale
file/module paths, declared directory outputs, Markdown, JSON certificates,
TOML metadata, protocol and `.npmrc` outputs, std map markers in Markdown,
JSON and TOML outputs, retired crate/module markers in JSON, TOML, protocol, `.npmrc`,
`.css`/`.yaml`/`.yml` and `.d.ts` outputs, fresh `.rs`/`.ts`/`.tsx` sibling resolution, fresh brace selectors, current
crate/module markers, fresh RunSwitch/BuildVariable/BuildFallback/BuildTarget/RunArgument/RunFallback/RunVariable/DocumentationCore/MaintainDeclaration split roots, std-map word-boundary controls, ignored non-declared artifacts, duplicate path-token
dedup, embedded-prefix boundary and `?`/`[` glob controls, lowercase `target`
and parent (`..`) path controls, skipped `Target`/`target`/`.git`
subdirectories and non-scannable files under declared output directories, `.css`/`.html`/`.yaml`/`.yml`
and `.tsx` text extensions and declared `Target` output roots (ignored);
`Generated_Scan::Regen_Commands` deduplicates non-empty commands in finding
order and skips empty commands (clean fixtures and a pure finding-order control
assert this), while `Regen_Clause` falls back to producer/row guidance for an
empty command. Generated outputs with std-map code tokens leave those tokens to
`bbtree-adoption` while retired module markers are still reported here.
Generator-ledger and validator/gate/matrix metadata paths are checked by
`registry_metadata_paths_exist_and_have_no_retired_split_roots`, and cross-owner
change-impact prefixes by
`cross_owner_prefixes_exist_cover_verification_leaves_and_reject_retired_split_roots`
(both anchored under `contract.provenance`).

Current owning regeneration commands (run in the authorized verification
phase, then refresh provenance with `Maintain Provenance` /
`Maintain Provenance --Check`):

- `cargo run -q -p Maintain -- Codegen DTO` - Contract.rs, DTO `.d.ts`
  headers and the DTO Certificate.json.
- `cargo run -q -p Maintain -- Tools TauriSurface Generate` - Tauri
  Certificate.json.
- `cargo run -q -p Maintain -- Ownership` then
  `Maintain Ownership --AcceptSizeBaseline` - Ownership.toml and settled sizes.
- `cargo run -q -p Maintain -- Codegen Tier` - Wind Tier.ts.
- `cargo run -q -p Maintain -- Codegen Surface` - Mountain
  Override/Surface/Surfaces.rs.
- `cargo run -q -p Maintain -- Codegen Services` - Common ServiceRegistry.rs
  and Sky Bridge Services.Registry.ts/Services.Table.ts.
- `cargo run -q -p Maintain -- Codegen Transport` - Mountain
  Configuration/Generated/Transport/Manifest.rs.

## Shared-framework rules

`shared-framework` (`Validate/Check/Shared_Framework.rs`) has two layers: hard
rules that always fail, and production anti-pattern ratchets compared with the
removal-only baseline at
`Element/Maintain/Configuration/Validate/Baseline/shared-framework.json`.

### Hard rules

- `.fcd` is not reintroduced in authored trees. The scan covers `Element`,
  `Substrate`, `Container`, `Script`, `Documentation`, `Model`, `Require`,
  `.config`, `.github`, `.vscode`, `.cargo` and the top-level authored files,
  skipping build output, vendored dependencies and generated rustdoc. Only the
  validator's own sources/tests and this reference document may name the
  literal.
- `PartZIndex` remains in the `Disabled` list of
  `Element/Rest/Configuration/Source/Rewrite/Shapes/Payload/Table/Payload_Table.rs`
  (parsed with `syn`), and built Sky/Rest assets under
  `Element/Sky/Target/Static` and `Element/Rest/Target/Static` contain no
  `data-land-part-zindex` marker.
- Generated artifacts under `.config/land/generated` contain no
  `TODO`/`FIXME`/`PLACEHOLDER`/`todo!`/`unimplemented!` marker.
- Authored JSON manifests parse strictly: root `package.json`, `tsconfig.json`,
  `jsconfig.json`, `turbo.json`; each `Element/<Name>/package.json`,
  `tsconfig.json`, `tsconfig.check.json`, `jsconfig.json`; Mountain
  `tauri.conf.json`, `tauri.conf.prod.json`, `tauri.microsoftstore.conf.json`;
  and `Element/Mountain/capabilities/*.json` plus
  `Element/Mountain/gen/schemas/*.json`.
- No `Substrate` crate depends on an `Element` crate (layering), checked over
  every `Substrate/**/Cargo.toml` dependency table.

### Ratchet rules

A ratchet fails when its measured production count is above the baseline
allowance. The 17 rules are:

| Rule                          | Language   | Production anti-pattern                                              | Replacement owner / allowlist                                                                                                                                                                                                                                                                                                      |
| ----------------------------- | ---------- | -------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `lock_unwrap`                 | Rust       | `.lock()`/`.read()`/`.write()` followed by `.unwrap()`/`.expect()`   | `Hosted::Poison::Recover::Fn` with `unwrap_or_else`; no allowlist                                                                                                                                                                                                                                                                  |
| `ignored_io_write`            | Rust       | `let _ = fs::{write,rename,create_dir_all,copy}` (or `std::fs::...`) | propagate or log required IO; `Hosted::File::WriteAtomic::Fn`; no allowlist                                                                                                                                                                                                                                                        |
| `empty_object_fallback`       | Rust       | `unwrap_or_else` returning `"{}"`                                    | do not replace a serialization failure with `{}` before persistence; no allowlist                                                                                                                                                                                                                                                  |
| `reqwest_client_new`          | Rust       | `reqwest::Client::new()`                                             | build the client with an explicit timeout; no allowlist                                                                                                                                                                                                                                                                            |
| `chars_next_unwrap`           | Rust       | `.chars().next().unwrap()`                                           | `Hosted::Text::Next_Char::Fn`; no allowlist                                                                                                                                                                                                                                                                                        |
| `to_string_pretty_fallback`   | Rust       | `to_string_pretty` followed by `unwrap_or_else` returning `"{}"`     | do not write `{}` when pretty serialization fails; no allowlist                                                                                                                                                                                                                                                                    |
| `hex_outside_hosted`          | Rust       | direct `hex::encode`/`hex::decode` outside `Hosted::Hex`             | `Hosted::Hex::Fn` or `Hosted::Hex::Decode::{Fn,Strict}`; only `Hosted::Hex` owns the `hex` crate call; no allowlist                                                                                                                                                                                                                |
| `local_record_escape_codec`   | Rust       | local `Escape`/`Unescape` backslash record codec definitions         | `Hosted::Escape::Record::{Fn,Unescape}`; only the Hosted record codec owns backslash record escaping; no allowlist                                                                                                                                                                                                                 |
| `local_wildcard_backtracking` | Rust       | local `(mut Star, mut Mark)` wildcard backtracking loop              | `Hosted::Glob::{Match,Match_Escaped,Match_Segments}`; no allowlist                                                                                                                                                                                                                                                                 |
| `direct_fs_write`             | Rust       | direct `fs::write(`                                                  | `Hosted::File::{WriteAtomic,WriteAtomicBytes,WriteChanged,WriteChangedBytes}`; allowlist `Substrate/Hosted/Source/File/`                                                                                                                                                                                                           |
| `raw_regex_compile`           | Rust       | direct `Regex::new(`                                                 | `Hosted::Regex::{Compile::Fn,Cache::Fn}`; allowlist `Substrate/Hosted/Source/Regex/`                                                                                                                                                                                                                                               |
| `ambient_clock`               | Rust       | `Instant::now()` / `SystemTime::now()`                               | `Hosted::Time::{Now_Millis,Now_Seconds,Now_Micros,Now_Nanos,Unix_Millis,Unix_Nanos,Clock}`; allowlist `Substrate/Hosted/Source/Time/`, `Substrate/Hosted/Source/Process/`, `Substrate/Hosted/Source/Platform/Process.rs`, `Substrate/Hosted/Source/Platform/Process/`                                                              |
| `epoch_conversion`            | Rust       | `duration_since(UNIX_EPOCH)` (optional `std::time::`/`SystemTime::`) | `Hosted::Time::{Unix_Millis::Fn,Unix_Nanos::Fn}`; allowlist `Substrate/Hosted/Source/Time/`, `Substrate/Hosted/Source/File/`                                                                                                                                                                                                       |
| `default_hasher`              | Rust       | `DefaultHasher::new()` / `DefaultHasher::default()`                  | `Hosted::Digest::{Fnv64,Stream,Bytes}`; allowlist is only the seven persisted/external-ID sites (`Grove/.../MachineID.rs`; Mountain `GetWorkSpaceIdentifier.rs`, `WorkspaceWire.rs`, `EnvironmentProvider.rs`, `GetEncodedLanguageIDImpl.rs`, `ContentHash.rs`, `WorkSpacesRouter.rs`); the digest owner itself is not allowlisted |
| `local_atomic_write`          | Rust       | local `fn Write_Atomic` / `fn Write_Atomic_Bytes` definition         | `Hosted::File::{WriteAtomic,WriteAtomicBytes,WriteChanged,WriteChangedBytes}`; allowlist `Substrate/Hosted/Source/File/`                                                                                                                                                                                                           |
| `raw_ts_clock`                | TypeScript | `Date.now()`, `performance.now()`, zero-argument `new Date()`        | `Common Clock` `SystemClock.WallMillis`/`Uptime`; allowlist `Element/Common/TypeScript/Function/Clock.ts`                                                                                                                                                                                                                          |
| `raw_ts_timer`                | TypeScript | `setTimeout(...)` / `setInterval(...)` (optional `window.` prefix)   | `Common Clock` `ScheduleTimeout`/`ScheduleInterval`/`Sleep`; allowlist `Element/Common/TypeScript/Function/Clock.ts`, `Element/Wind/Source/Shim/AsyncProxy.ts`                                                                                                                                                                     |

### Scan scope and exclusions

- Rust ratchets scan `.rs` under `Element`, `Substrate` and `Container`; they
  skip `Target`, `node_modules`, `.git`, `Test`/`Tests`/`tests`, `Generated`,
  `dist`, `Documentation`, `fixtures`, `.turbo`, `.astro`, `coverage`, test file
  names (`test.rs`, `tests.rs`, `*_test.rs`, `*_tests.rs`, `*.test.rs`,
  `*.tests.rs`, `*-test.rs`, `*-tests.rs`), items carrying `#[cfg(test)]` (line
  ranges parsed with `syn`), comment lines and the validator's own source. The
  test-harness prefixes
  `Element/Mountain/Configuration/Source/IPC/ReactorConformance/`,
  `Element/Mountain/Lower/Configuration/Source/TrackTest/` and
  `Substrate/Constructive/Source/Requirement/Requirements_Test/` are skipped for
  every rule.
- TypeScript ratchets scan `.ts`, `.tsx`, `.mts`, `.cts`, `.mjs`, `.cjs`, `.js`
  and `.jsx` under `Element/Sky/Source`, `Element/Cocoon/Source`,
  `Element/Wind/Source` and `Element/Common/TypeScript`; they skip `Target`,
  `target`, `node_modules`, `.git`, `Test`/`Tests`/`tests`/`__tests__`,
  `TestHarness`, `vendor`/`vendored`/`third_party`, `Generated`/`generated`,
  `dist`, `Documentation`, `fixtures`/`fixture`/`testdata`, `coverage`,
  `.turbo`, `.astro`, `Dependency`, `doc`, test/spec files, `.d.ts` files, line
  and block comments, and allowlisted paths.
- A rule's `Allowed_Paths` entries are exact files or directory prefixes ending
  in `/`; the allowlists name the shared Hosted/Common owners and the
  persisted/external-ID exceptions listed above. Do not add a site to an
  allowlist to silence a new finding; fix the site or move it into the owner.

### Baseline semantics (removal-only)

The baseline file is schema 1 with `Policy: "removal-only"` and a `Rules` object
mapping each rule ID to its allowed production count. `GeneratedBy` records the
update command and `Note` repeats the policy.

- Check mode: a rule missing from the baseline is an `Error`; a count above its
  allowance is an `Error` (`ratchet <id> regressed`); a count below is `Info`
  (`debt reduced`); equality is `Pass`; a missing baseline file is a `Warning`
  per rule; an unparsable baseline is an `Error`.
- `--UpdateBaseline`: reads the existing baseline and refuses the whole update
  when any existing rule count would rise or when a rule with a measured count
  above zero has no baseline entry. It reports `ratchet <id> grew` /
  `ratchet <id> is not in the baseline`, `baseline not updated`, and writes
  nothing. It never raises an allowance or adds an unmeasured allowance.
  Reductions are accepted and locked in; a missing baseline file is seeded with
  the measured counts (the original bootstrap behavior). An invalid existing
  baseline is an `Error` and nothing is written.
- The update command is
  `Maintain Validate --Only shared-framework --UpdateBaseline`; review
  `git diff -- Element/Maintain/Configuration/Validate/Baseline/shared-framework.json`
  before keeping it. A rise is real debt: fix the site or move the behavior into
  the shared owner; never raise the baseline to hide it. Concurrent edits may
  only lower counts (reported as reduced debt); any rise is a regression.
- Hard rules in the same validator always fail and have no baseline.

## Gates

`Maintain Gate` (`CLI::Run::Inspect::Report::Gate::Fn`) runs `Gate::Fn()`, then
appends `Gate::Shell::Fn(&LandRoot)` and the
`MaintainBoundary`/`ElementBoundary` outcomes. It fails when any outcome is
false; it never stops at the first failure. Each outcome is
`Gate::Outcome::Struct { Name, Passed, Detail }`.

`Gate::Fn()` (`Gate.rs`) builds 46 shared-model rows and then extends them with
`Gate::Derivation::Fn()`, which runs every `Registry::Derivation_Gates()` row in
registry order (17 rows at this revision). `Gate::Shell::Fn` adds
`ShellAllowlist`, `ShellShebang` and `ShellInvocation`. Read `Gate.rs` and
`Registry::Derivation_Gates()` for the current names and order. The rows added
or changed in the recent revamp are:

Shared-model rows (`Gate::Fn`):

- `ImplementationStateCheck`, `Services_Parity`, `FixtureEnvironment`
- `GenerationRegistryCheck`, `GenerationCollisionCheck`,
  `GenerationSpliceCheck`, `GenerationProvenanceCheck`, `TypeScriptValidity`
- `KnowledgeDCEServicesCheck`, `KnowledgeDCEProfileCheck`,
  `KnowledgeDCERouteCheck`
- `ContributionGraphCheck`, `BuildEnvReadCheck`, `VerificationMatrixCheck`
- Existing rows retained: `Catalogue`, `CatalogueCount` (catalogue has 48
  addresses), `AssemblyDeclaration`, `AssemblyGraph`, the connective/state/
  contract/codegen round-trip rows, `FactoryLocal`, `CodegenCheck`,
  `MountainSourceGeneratedCheck`, `MountainEffectClaimsCheck`,
  `TrackModelCheck`, `DTOParity`, `TemplateCheck`, `ProfileMatrixCheck`.

Derivation gate rows (`Registry::Derivation_Gates`): `FeatureMatrixCheck`,
`FeatureCoreCheck`, `ConformanceGate`, `FeatureConformanceGate`,
`ReactorDescriptorsCheck`, `TestBuildContractCheck`, `LanguageAssociationsGate`,
`AssetTablesGate`, `CommandWireCheck`, `DecisionPolicyCheck`,
`StateAuthorityCheck`, `BuildIntegralityCheck`, `OwnershipMapCheck`,
`BuildOrderCheck`, `WorkspaceTopologyCheck`, `ValidationHarnessCheck`,
`PerformanceBudgetCheck` (`Performance::Gate::Check`).

`DerivationCatalogCheck`, `DerivationLedgerCheck` and `ServiceGraphGate` were
removed as duplicate gate rows: the `derivations` validator is the one owner of
`Catalog::Validate`, `Catalog::Ledger_Findings`, certificate drift and the
profile/feature matrix, and the `service-graph` validator is the one adapter
over `ServiceGraph::Validate` (the `KnowledgeDCEServicesCheck` gate still
consumes the derived graph for Rest's disable witness).

- `ValidationHarnessCheck` runs the whole `Validate::Registry::All()` through
  `Validate::Run_Gated` with default options and fails only on `Error` rows; it
  does not pass `--Strict`.
- `Gate::Fn` does not aggregate outcomes into one pass/fail; the CLI handler
  does.
- `Gate::Fn` is reached from the normal build graph: non-DryRun `Maintain Build`
  runs the derivation emit pipeline, `StateAuthority::Publish`,
  `Build::Driver::Integrality::Fn` and `Gate::Fn()`, and fails the build on a
  failed outcome.

## Update modes

- Intentional generator/profile change: generated artifacts are checked by their
  owning gate (`Maintain Gate`, `Maintain Codegen --Check`,
  `Maintain Provenance --Check` and the freshness commands); there is no golden
  snapshot update switch. `Validate --Update` and the `golden` validator were
  removed; `provenance` owns output digests/headers and `ownership` owns unowned
  generated artifacts.
- Shared-framework ratchet debt went down:
  `cargo run -q -p Maintain -- Validate --Only shared-framework --UpdateBaseline`,
  then review
  `git diff -- Element/Maintain/Configuration/Validate/Baseline/shared-framework.json`.
  The baseline is removal-only: the update only lowers or preserves existing
  allowances and refuses to raise a count or add an unmeasured allowance; debt
  going **up** is an error until the new occurrence is fixed. A rule missing
  from the baseline is an error in check mode.
- `silent-failure` has its own schema-2 removal-only site allowlist at
  `Element/Maintain/Configuration/Validate/Baseline/silent-failure.json`: each
  site carries `Rule`, `Path`, `Line`, a content `Fingerprint`, an explicit
  `Justification` and an `Expires` date. A new or excess site fails even when
  aggregate counts are equal; `--UpdateBaseline` only shrinks buckets, refreshes
  line locations and preserves existing justifications and expiries; it never
  adds site fingerprints.
- Never update a baseline to silence a real finding without checking the owning
  generator or source first.

## Ownership and reuse (consolidation)

The harness extends the existing Rust owners instead of creating parallel
validation shards:

- `Derive::Define::Extract::Fn` (syn) is reused for `Build::Define::Table` by
  `defines`, `knowledge-dce` and `derivations` - no second Rust define
  extractor.
- `Hosted::Digest::File::Fn`, `Hosted::Digest::Bytes::Fn`, `Runtime::Root`,
  `Syntactic::TypeScript::Parse::File` (the one OXC boundary),
  `Syntactic::TypeScript::Parse::Diagnostics`, `Derive::Define::Project::Row`
  and the `crate::Tools::*::Check` reports are consumed directly.
- The `tools`-owned validators return the same `Validate::Report::Report`; they
  are registered in `Validate::Registry::All()` and are no longer
  standalone-only.
- Existing semantic gates stay the owners where they already are:
  `Template::Profiles::Validate` owns the profile-source and buildability
  invariants shared with `Gate::Check::Surface::Profile_Matrix_Check`;
  `Template::Profiles::Validate::Validate_Source_Tables` owns the 23
  route-preset, stable icon-key and authored icon-art checks folded out of the
  removed `profiles` validator, and
  `Template::Profiles::Validate::Validate_Cargo_Profile` owns the root Cargo
  `[profile.*]` declaration and `NODE_ENV` agreement it checked.
  `Template::Profiles::Validate::Fn` runs both predicates from
  `Template::Profiles::Project::Fn`, so `TemplateCheck`, `Maintain Template` and
  `Maintain Template --Check` enforce them; `ProfileMatrixCheck` shares the pure
  `Profile_Descriptor::Invariants` predicates, and `TemplateCheck` covers
  generated pairings/aliases/descriptor freshness;
  `Gate::Check::State::DTO_Parity` owns DTO field parity and regeneration
  (`dto-contracts` checks typed manifest structure, wire-name/alias uniqueness
  and the DTO certificate contract); `Derive::FactKeys::Check::At::Fn` /
  `Maintain FactKeys --Check` is the one FactKeys derivation machine;
  `fact-keys` calls it (no second protocol/Route derivation) and keeps only
  consumer re-export checks; `Maintain KnowledgeDce --Check` /
  `crate::KnowledgeDce` owns stage-key freshness, canonical PlanDigest and the
  17 invariants (`knowledge-dce` is a thin adapter over
  `KnowledgeDce::Run::Fn`/`Check::Fn`, no independent decision re-derivation);
  Tauri ACL/CSP/MIME/command-registry checks stay with the Tauri surface tooling
  (`tauri-config` deliberately excludes them and now reads the three configs
  through the shared `Tools::TauriConfig::Configs::Read` model); `Gate::Fn`
  remains the build-time gate list and is not duplicated.
- `derivations` consumes the generators' own outputs (`FactTable/Tree.rs`
  tokens, `Plan.json`, `Profile_Descriptors.rs`, `pairings.toml`, Mountain
  `Cargo.toml`) instead of hardcoded fact or feature lists; its certificate ids
  come from `crate::Derivation::Catalog::All`, and the JSON file carries only
  fact-source and profile-matrix metadata (no second certificate registry). It
  is the single owner of `Catalog::Validate`, `Catalog::Ledger_Findings`,
  generic canonical certificate drift and profile/feature matrix parity; the
  duplicate `DerivationCatalogCheck` and `DerivationLedgerCheck` gate rows were
  removed.
- `Template::Profiles::Validate` calls the shared pure invariant module
  `Build::Resolution::Profile_Descriptor::Invariants::Check_All` (the same
  predicates `Gate::Check::Surface::Profile_Matrix_Check` runs) over
  `Profile_Descriptor::All()` and validates the authored preset/icon tables; no
  profile-invariant logic is duplicated in a validator.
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
  prints), so `--JSON` output is clean.
- `service-graph` is registered from `crate::ServiceGraph::Check::Run(Root)`
  (errors → `Error`, warnings → `Warning`, a pass row when there are no errors);
  it is wired without suppression, so the real stale-fact
  `di-unresolved-registration` error fails `Maintain Validate` until the Rest
  facts are regenerated. It is the single adapter over
  `ServiceGraph::Validate::Fn`; the duplicate `ServiceGraphGate` derivation row
  and the unwired `ServiceGraph::Gate` wrapper were removed. `Gate::Fn` no
  longer carries a duplicate `FactKeysCheck` outcome.
- `environment-registry` maps `Build_Env_Read_Check::Raw_Read_Scan` into its
  `Validate::Report` rows (one raw-read scanner, `OWNER_FILES`, the marker-table
  `NON_READ_FILES`, token lists, ignore directories and both the per-area
  `BASELINE` and per-`(Path, Key)` `ALLOW` ratchets live in
  `Gate::Check::Surface::Build_Env_Read_Check`; `ALLOW` is empty because every
  build/profile-key runtime read now goes through `Hosted::Environment::Read`).
  Generated accessor freshness is owned by the
  `Maintain.Codegen.EnvironmentRegistry` generator and `CodegenCheck`; the
  validator no longer repeats it. The generated TypeScript
  `EnvironmentRegistry/Reader.ts` is the only raw `process.env` owner and
  exposes both the read helpers and the
  `WriteEnvironmentText`/`ReplaceEnvironment` write helpers re-exported by the
  main `EnvironmentRegistry.ts` projection.
- Verification is deferred under the current build hold. When the lead
  reauthorizes verification, run
  `Maintain Validate --Only shared-framework --JSON`, the shared-framework
  negative controls
  (`cargo test -q -p Maintain --test Validate shared_framework`), the full
  `Maintain Validate --JSON`, `Maintain Gate` and the shared-framework baseline
  review. No compile, test, validator or gate result is claimed from static
  reading.
