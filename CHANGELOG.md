# Changelog

All notable changes to the Gust project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- **A compatibility corpus and golden output snapshots**
  (`gust-lang/tests/compat/`). Every `.gu` under a release directory must keep
  parsing and validating, and its generated Rust and Go must match a recorded
  golden. Corpus files are frozen after their release ships: rewriting one to
  satisfy a new rule would turn "1.0 source still compiles" into "source we were
  willing to change still compiles". Seeded with the standard library, the
  examples, the project template, and `regressions.gu` — a purpose-built file
  gathering the shapes that have actually broken. Reverting the `goto` fix was
  measured to move one golden before `regressions.gu` existed and two after.

- **A CI gate requiring a CHANGELOG entry** alongside any change to compiler
  sources, with a `no-changelog` label as the escape hatch. #120 and #121
  shipped unannounced despite being authored, reviewed, and merged by people who
  knew about them — intent was not the missing piece.

### Breaking

- **Machines persist as one canonical state envelope, in both backends.**
  `{"state":"Processing","data":{…}}`, with no `data` key at all for a state
  that declares no fields. The two backends previously disagreed and nothing
  said so: Rust emitted serde's externally-tagged default,
  `{"state":{"Processing":{…}}}`, while Go emitted the `iota` ordinal with the
  payload in a sibling field, `{"state":1,"processing_data":{…}}`. `gust schema`
  described the Rust shape, so a Go document failed validation against the
  schema generated from its own source. The ordinal was the sharper edge: it
  made a state's identity its **declaration order**, so swapping two `state`
  lines — an edit that reads as pure formatting, flagged by no diagnostic —
  silently changed the meaning of every stored document. All three of these
  compiled, vetted, and passed clippy; the disagreement lived entirely in
  behaviour, which is why `wire_envelope.rs` builds and *runs* both backends and
  compares what they print rather than asserting on generated text. In-memory
  shapes are unchanged, so host code needs no edits — Rust still matches on
  `OrderState::Processing { .. }`, Go still reads `m.ProcessingData.OrderId`.
  The generated Go machine struct loses its `json` tags because generated
  `MarshalJSON` / `UnmarshalJSON` now define the wire form; `ToJSON` / `FromJSON`
  route through them. **Documents written by 0.4 cannot be read by 1.0**, and
  both backends reject an unknown state name rather than guessing. See
  [Upgrading 0.4 → 1.0](docs/content/appendix/upgrading-0.4-to-1.0.md).

- **Go rejects a document missing a required state field, instead of
  zero-filling it.** `encoding/json` leaves an absent key at its zero value, so
  a Go service decoding a document written before a field was renamed saw `""`,
  `0`, or `false` and carried on — while serde rejected the same document with
  `missing field`. Since names are identity on the wire, that silence landed in
  stored data. Generated `UnmarshalJSON` now checks presence explicitly.
  `Option<T>` fields are exempt in both backends: absent decodes as `None` /
  `nil`, matching serde, so the two agree on malformed input as well as on valid
  input. Costs one additional parse of the `data` payload per decode.

- **`use` is a Gust-level import and emits nothing to any backend.** It had two
  meanings: `use std::Foo` was a Gust-virtual stdlib import that emitted nothing,
  while any other path was passed through as a *host-language* import — a real
  Rust `use`, a real Go import. The second had already stopped working. Handlers
  may only call declared effects as of 1.0, and qualified calls with arguments
  never parsed, so nothing in a `.gu` could reference an imported symbol; on Go
  that produced an import unused by construction, which the compiler rejects
  ("imported and not used"). Only the Gust meaning remains: a `use` names a type
  declared elsewhere, so the validator accepts it and the consuming build
  supplies the declaration. This also reserves the keyword for the module system
  planned for 1.x, so it will not change meaning inside the stability promise.

- **Every type name must be declared or imported.** A name that is not a
  primitive, a declared `type`/`enum`, a machine's own generic parameter, or
  imported with `use` is now a validator error with a did-you-mean. Undeclared
  names used to reach the backends verbatim, resolving only if the generated
  file's module or package happened to define one — so whether a `.gu` worked
  depended on the host's namespace rather than on the `.gu`. This is the last of
  the three surfaces where "the compiler does not recognise this name" carried
  meaning; the other two were the `ctx` parameter and the `use` passthrough.

- **The `ctx` parameter is now spelled `on go(ctx)`, with no type annotation.**
  The from-state accessor used to be identified by its *type being
  unrecognised* — `on go(ctx: GoCtx)`, where `GoCtx` was declared nowhere. That
  made "the compiler does not know this name" load-bearing syntax, with three
  consequences. A typo in a parameter's type silently deleted the parameter from
  the generated signature, and `gust check` could not object, because that is
  indistinguishable from the intended idiom. A machine's own generic parameters
  had to be threaded in specially or `on put(value: T)` on `machine Box<T>` lost
  its argument. And **every type name the compiler might learn later would
  silently change the signature of handlers that already compiled** — making any
  growth of the type system a breaking change against source nobody edited.
  `param` now admits an optional annotation; the validator requires that an
  untyped parameter be named `ctx` and that `ctx` carry no type, and
  `on go(ctx: GoCtx)` is an error naming the fix. `BUILTIN_TYPES`,
  `collect_known_types`, and `machine_known_types` are deleted — nothing reads
  them any more, so the rule cannot be reintroduced by accident.

- **A `Result` error type Go cannot carry now fails the Go build.** An effect
  declared `-> Result<T, E>` lowers to Go's `(T, error)` idiom, so a non-`String`
  `E` is erased and the `Err` binding holds a Go `error` where `E` was expected —
  the generated package does not compile. This was a warning, which was right for
  `gust check` (the same source is valid Rust) and wrong for a Go build already
  in progress. `gust check` still warns and passes; `--target go`, the `go`
  manifest target, `gust-build`'s `Target::Go`, and the MCP `gust_build` tool now
  refuse, and write nothing. Rust builds of the same source are unaffected. New
  `validate_go_target` in the `gust-lang` public API.

- **`gust-build` validates.** The build-script helper parsed and emitted without
  validating, so a `.gu` that `gust check` rejects still produced output from
  `cargo build`, and the diagnostic surfaced as a host-compiler error against
  generated source. It now runs the validator, fails the build on errors, and
  forwards warnings as `cargo:warning=`. A build script is the surface least able
  to afford a silent pass, since it is often the only way a project compiles its
  `.gu` at all.

- **Handlers may only call declared effects.** Gust has no function
  declarations, so a bare `helper(x)` in a handler named nothing the compiler
  knew — and both backends emitted it verbatim into generated code, where it
  resolved against whatever the surrounding module or package happened to have
  in scope. `let x = exit(ctx.n);` reported "Check passed" and emitted
  `let _ = exit(n);`. This is the sandbox boundary, and it was open. Now a
  validator error, with a targeted diagnostic when the name is a declared effect
  called without `perform`. The security guide already claimed "there is no
  hidden call"; it is now enforced rather than asserted. Forward-compatible with
  top-level `fn` declarations (ROADMAP phase 6), which will add a second allowed
  set rather than removing this check.

- **Unknown generic type constructors are rejected.** `Vec`, `Option`, and
  `Result` are the only ones any backend lowers. An unrecognised head used to
  pass straight through, and the three backends disagreed three different ways:
  Go emitted `HashMap[K, V]`, which does not exist and does not compile; Rust
  emitted a bare `HashMap<K, V>` with no `use std::collections::HashMap`, so it
  resolved only if the including module happened to import one; JSON Schema
  emitted `{"description": "Unresolved generic type: HashMap"}`. Map- and
  set-shaped names get a diagnostic saying what to do instead rather than a
  generic rejection. Closes #133.

- **Go: `goto` now ends the handler.** The Go backend lowered `goto` to a bare
  state assignment and kept going, so an early `goto` inside a bare `if` fell
  through into every later branch. The Rust backend has returned here since
  #121; Go was missed, and the asymmetry survived because nothing tested for it
  — `gust check` passed, the generated Go compiled, and `go vet` was quiet. The
  defect was purely behavioural. Two failure modes: a multi-target transition
  silently collapsed to its **last** declared target regardless of the
  condition, and a fall-through `goto` reading a source-state field
  dereferenced the pointer `clearStateData()` had already nulled. **This changes
  the runtime behaviour of Go machines that already compiled** — by the
  [stability policy](docs/content/appendix/stability.md)'s own table, major.
  Reported in #136.

- **The `wasm` and `nostd` backends are removed.** Both emitted output that
  compiled without implementing the source machine, which is not something a
  stability promise can be extended over. `wasm` dropped state payload fields
  (`state New(id: String)` became the bare discriminant `New = 0`), dropped
  every handler body, never invoked a single effect — the
  `GustWasmEffectAdapter` trait it declared was referenced by nothing it emitted
  — and collapsed multi-target transitions to their first target. `nostd` kept
  state fields but emitted no handler bodies and no effects trait. Neither was
  caught by CI: `codegen_backends.rs` compiles each fixture's output with its
  real toolchain, which proves the output is well-formed, not that it does what
  the source says. To target WebAssembly, compile the **Rust** backend's output
  to `wasm32` and implement the generated effects trait in the host — a strictly
  more capable path, and one that supports generic machines, which
  `#[wasm_bindgen]` never could. `WasmCodegen`, `NoStdCodegen`, `Target::Wasm`,
  and `Target::NoStd` are gone from the library surface. See
  [Upgrading 0.4 → 1.0](docs/content/appendix/upgrading-0.4-to-1.0.md).

- **`--target ffi` now requires `--unstable-ffi`.** The generated `.g.h` header
  is not compiled by any CI job — verifying it would need a C toolchain in the
  pipeline — so rather than freeze an unverified artefact into the 1.0 promise,
  this backend is explicitly excluded from it and its shape may change within
  1.x. Generated output is unchanged; only the opt-in is new.

### Changed

- **`gust watch` recompiles everything when the system drops file events.** With
  notify 9 the watcher is told when that happens; before, those changes were
  missed until the file was saved again.
- **`gust-cli` needs Rust 1.91 to build**, up from 1.85, because of notify 9. The
  other crates still need 1.85. All of them move to walkdir 3.

- **`gust-build` regenerates on content, not mtime.** Output was gated on the
  source being *newer* than its `.g.rs`. After a fresh clone every file carries
  the checkout timestamp, so a stale committed output was never rewritten — the
  drift only surfaced when someone happened to touch the `.gu`. It now compares
  the generated bytes and writes only on a difference, which needs no clock.
  Identical output is still left untouched, since rewriting it would bump the
  mtime and make Cargo rebuild every dependent crate on every build.

- `gust doctor` no longer lists `.g.wasm.rs` / `.g.nostd.rs` as generated-file
  freshness candidates. A leftover cannot be regenerated, and reporting one as
  "stale, regenerate" would send the reader after a flag that no longer exists.

- A removed `--target` fails with a message naming the replacement path rather
  than a bare "unsupported target". Anyone hitting it has a build script that
  just stopped working, and the rejection is the least useful part of what they
  need to know.

## [0.4.1] - 2026-08-03

### Fixed

- **`spawn` argument count is checked against the child's constructor.** A
  machine is constructed from the fields of its *first* state, so that is the
  arity a `spawn` argument list has to match. Nothing checked it: `spawn
  Worker(job)` against a `Worker` whose first state is fieldless generated
  `Worker::new(job)` against `fn new() -> Self`, which `rustc` rejects with
  `E0061` — while `gust check` reported "Check passed". Now a validator error,
  mirroring the existing `goto` arity check against target-state fields.

  This shipped in 0.4.0 because the supervision fixture used a child whose
  first state had exactly one field, matched by a one-argument `spawn`, so the
  arity agreed by coincidence and the gap stayed invisible. A
  `supervision-no-args` fixture now covers the fieldless case.

  Not a regression from 0.3.0: `spawn` previously discarded its arguments and
  constructed nothing, so there was no arity to get wrong.


## [0.4.0] - 2026-08-03

### Breaking

- **`goto` now ends the handler** (#121) — it emitted a bare state assignment
  and execution continued, so an early `goto` inside an `if` fell through: the
  machine ended in whichever state the *last* assignment named, and any value
  moved into the abandoned state left the rest of the handler using a moved
  value (`E0382`). `goto` now emits `return Ok(())` (a bare `Ok(())` in tail
  position, to avoid `clippy::needless_return`).

  This changes the runtime behaviour of machines that already compiled. A
  handler that gotos `Early` when `n > 0` and otherwise falls to `Late`
  previously reached `Late` for *every* input; it now reaches `Early`. If a
  handler was written knowing statements after a `goto` still ran, that code no
  longer runs. `gust-stdlib/saga.gu` is written on the early-`goto` idiom, and
  this is why it did not compile as Rust.

- **`supervises` and `spawn` now generate a real contract** (#120) — previously
  `supervises` emitted nothing at all on the Rust backend and `spawn` emitted a
  future that discarded its arguments and returned `Ok(())` on both backends.
  No child machine was ever constructed: the feature compiled, ran, and did
  nothing, on every target.

  Each machine with a `supervises` clause now emits a runner trait
  (`{Machine}Supervision` in Rust, `{Machine}Children` in Go) with one method
  per child, plus a strategy table naming each child and its restart policy so
  a host can drive `SupervisorRuntime::restart_scope` without re-parsing the
  `.gu`. `spawn Worker(cfg)` builds a real `Worker::new(cfg)` and hands it to
  that method.

  Breaking because a host that compiled against a `supervises` machine now has
  a trait to implement that did not exist before. Gust constructs children
  because that is contract; it does not drive them, because a machine is
  passive — its transitions are called from outside, so there is no generated
  loop to hand the supervisor.

- **`gust build`, `gust watch`, and `gust generate` now run the validator** — a
  source the validator rejects no longer produces output, and the command exits
  non-zero. Previously only `gust check`, `gust schema`, and `gust generate`'s
  `schema` target validated anything, so `gust build` on a program with a
  `goto` to a nonexistent state, or a `perform` of an undeclared effect, exited
  0 and wrote a `.g.rs` calling a state or trait method that does not exist.
  The author found out only when the host language's compiler rejected
  generated source they are told never to edit — with the diagnostic pointing
  at the generated file rather than at the `.gu` line that caused it.

  This is a behaviour change: a `.gu` that "built" before may now fail, and an
  invalid source sitting in CI will surface as a new failure. That is the
  intent — the build was reporting success for a program known to be wrong —
  but it is a failure that appears without any `.gu` having changed. Run
  `gust check` on the file to see the same diagnostics.

  Warnings print but do not block, matching `gust check`. Nothing in this
  repository — no example, no `gust-stdlib` machine, no manifest source — emits
  a validator error, so nothing here changed behaviour; several do emit
  warnings, which are now visible at build time.

  `gust generate` validates every discovered source up front, before any target
  runs, so a manifest holding one invalid contract writes nothing at all rather
  than emitting for whichever targets happened to run before the failure. There
  is deliberately no `--no-validate` escape hatch: generating code from a
  program known to be invalid has no use that `gust build` should serve.

  `gust watch`'s opening sweep now reports a file it cannot compile and moves
  on, instead of aborting before the watcher starts. The watcher exists to be
  running while you fix things, so refusing to start over a bad `goto` would be
  backwards — and it already handled a failure this way once watching. Failures
  after a change were, and remain, non-fatal.

### Fixed

- **Rust: a machine declaring `sends` produces code that compiles** — the
  channel send helper was emitted at module scope with a `&self` receiver, so
  the generated file failed with ``error: `self` parameter is only allowed in
  associated functions`` and channels were unusable on the Rust backend for any
  machine carrying the annotation. The helper is now an inherent method on the
  machine, matching what the Go backend already emitted (`func (m *Producer)
  SendJobs(...)`); a free function would also collide if two machines declared
  `sends` on the same channel, since `send_{channel}` is not machine-qualified.
  No `codegen_backends.rs` fixture had a `sends`, `receives`, or `supervises`
  annotation, so the only code path that reads `machine.sends` had never been
  compiled — the new `channel-annotations` fixture covers all three against both
  channel modes.
- **Rust: generated channel structs get an `impl Default`** (#110) — their
  nullary `new()` tripped `clippy::new_without_default`, failing any consumer
  building with `-D warnings`. A channel's capacity and mode come from its
  declaration, so the default is exactly what `new()` builds. This is the same
  treatment machines already receive, and it lets the `rust`/`channel` cell come
  out of the backend matrix's `unsupported` list.
- **Generated Rust no longer emits a redundant `use tokio;`** — any machine
  with a `channel` or a `timeout` transition put `use tokio;` in the prelude,
  which trips `clippy::single_component_path_imports` and so is a hard error
  for any consumer building with `-D warnings` — in a file they are told never
  to edit. Every emitted `tokio` reference was already fully qualified, so the
  import was pure redundancy. `codegen_backends.rs` gained `timeout` and
  `channel` fixtures; the absence of either was why the defect survived, since
  no fixture's output had ever been run through clippy with those forms
  present.
- **Go: source-state fields can be read by bare name** — the Rust backend gets
  these from destructuring the from-state in its match arm; the Go backend has
  no such arm and emitted `undefined: tokens` for a handler reading `tokens`
  rather than `ctx.tokens`. Fields the handler actually reads are now lifted
  into locals at the top of the transition method. Only read fields are lifted,
  because Go rejects an unused local.
- **Go: `Result`-returning effects can be matched with `Ok`/`Err`** — Go has no
  `Result`, so a `match` on the binding emitted `switch` over `undefined: Ok`.
  An effect declared `-> Result<T, E>` now lowers to Go's `(T, error)` idiom
  whether or not it is `async` (previously a synchronous one erased the error
  entirely), and an `Ok`/`Err` match lowers to a nil check on the error. `E` is
  erased to Go's `error`; when `E` is `String` the `Err` binding receives
  `err.Error()`. A `Result` binding with no matching `match` keeps its previous
  early-return lowering.
- **Go: generic machines compile** — the generated state-data struct was
  referenced without type arguments (`cannot use generic type BoxFullData[T any]
  without instantiation`).
- **Both backends: a machine's generic parameters are no longer mistaken for a
  ctx accessor** — ctx detection treats an unrecognised type name as the marker
  for the from-state accessor, so `on put(value: T)` on a `machine Box<T>` had
  its parameter dropped from the generated signature, leaving every reference to
  it undefined in Rust as well as Go.
- **Rust: generic machines compile** — the invalid-transition arm formats the
  state with `{:?}`, and a generic state enum's derived `Debug` only applies when
  its type parameters are `Debug`. The transition impl now carries that bound.
  Non-generic output is unchanged.
- **Go: `perform` of an `async` effect returning `()` binds one value** — it
  emitted `if _, err := effects.Notify(ctx)` against an interface method
  returning only `error`, an assignment-count mismatch.
- Together these make `gust-stdlib` usable from Go: all seven machines now
  generate Go that `go build` accepts, where previously every one of them failed.
- **Committed generated output was stale, and now cannot drift** — seven of the
  eleven committed `.g.rs` / `.g.go` files predated the borrow-strategy,
  redundant-field-name, `impl Default`, and trailing-newline codegen changes.
  Nothing caught it: `gust-build` is mtime-gated, so after a fresh clone — where
  every file shares one checkout timestamp — it never rewrites a stale output,
  and the drift only surfaced as a surprise diff when someone happened to touch
  a `.gu`. All eleven files are regenerated, and `scripts/regen-generated.sh`
  now defines how each one is produced; CI runs it and fails on any diff.
- **Unused bindings no longer produce uncompilable output** (#100) — a `let`
  the handler never reads was emitted as a real binding. Go rejects an unused
  local outright (`declared and not used`), and Rust's `unused_variables` fails
  any consumer building with `-D warnings`. Both backends now lower an unread
  binding to a discard — `_ = expr` in Go, `let _ = …` in Rust — while an async
  Go perform keeps its `_, err :=` error propagation. The validator still warns
  the author; codegen's job is to emit code that compiles regardless.
- **`no_std` can construct states that carry fields** (#103) — the transition
  emitter wrote `self.state = State::Variant;` with no field construction, so
  any state with fields produced `E0533`. Transition methods now take the
  target state's fields as parameters and build the struct variant, matching
  the shape the constructor already used for the initial state.

### Added

- **Validator warns when `Result`'s error type cannot survive Go codegen** — Go
  signals failure with a single `error`, so `Result<T, E>` lowers to `(T, error)`
  and `E` is lost. `String` round-trips through `error.Error()`; any other `E`
  leaves the `Err` binding holding a Go `error`, which will not typecheck where
  `E` is expected. A warning rather than an error, following the unused-`let`
  precedent — the same source is valid Rust — and it only fires when an `Err`
  arm actually binds a name the handler reads.
- **`codegen_backends` fixtures for bare source-state field reads, an `Ok`/`Err`
  match, a generic machine, and `gust-stdlib/retry.gu`** — the retry fixture
  exercises all three at once, which is what made the standard library
  Rust-only. `wasm` is listed as unsupported for the two generic fixtures:
  `#[wasm_bindgen]` rejects type parameters outright, so this is a backend limit
  rather than an emitter bug.

### Changed

- **Go: a synchronous effect returning `Result<T, E>` now returns `(T, error)`**
  — previously the interface method returned bare `T` and the failure was
  discarded, leaving nothing for an `Err` arm to test. This changes the
  generated interface for such effects; no `.gu` in the repository declared one.
- **No underscore-prefix exemption for the unused-binding warning** — `_name`
  now warns like any other unread binding. Gust never documented such a
  convention, bare `perform f();` has been valid since the first commit, and
  Go accepts only a bare `_` — never `_name` — so exempting it would have let
  bindings slip past the diagnostic that exists to protect that backend. The
  two `_`-prefixed bindings in the tree are now bare `perform` calls.
- **Validator traversal into nested blocks is tested** — `cargo-mutants` showed
  that deleting the `if` / `match` recursion arms from six validators failed no
  test. Behaviour was already correct; nothing asserted it. Mutation score on
  `validator.rs` went from 28/43 caught to 41/45.

### Security

- **`gust generate` output paths are confined** — a manifest's `[targets.*]`
  `output` could resolve anywhere the invoking user could write, via `..`
  segments or an absolute path. Since cloning a repository and running
  `gust generate` inside it is ordinary, and the `gust.toml` arrives with the
  repository, outputs must now resolve beneath either the manifest directory
  or the current directory. Checked after normalizing `.` and `..`, so an
  escape buried mid-path is refused too. `--allow-outside` lifts the
  restriction. Affects 0.3.0.

### Added

- **`sends` / `receives` annotations are checked against declared channels** — a
  machine header naming a channel that does not exist was silently accepted,
  even though `send` to the same undeclared channel has always been a hard
  error. The annotation is not decoration: `machine.sends` is what the Rust and
  Go backends iterate to emit the `send_*` / `Send*` helpers, and each resolves
  the name with `channels.iter().find(...)`. A miss yields `None`, so a typo
  made the helper vanish from the generated API with no diagnostic anywhere.
  Now an error, with a `strsim` did-you-mean suggestion against the declared
  channel names, consistent with every other name-resolution check.
- **Unused-binding diagnostic** — a `let` the handler never reads now warns.
  This is not merely untidy: Rust warns, but Go rejects an unused local
  outright (`declared and not used`), so the same `.gu` produced a Go package
  that would not build. Reporting it at the source means the author hears it
  once rather than as a backend-specific surprise in generated output. Root
  cause of #100. Bindings prefixed with `_` are treated as deliberate and do
  not warn, matching the convention `gust-stdlib` already uses.
- **Shadowed-handler-parameter diagnostic** — a handler parameter sharing a
  name with a field of the transition's from-state now warns. Codegen
  destructures the from-state inside the transition method, so the parameter is
  shadowed and unreachable, leaving a dead argument on the generated method.

### Fixed

- **`wasm` codegen output now compiles** — structs were emitted with plain
  `#[wasm_bindgen]`, whose generated getters return `pub` fields by value and
  therefore require `Copy`, so any struct with a `String`, `Vec`, or nested
  type field failed. Structs now use `#[wasm_bindgen(getter_with_clone)]`, and
  the C-like state enums derive `Clone, Copy` so transitions can read
  `self.state` without moving out of a reference.
- **`no_std` codegen emits user type declarations** — state enums referenced
  `type`-declared structs and enums that were never emitted, so output failed
  with `cannot find type`. Constructing states that carry fields is still
  unsupported on this backend (#103).

- **Generated Rust now passes `clippy -D warnings`** — output compiled but
  tripped `redundant_field_names` (`Foo { bar: bar }`), `cmp_owned` (string
  literals allocated in comparison position), and `new_without_default`
  (nullary `new()` with no `Default`). Consumers building with `-D warnings` —
  gust's own CI among them — could not use the generated code. The codegen
  compilation test now runs `clippy -D warnings` rather than `cargo check`.

### Changed

- **Transitions no longer deep-copy the whole state** — every transition method
  opened with `match self.state.clone()`, copying all fields of the current
  state, including `Vec` and `String` payloads, and doing so before the
  from-state check, so a rejected transition paid the cost too. Transitions now
  match on `&self.state` and clone only the fields the handler references.
  `Copy` fields are dereferenced rather than cloned.
- **`Statement::Let` carries a source span** — unused-binding diagnostics point
  at the `let` itself rather than at the enclosing handler. Continues the span
  coverage tracked in #46.
- **Two examples dropped dead bindings** — `event_processor` and
  `workflow_engine` each bound an effect result they never read. Now bare
  `perform` calls; the effect still runs.
- **Every backend's output is now compiled by its real toolchain** — a
  table-driven harness over (fixture × backend) replaces per-backend string
  assertions. `wasm`, `no_std`, and `ffi` had never had output fed to a
  compiler; two of the three did not compile. Adding a fixture now exercises
  every backend, so coverage cannot drift backend-by-backend. Combinations a
  backend cannot handle are listed explicitly with their tracking issue and
  reported at run time rather than silently skipped.

## [0.3.0] - 2026-07-27

### Breaking

- **Async effect implementations must now be `Send`** (#99) — generated effect
  traits previously declared `async fn`, which places no auto-trait bound on
  the returned future. They now declare
  `-> impl Future<Output = T> + Send`. Implementations whose future is not
  `Send` — one holding an `Rc`, a `RefCell` borrow, or a non-`Send` client
  across an `.await` — compiled against 0.2.x and will fail to compile after
  regenerating.

  The bound is what makes a machine usable from a spawned task, which is the
  ordinary case; most implementations already satisfy it and need no change.
  If you genuinely need a non-`Send` effect implementation, keep it off the
  await path or move the non-`Send` value into a scope that ends before the
  first `.await`.

### Added

- **Contract packages and `gust generate`** — a directory of shared `.gu`
  sources plus a `gust.toml` manifest can now emit several targets in one run,
  which is the intended shape when Rust and Go projects consume the same
  contracts. The manifest declares a `[source]` root with include/exclude
  globs and any of `[targets.rust]`, `[targets.go]`, and `[targets.schema]`.
  Manifest paths resolve relative to the manifest file, not the shell's
  working directory. See `docs/src/advanced/contract_packages.md` and the
  `examples/shared_contracts` project.

### Fixed

- **Fieldless enums now derive `Copy`** (#99) — reading a fieldless enum out of
  a struct field (`let tier = config.tier;`) partially moved the struct, so any
  later use of it failed to compile with `E0382`. Enums whose variants all lack
  payloads now derive `Copy`; enums carrying payloads are unchanged.
- **Async effects no longer trip `async_fn_in_trait`** (#99) — generated effect
  traits declared `async fn`, which warns in the consumer's crate because the
  trait does not promise the returned future is `Send`. Async effects are now
  emitted as `-> impl Future<Output = T> + Send`. Implementors can still write a
  plain `async fn`; no signature change is needed on upgrade.

### Changed

- **Generated Rust is now compile-tested against a trait implementor** — the
  codegen compilation test was `#[ignore]`d and so had never run in CI, and it
  only ever compiled emitted code, never code implementing a generated effect
  trait. Both bugs above were invisible as a result. The test now runs by
  default, builds on edition 2021, implements the effect trait with `async fn`,
  and denies `async_fn_in_trait`.

## [0.2.1] - 2026-05-12

### Added

- **Generated effect/action annotations** (#75) — Rust and Go generated
  effect interfaces now mark every declared operation with stable comments:
  `gust:effect -- replay-safe / idempotent` or
  `gust:action -- not replay-safe / externally visible`. Replay-aware
  runtimes can consume generated code without re-parsing `.gu` sources.

### Changed

- **Crates.io release metadata** — workspace package metadata now carries
  publish-ready descriptions, authorship, license, repository, homepage,
  keywords, categories, Rust 2024 edition, and Rust 1.85 minimum version.
- **Dependency maintenance** — updated `clap`, `assert_cmd`, and `tokio`
  patch/minor versions.
- **CI maintenance** (#70) — upgraded the coverage artifact upload action to
  `actions/upload-artifact@v7`.

## [0.2.0] - 2026-04-21

### Added

- **Expression-level source spans** (#55, closes #46) — `Statement::If` and
  `Expr::BinOp` now carry `Span` values; if/else branch-termination and
  binary-operand diagnostics now point at the exact source location instead
  of falling back to `line: 0, col: 0`. `Expr::Perform` also gained a span
  in the follow-up tightening pass (#63), so inline `perform` arity errors
  report real line/col too.
- **`action` keyword** (#40) — non-idempotent / externally visible counterpart
  to `effect`. Grammar, AST (`EffectKind::{Effect, Action}`), parser,
  formatter, codegen (rustdoc + Go `//` markers), and MCP (`kind` field on
  effects) all preserve the distinction. Replay-aware workflow runtimes
  (Corsac) consume `kind` to drive retry and checkpoint semantics.
- **Handler-safety diagnostics for actions** (#40) — two new warnings:
  (1) at most one `action` per code path; (2) an `action` must be the last
  side-effectful step before a transition.
- **`EngineFailure` in `gust-stdlib`** (#40) — typed runtime failure enum
  (`UserError`, `SystemError`, `IntegrationError`, `Timeout`, `Cancelled`)
  for workflow contracts. Importable via `use std::EngineFailure;`.
- **Goto field type validation** (#30) — `goto` argument types are checked
  against target state field types with conservative inference (unknown
  types skip the check rather than emitting a false positive).
- **Effect return type checking** (#30) — `let x: T = perform e(...)` is
  rejected when `T` doesn't match `e`'s declared return type.
- **If/else branch termination consistency** (#30) — warns when one branch
  of an `if/else` terminates and the other falls through.
- **Binary operator operand compatibility** (#30) — warns when a `BinOp`'s
  two operands resolve to incompatible concrete types.
- **Match exhaustiveness diagnostics** (#43) — warns on non-exhaustive
  `match` over known enums; exhaustive matches count as termination for
  handler fall-through analysis.
- **Effect argument arity validation** (#42) — `perform` invocations are
  checked against the effect's declared parameter count.
- **JSON Schema codegen** (#35) — `--target schema` / `gust schema` emits
  JSON Schema from types and machine states.
- **Optional tracing instrumentation** (#32) — `RustCodegen::with_tracing(true)`
  emits `tracing::info!` events guarded by a `tracing` feature flag.
- **`gust doctor`** (#27) — environment diagnostics for rustc, cargo, Go
  toolchains, project layout, and `.gu` file freshness.
- **Test coverage expansion** — unit tests for `gust-runtime` (45 tests),
  stdlib machines (121 tests), MCP integration (51 tests), LSP integration
  (85 tests), CLI integration (29 tests), build-script helper (31 tests),
  formatter roundtrip (12 tests), codegen edge cases (14 tests), and
  comprehensive diagnostics coverage (56 validator tests).
- **CLI integration coverage expanded** (#56) — CLI integration tests raised
  from 43% to 63% line coverage, covering edge cases in `build`, `check`,
  `fmt`, `diagram`, `parse`, and `doctor` subcommands.

### Changed

- **CI: coverage + audit jobs** (#52) — `cargo-llvm-cov` uploads to Codecov
  on every push; `cargo-audit` runs on every PR to catch known-vulnerable
  dependencies before merge.
- **Public API documented** (#57) — all public items in every crate carry
  rustdoc comments; `#![warn(missing_docs)]` is now enabled crate-wide so
  undocumented public items fail CI.
- **`.unwrap()` replaced with `.expect(GRAMMAR_INVARIANT)`** (#53) — parser
  infallible-path unwraps are replaced with structured `expect` messages;
  error render branches added to test coverage.
- **Source span tracking** (#13) — the validator now uses AST-carried
  `Span` values directly instead of the fragile `SourceLocator` string
  search. Replaces a known limitation called out in CLAUDE.md.
- **MCP `gust_parse` output** — effect entries now include a `kind` field
  (`"effect"` or `"action"`) alongside `name`, `params`, `return_type`,
  and `is_async`.
- **Stdlib `all_sources()`** now returns 7 entries (adds `engine_failure.gu`).
- **Clippy 1.95 compatibility** (#41) — collapsed nested match-arm guards
  to satisfy the stricter `collapsible_match` lint.

### Fixed

- **Broken intra-doc link** (#58) — resolved a broken `[foo]` rustdoc link
  and added `RUSTDOCFLAGS="-D rustdoc::broken_intra_doc_links"` to CI so
  future breakage fails the build.
- **WASM and no_std codegen coverage** (#54) — raised to ~97% line coverage,
  catching several untested edge cases in target-specific codegen paths.
- **Build-script error handling** (#21) — replaced `unwrap()` with descriptive
  `expect()` messages throughout the test suite and expanded coverage to
  all five codegen targets.

### Known limitations (tracked as follow-ups)

- Gust enum variants support positional payloads only (e.g.
  `Variant(String, i64)`), not named fields. The `EngineFailure` type in
  the stdlib is documented with position meanings in its `.gu` source.

## [0.1.0] - 2025-06-15

Initial public release of Gust, a type-safe state machine language that compiles
`.gu` source files to idiomatic Rust and Go.

### Added

- **Core language**: PEG grammar (`grammar.pest`), parser, and strongly-typed AST
  supporting machines, states, transitions, handlers, effects, enums, guards, and
  `perform` expressions.
- **Rust codegen** (`--target rust`): generates idiomatic `.g.rs` files with
  `serde` serialization, effect traits, and `gust-runtime` integration.
- **Go codegen** (`--target go`): generates `.g.go` files with struct-based
  state machines and interface-based effects.
- **WASM codegen** (`--target wasm`): generates `wasm-bindgen`-annotated Rust
  for browser and edge deployments.
- **`no_std` codegen** (`--target nostd`): generates `no_std`-compatible Rust
  for embedded and resource-constrained targets.
- **C FFI codegen** (`--target ffi`): generates Rust code with `#[no_mangle]`
  C-ABI exports and a companion `.g.h` C header.
- **Validator** with rich diagnostics: undefined state/transition/effect errors
  with did-you-mean suggestions (powered by `strsim`), unreachable state
  detection, and match exhaustiveness checking for enums.
- **Source span tracking** on AST nodes for precise error locations.
- **Formatter** (`gust fmt`): comment-preserving, opinionated source formatter
  for `.gu` files.
- **CLI** (`gust-cli` crate) with subcommands:
  - `build` -- compile `.gu` files to the selected target.
  - `watch` -- file-watching mode with automatic recompilation.
  - `parse` -- dump the parsed AST for debugging.
  - `init` -- scaffold a new Gust project.
  - `fmt` -- format `.gu` source files.
  - `check` -- validate without generating code.
  - `diagram` -- generate Mermaid state diagrams from `.gu` files.
  - `doctor` -- environment diagnostics for toolchain verification.
- **Language Server** (`gust-lsp` crate) implementing LSP features:
  - Real-time diagnostics (parse errors and validation warnings).
  - Hover information with markdown-formatted type details.
  - Go-to-definition for states, transitions, and effects.
  - Document formatting via the built-in formatter.
  - Document symbols and workspace symbol search.
  - Signature help for transitions and effects.
  - Code actions (quick fixes from validator suggestions).
  - Inlay hints for state field types.
- **VS Code extension** (`gust-vscode`) with syntax highlighting, language
  server integration, and a custom `.gu` file icon.
- **MCP server** (`gust-mcp` crate) exposing five tools over JSON-RPC
  (stdin/stdout) for AI-assisted development: parse, validate, compile,
  format, and diagram generation.
- **Build-script helper** (`gust-build` crate) for compiling `.gu` files
  during `cargo build` with incremental compilation and `rerun-if-changed`
  tracking.
- **Runtime library** (`gust-runtime` crate) providing the `Machine` trait,
  `Supervisor`/`SupervisorRuntime` structured concurrency primitives,
  `Envelope` message type, and `RestartStrategy` (OneForOne, OneForAll,
  RestForOne).
- **Standard library** (`gust-stdlib` crate) with six reusable machines:
  CircuitBreaker, Retry, Saga, RateLimiter, HealthCheck, and
  RequestResponse.
- **Example projects**: `event_processor`, `microservice`, and
  `workflow_engine` demonstrating real-world usage.
- **Documentation book** (mdBook) with language reference and getting-started
  guides.
- **CI pipeline** (`ci.yml`): format check, clippy with `-D warnings`,
  workspace tests, example tests, Go codegen smoke test, PR auto-labeling,
  and size labels.
- **Security policy** (`SECURITY.md`) for vulnerability reporting.

### Changed

- Upgraded `thiserror` from 1.0 to 2.0.
- Upgraded `notify` to 8 and `notify-debouncer-mini` to 0.7.
- Upgraded `colored` from 2 to 3.
- Extracted shared AST helpers into `codegen_common` module.
- Redesigned `.gu` file icon as pixelated wind dots.

### Fixed

- Formatter now preserves handler bodies and uses composite keys so handler
  and transition comments do not collide.
- Codegen rewrites `ctx.field` to direct field access in both Rust and Go
  backends.
- Go async effect errors are now surfaced instead of being silently discarded.
- Unused state field bindings are prefixed with `_` to suppress warnings.
- Effect trait parameters use `&str` instead of `&String` for String types
  and idiomatic Rust types throughout.
- LSP rename and find-references disabled until symbol resolution is
  scope-aware (avoids incorrect results).
- CLI `init` hardened for use inside Cargo workspaces.
- Parser hardened with property tests and failure regression coverage.
- Build-script helper improved error handling and incremental rebuild logic.
- Security review findings addressed (two passes).

[0.2.1]: https://github.com/Dieshen/gust/releases/tag/v0.2.1
[0.2.0]: https://github.com/Dieshen/gust/releases/tag/v0.2.0
[0.1.0]: https://github.com/Dieshen/gust/releases/tag/v0.1.0
