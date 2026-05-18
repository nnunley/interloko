# Plans

## Source-First Language Environments

### Status

The grammar MOP has overrun the previous plan. Already shipped:

- `BaseLokoEnvironment` and `BaseLokoGrammar` projected as read-only
  metaobjects through `interloko_compiler::grammar_frontend`.
- `DerivedHostGrammar` extends `BaseLokoGrammar` with one direct rule
  override; effective rules and per-grammar provenance are inspectable.
- `StagedLokoEnvironment` with `CalculatorStagedGrammar` and
  `RecordsStagedGrammar` adapters (projecting grammar values named
  `CalculatorRegionGrammar` and `RecordsRegionGrammar`), directive-
  driven activation, and a frontend-form pipeline that materializes
  back to Loko source before AST lowering.
- `GrammarFrontendRegistry` and EOP projection for registered environments
  and staged adapters (`grammar-registry:session`,
  `registered-grammar-environment:*`, `staged-grammar-adapter:*`).
- Artifact timing metrics and execution-tape traces; HTML workbench reports.
- Direct AST lowering of staged frontend forms (`dafe033`). Materialized
  Loko is now a debug projection in reports; `FrontendExpression::LokoText`
  remains only inside function bodies.
- The grammar frontend slice was formally closed by upstream in commit
  `b4f5133` (2026-05-16). Further work is gated on design notes via
  five tickets in `.tickets/`.

### Upstream Gate

Bruce opened five tickets when closing the slice. Every slice in this plan
must reference the matching ticket and produce or wait on its design note
before implementation:

- `cai-7uy0` — Design source-authored grammar declarations. **Gates Slice B.**
- `cai-rh0v` — Design structural semantic actions. **Gates Slice C.**
- `cai-k6p7` — Define public grammar registry capability policy.
  **Gates Slice A's session-binding authority and all of Slice C.**
- `cai-bq64` — Improve original-source span remapping for staged forms.
  Adjacent; would benefit Slice B diagnostics.
- `cai-4xsj` — Plan live grammar report workbench. Tangential; tooling.

The remaining gap is the one the plan was originally pointing at:
environments are still **host-registered records that source can only
*select* through workbench metadata** (`// grammar:`, `// grammar-activate:`).
Source cannot construct an environment, cannot name a grammar value, cannot
bind a parser. The frontend registry is a switchboard, not a phase boundary
and not a first-class value.

### Goal

Move toward the open object model: an environment is an ordinary object
the program constructs and binds. A grammar is an ordinary object the
program can build. The reader/evaluator consults *current bindings* —
`parser`, `expander`, `evaluator` — to find the language in force. The
session image is the same image the program runs in.

Stay inside Interloko's discipline: data first, no host evaluation from
grammar actions, capability story deferred. The mechanics carry over;
the ambient host authority does not.

### Fence

`grammar_frontend` continues to own grammar metaobjects and projection.
This plan adds:

- A `<language-environment>` value in `source_data` and the public Loko
  value space.
- A `<grammar>` value, constructible from source data describing direct
  rules.
- A session binding surface (`parser`, `expander`, `evaluator`) that the
  frontend consults during compilation.
- A source-level construction and binding path that exercises both.

It does not own a public action capability policy, source-authored grammar
syntax with embedded host expressions, runtime grammar mutation outside the
session boundary, macro hygiene, or AST-level direct emission. Frontend
forms still materialize to Loko source on the way to AST.

### Invariants

- Existing Loko programs keep compiling unchanged. The default session
  bindings reproduce today's behavior bit-for-bit.
- `<language-environment>` and `<grammar>` are ordinary Loko values: they
  have stable identity, an EOP projection, and source data
  representation.
- Grammars constructed from source data produce the *same* `Grammar`
  records the host registry produces. There is one grammar object model,
  not two.
- Source-constructed environments and grammars are read-only after
  construction in this slice. The mutation story (rebinding `parser` for
  a region, extending a grammar in place) is a later slice.
- Grammar actions remain structural: they emit frontend forms, not host
  effects. Ambient `eval`-in-actions is explicitly out of scope.
- The session binding surface is part of the artifact graph:
  `source -> session-bindings -> environment-resolution -> grammar-stack ->
  grammar-parse`. Rebinding `parser` invalidates downstream artifacts the
  same way a registry swap does today.
- Capability fields are *present and inspectable* on environments and
  grammars but inert in this slice. Enforcement lands later.
- Workbench directives (`// grammar:`, `// grammar-activate:`) continue to
  work and resolve to the same source-level construction path; they become
  sugar for explicit bindings, not a parallel surface.

### Slice A — Environments And Grammars As Values

> Depends on `cai-k6p7` (registry capability policy) before the session
> binding surface can ship. The value-level work (steps 1–2, 5) can
> proceed alongside the design note; the binding surface (steps 3–4) waits
> for it.

1. Extend `source_data` with two new tagged-record kinds.
   - `<language-environment>(name, parser, expander, evaluator,
     renderer, stream-type, capabilities, parent?)` where `parser`
     is a grammar-value reference; `expander`, `evaluator`, and
     `renderer` are reserved slots (set to host defaults for now —
     what the host defaults *do* is detailed by their respective
     tickets: `cai-gnox` for expander/evaluator binding, `cai-7h1n`
     for renderer semantics); `stream-type` defaults to `text` and
     reserves the slot for future non-text streams; `capabilities`
     is an inspectable but inert list; `parent` is an optional
     inherited environment.
   - `<grammar>(name, extends, direct_rules)` where `direct_rules`
     is a list of rule records matching the existing `GrammarRule`
     shape (note: `GrammarRule` already ships with both `expression:
     String` and `expression_data: SourceData`; the design note for
     `cai-gu31` commits on which is authoritative for source-
     constructed grammars). `extends` is an optional parent grammar
     value or grammar id.
   - Both records get stable ids from the existing `StableIdBuilder`
     domains. Equality of source-data records produces equal ids; this is
     how source-constructed grammars and host-registered grammars stay
     interchangeable.

2. Add construction primitives to the host call surface.
   - `make-grammar(name, extends, direct-rules)` returns a grammar value.
     `direct-rules` accepts the source-data shape, not strings, and goes
     through the same projection path host-registered grammars use.
   - `make-language-environment(name, parser, expander?, evaluator?,
     parent?)` returns an environment value.
   - Construction validates: rule names unique within the grammar; parent
     grammar resolves to an existing `Grammar`; the returned record is
     equal-as-data to a fully host-registered equivalent.

3. Add a session binding surface.
   - `CompilerSession` and `IncrementalCompilerSession` grow three slots
     bound by source: `parser`, `expander`, `evaluator`. Defaults match
     today's behavior (base-loko grammar, identity expander, current
     evaluator).
   - Source binds them with explicit calls — `set-parser(g)`,
     `set-expander(f)`, `set-evaluator(e)` — that go through the same
     session API the registry currently uses internally. No new syntax
     yet.
   - Workbench directives (`// grammar: derived-host`) lower to the
     equivalent `set-parser` call against the registry's named grammar.
     One code path, two surfaces.

4. Thread bindings through the artifact graph.
   - Add a `SessionBindings` artifact between `source` and
     `environment-resolution`. Stable id derived from the bound grammar id
     plus expander/evaluator identities.
   - A rebinding edit invalidates `SessionBindings`,
     `EnvironmentResolution`, `GrammarStack`, `GrammarParse`, and
     downstream. A method-body edit invalidates none of these.
   - The current registry's static-lookup path becomes a "registered
     default bindings" fallback consulted only when the session has no
     explicit binding.

5. Project source-constructed records through MOP/EOP.
   - `inspect grammar:<name>` works the same whether the grammar was
     host-registered or source-constructed. The `projection.origin` field
     distinguishes them — adding `"source-constructed"` to the three
     existing values (`"compiler-projected"`, `"compiler-projected-prototype"`,
     `"trusted-host-fixture"`).
   - `show-grammar-stack` reflects the bound parser, not just registry
     defaults.
   - New EOP affordances: `show-session-bindings`,
     `show-environment-construction` (tracing the source data back to its
     construction call site).

### Slice B — Source-Constructed Grammar Demo

> Depends on `cai-7uy0` (source-authored grammar declarations design note)
> and the Slice A binding surface. `cai-bq64` (span remapping) would
> sharpen the diagnostics this slice produces but is not blocking.

A single Loko source file constructs a fresh grammar, builds an
environment around it, binds it as the session parser, and runs the
remainder of the file under that grammar.

1. Pick a self-contained demo grammar.
   - A tiny calculator-shaped grammar that recognizes integer-literal
     additive expressions and emits `frontend-function` forms, similar to
     the existing `CalculatorStagedGrammar` adapter but constructed
     from source data instead of registered in Rust.

2. Write the demo as `corpus/pass/grammar/source_constructed_calculator.loko`.
   - The file begins under `base-loko`. It constructs the calculator
     grammar as a source-data literal, calls `make-grammar(...)` and
     `make-language-environment(...)`, then `set-parser(env.parser)`.
   - The remainder of the file is parsed under the new grammar. The
     existing staged-region machinery handles the activation boundary; the
     difference is that the grammar wasn't registered in Rust.

3. Test the demo end-to-end through `interloko_lab`.
   - `interloko_lab run` produces the same numeric result the equivalent
     staged-calculator fixture produces.
   - `interloko_lab inspect grammar:source-calculator` shows the
     source-constructed origin and the source span of the construction
     call.
   - `interloko_lab show-parse-trace` reports the activation boundary
     between `base-loko` (file head) and `source-calculator` (file
     remainder).

4. Cover invalidation for source-constructed grammars.
   - Editing the literal that defines `direct-rules` invalidates the
     grammar id, session bindings, and downstream artifacts.
   - Adding a comment above the construction site leaves grammar object
     ids stable.
   - Editing a Loko method body below the activation does not invalidate
     `SessionBindings` or `EnvironmentResolution`.

### Slice C — Reserved: Source-Authored Action Authority

> Depends on `cai-rh0v` (structural semantic actions design note) and
> `cai-k6p7` (capability policy). Cannot start until both notes are
> merged.

Deferred. When pursued, this slice introduces the capability machinery
needed to safely admit source-authored action bodies:

- Concrete capability vocabulary (`InspectGrammar`, `DefineGrammar`,
  `ExtendGrammar`, `OverrideRule`, `ActivateEnvironment`, `EmitSyntaxForm`,
  `EmitSemanticFact`, `CallPrimitive(name)`).
- Source-authored grammar actions that emit `frontend-form` results, not
  host effects.
- An action-evaluation surface that admits primitives by capability grant
  only.
- Enforcement of the `capabilities` field already present (but inert) on
  environment and grammar records.

Ambient `eval`-in-actions stays out of scope until this slice; that is
the host-authority loss Interloko is explicitly avoiding.

### Risks

- A `<language-environment>` value that differs from the host-registered
  shape will fork the grammar object model. Mitigation: both paths produce
  the same `Grammar` and `LanguageEnvironment` records; source data is the
  shared format.
- A session binding surface that smuggles authority into source (e.g. a
  `set-parser` that quietly accepts a host function reference) will
  re-introduce ambient host evaluation through the back door. Mitigation:
  `parser` is a grammar value, not a function; `expander` and `evaluator`
  are reserved slots whose source-bindable shape is deferred to Slice C.
- Construction primitives that bypass the existing rule projection path
  will let source-constructed grammars drift from host-registered ones
  over time. Mitigation: a single internal `project_grammar` function
  consumes source data and emits records; both `make-grammar` and the
  host registry call it.
- Workbench directives kept as a parallel resolution path will silently
  diverge from the source-binding path. Mitigation: directives lower to
  the same `set-parser` call against named registry entries.
- Source-constructed grammars without the action capability surface will
  tempt a future slice to add `eval`-shaped actions before the capability
  story is concrete. The invariant list and Slice C fence exist to keep
  that door shut until the capability vocabulary actually ships.
