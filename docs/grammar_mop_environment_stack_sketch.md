# Source-First Language Environments For A Holdable Substrate

A working sketch for the next phase of grammar MOP work in Interloko.
The goal is a substrate that stays holdable as it grows — small
enough and *boring enough* that one working memory (human or LLM)
can hold it *and* work on a new problem with room to spare. The
mechanism is the slow fold from two parallel surfaces (host-side
grammar machinery and source-side grammar use) into one. Each
landed slice is judged on whether it folds chunks or adds them.

This is exploratory, not a slice plan. The motivation section names
the destination explicitly so design choices can be evaluated against
it. The mechanics section sketches what source-constructed
environments and grammars look like. The worked example is
Smalltalk-on-Loko, with a three-deep variation showing the same
mechanism scales to longer stacks.

## North Star: Calm, Boring, Holdable

One anchor: **the whole substrate — language, compiler, runtime,
image, MOP, EOP — should fit inside one working memory, with
enough room left over to actually work on a problem.**

"Holdable" is one face of a single property. Two other faces of the
same property:

- **Calm.** The substrate doesn't surprise you. You can leave it
  alone for a month and come back without re-learning anything.
  Surprises are extracted into named records, stable IDs, and
  read-only metaobjects, where they stop being surprises and
  become facts you can look up. The grammar MOP that ships today
  is calm in this sense: a `Grammar` is a record with stable
  identity, projection origin, and EOP inspection. You don't have
  to remember how parsing works to inspect it.

- **Boring.** Each mechanism is the obvious choice for what it
  does. Reading the code, you can predict the shape before
  reading it. Cleverness is reserved for the problem the program
  is solving; the substrate stays predictable. The shipped
  approach to capabilities (a small enum, attached to adapters,
  with one variant today) is boring in this sense — the kind of
  boring that ages well.

These aren't three different aesthetic preferences. **They are
three projections of one underlying property: a substrate whose
mechanisms are few, well-named, predictable, and stable.** When
the substrate has those properties, reading it costs less
attention. When reading costs less attention, more attention is
available for the actual problem.

For a human reader, holdability is the seven-plus-or-minus-two
ceiling Miller named, applied at the conceptual level. For an
LLM, it's concrete and measurable: tokenized substrate plus
problem plus working solution must fit inside the context window
with headroom to think.

The discipline this implies is **trajectory, not budget**. Each
landed slice gets evaluated on whether it makes the substrate
more or less holdable, calmer or noisier, more boring or more
surprising. Two visible artifacts:

- **Token-count of the substrate**, as a falsifiable proxy. We
  measure it. We watch it move slice by slice. Target ranges are
  tied to specific models: under ~100K tokens leaves working room
  inside a 200K window like Sonnet's; under ~500K leaves room
  inside this conversation's 1M Opus window. The current substrate
  is around 30K Rust lines / ~315K estimated tokens. **We are
  approaching the discipline from above, not from greenfield.**
  The expected near-term trajectory is up before down — lifting
  the substrate into a more compressible shape means coexisting
  with the old shape until the migrations land.

- **Chunk-count per slice.** Each slice declares: does it add a
  distinct mechanism a reader has to hold separately, remove one,
  or fold an existing one into shared machinery? A slice that
  adds a parallel pipeline costs chunks even if its line count is
  small. A slice that makes two existing pipelines share
  mechanism removes chunks even if its line count goes up
  temporarily.

The point of trajectory rather than absolute budget: lifting from
~30K lines into a more compressible substrate typically goes
net-positive on lines for several slices before the shedding
starts. Each new abstraction has to coexist with what it
eventually replaces. The test isn't a fixed line count — it's "is
the trajectory bending toward fewer distinct mechanisms, calmer
surfaces, more boring extension points, and is each landed slice
trading lines for compression?"

## The Calm/Boring Argument For This Work

The grammar MOP work has already done some of the chunk-folding.
A `Grammar` is one record type that covers many roles (base, host-
derived, staged-region). A `GrammarRule` is one record type with
stable identity across inheritance. These are calm choices: when
something parses, there's one place to look. When something fails
to parse, there's one diagnostic shape. When something gets
inherited, there's one resolution function.

Where it's *not* yet calm: there are two ways to extend Loko's
grammar surface. The first is to patch the substrate (write a
Rust trait impl, register it in the static registry, rebuild). The
second is to use what the substrate exposes (write a
`// grammar-activate:` directive, run with the existing binary).
These two paths produce records of the same shape — the projection
is calm — but the *operations* on those records bifurcate. A user
who wants to add a grammar has to know which path applies. The
substrate is not yet boring about extension.

The fold this sketch proposes — `make-grammar` and
`make-language-environment` as source-callable primitives going
through the same projection path the host registry uses — makes
extension boring. After the fold, "how do I add a grammar?" has
one answer. The host registry remains, holding *named defaults*
the session starts with. Source-side construction is the same
operation with a different starting point. **The two extension
paths fold into one, with the registry as a special case rather
than a separate mechanism.**

This is what calm/boring/holdable looks like at the slice level:

- *Calm:* the new operation behaves like the existing inspection
  surface — read-only records, stable IDs, structured EOP
  projection. No new surprise modes.
- *Boring:* the new primitives are the obvious choice for what
  they do. `make-grammar` produces a grammar; it doesn't also
  register, activate, or evaluate. One name, one job.
- *Holdable:* one extension model, not two. Reading the substrate,
  you find one mechanism whose two construction paths share a
  projection.

Subsequent slices (stream-type tag, pattern unification, evaluator
binding) extend the same fold. Each one collapses a pair of
mechanisms (grammar rules vs. `match` patterns; text parsers vs.
AST walkers; source readers vs. AST evaluators) into one mechanism
with parameters. Whether all of these land is open; *whether the
direction of each landed slice is correct* is the test the
discipline applies.

## Aside: Existence Proofs From OMeta and STEPS

The chunk-folding above isn't speculative. Two lines of work
demonstrate that one grammar mechanism — rules with inheritance
and overriding, operating over any stream — can cover parsing,
AST rewriting, tree pattern matching, code generation, and
analysis:

- **OMeta** (Alessandro Warth, *OMeta: an Object-Oriented Language
  for Pattern Matching*, OOPSLA 2007 / dissertation 2009). The
  OMeta optimizer is itself written as an OMeta grammar that
  operates on parsed OMeta abstract syntax — the same rule
  machinery that recognizes characters recognizes AST nodes.
- **VPRI STEPS** (Alan Kay's NSF project, 2007-2012, *Steps
  Toward Expressive Programming Systems*). Maru, COLA, the
  Nile/Gezira graphics chain, and the rest of the STEPS work
  demonstrate that aggressively shared mechanism makes the kind
  of holdability discipline this sketch invokes a realistic goal
  rather than aspiration.

These references are inspirations, not interface targets. The
original grammar MOP plan (the document Bruce executed in the
shipped slice) scoped slice 1 with the note that it does not
own "OMeta compatibility, MOO compatibility" — language that
survived into the shipped design note. Read literally, that was
a *slice-scoping* boundary: the first slice does not pursue
compatibility because the first slice is the read-only projection
of the existing parser. It is not a claim that OMeta-shaped
capability is off the table for the longer arc; it's the
discipline of keeping slice 1 small.

This sketch sits in the longer arc and looks toward OMeta-shaped
capability as the natural fold beyond what slice 1 delivered. We
should be honest about what we are and aren't promising:

- **Not claiming OMeta interface compatibility.** No commitment
  to OMeta's syntax or its specific algorithms. No interop with
  OMeta programs.
- **Not yet promising OMeta's load-bearing features.** Higher-
  order rules (rules taking rules as arguments — the
  OMeta-optimizer pattern), semantic predicates (rules that
  examine bindings to decide success/failure), and full
  bootstrap (the compiler written in itself) are *the* features
  that give OMeta its compression bite. Whether Loko reaches
  that range is open; this slice isn't where the answer lands.
- **Treating chunk-folding as the goal**, with OMeta as one
  existence proof of the mechanic. The discipline doesn't require
  OMeta-equivalence to hold up; it requires *some* mechanism that
  folds chunks. OMeta is one with a public track record.

## What Already Holds

The shipped grammar MOP gives Loko grammar *values*, not just grammar
infrastructure. Today:

- `LanguageEnvironment` and `Grammar` are records with stable ids,
  EOP projection, and inspection affordances. `BaseLokoEnvironment`
  and `BaseLokoGrammar` *are* grammar values in the MOP sense.
- `GrammarRule` records exist for every projected rule, with stable
  ids and EOP projection (`grammar-rule:base-loko/function-definition`).
- `DerivedHostGrammar` shows the value model already supports
  inheritance: one grammar extends another, effective rules are
  computed, overrides are inspectable.
- Staged adapters (`CalculatorStagedGrammar`, `RecordsStagedGrammar`
  — projecting grammar values named `CalculatorRegionGrammar` and
  `RecordsRegionGrammar`) produce `FrontendForm` values that the AST
  consumes directly.
- `GrammarFrontendRegistry` provides a session-owned lookup over
  these values, with a clean EOP surface (`grammar-registry:session`,
  `registered-grammar-environment:*`, `staged-grammar-adapter:*`).

The values are real. The MOP describes them. EOP projects them. The
foundation is correct.

## The Operational Gap

Measured against the chunk-folding the holdability discipline asks
for (using OMeta as the reference shape, not the equivalence
target), three operations on those already-valid values are
missing or constrained:

1. **No source-side construction.** Only the compiler builds
   `Grammar` and `LanguageEnvironment` records. There is no
   `make-grammar(name, extends, rules)` source can call to produce
   a record that projects through the same MOP/EOP surface
   `BaseLokoGrammar` does. OMeta's first move — evaluating a grammar
   literal and getting a grammar value — has no Loko-callable
   analogue.

2. **Stream type is implicit in the adapter trait, not the value.**
   `StagedGrammarAdapter::parse_region` takes `&str`. The value
   shape (`Grammar`, `GrammarRule`) doesn't declare what kind of
   stream it operates over; only the trait does, and the trait
   commits to text. OMeta's "parse any stream" property — values
   that advertise their stream type and the same machinery
   dispatching on it — has no analogue.

3. **Same machinery does not interpret Loko.** Parsing, semantic
   action evaluation, and AST traversal are separate pipelines.
   OMeta's bootstrap property — the optimizer is itself written in
   OMeta and runs through the same engine that parses everything
   else — has no analogue. The records exist, but the *evaluator*
   half of parser/expander/evaluator/renderer is host-only.

The first gap is the smallest, the one this branch's tickets address
directly. The second is the stream-shape note. The third is the
longer-arc work the value model keeps available without committing
to it.

Measured against the FONC discipline, the cost of each gap is the
same shape: subsystems that *would* share mechanism if it were
operationally available end up paying line cost for parallel
implementations. A grammar a user wants to construct is paid for in
a Rust patch instead of a Loko literal. A parser over tokens is paid
for in a parallel trait. An IR walker is paid for in its own pass
machinery. The records exist to amortize all three; only the
operations to use them are missing.

## The Move

Complete the operational vocabulary on the grammar values that
already exist. Specifically:

- Add `make-grammar` and `make-language-environment` as source-
  callable primitives. They produce the same `Grammar` and
  `LanguageEnvironment` records the compiler produces, going
  through the same projection path. The records distinguish their
  origin through `projection.origin`. Three values already ship
  (`"compiler-projected"`, `"compiler-projected-prototype"`,
  `"trusted-host-fixture"`); source construction adds a fourth,
  `"source-constructed"`. The record shape itself doesn't change.
- Add a session binding surface (`set-parser`, `set-evaluator`,
  etc.) that source drives directly. Today the active grammar is
  selected by workbench directive resolved through the registry;
  the binding surface makes the same operation a source-level call
  against a grammar value. Workbench directives become sugar for
  these calls, lowering to the same code path.
- Let rule expressions be structured patterns over a declared stream
  type, rather than opaque strings. Even for text grammars this pays
  off: the MOP describes rule structure instead of treating it as
  opaque. The stream-type slot lets future operations (rewrite
  passes, token-stream grammars) inhabit the same record shape.

Once these operations exist, the registry's role is the right one:
named defaults for the session's starting bindings, lookup over the
host-shipped values. No change to the registry itself; it stops
being the *only* path to values that already exist.

This sketch addresses the construction and binding operations. The
stream-type slot is treated in
`docs/grammar_mop_rewrites_and_streams.md` as a small commitment to
fold into the same design note. The bootstrap-replication doc shows
what one concrete program looks like once construction and binding
are source-level.

## Matryoshka Stacking As A Consequence

The holdability discipline, working through the chunk-folding
shape OMeta and STEPS demonstrate, implies a particular structural
form: **language environments stack, each
one inside the previous one's authority and rendering scope.** Inner
environments inherit from outer ones; their grammars extend outer
grammars; their renderers fall back to outer renderers for forms
they can't express; their capability sets are subsets of their
parents' (or, more precisely, must be authorized by the parent
environment to hold).

This isn't a separate idea — it's what falls out when source can
construct, name, and bind the grammar values the MOP already
projects. Each layer extends the previous one through the same
mechanism the previous one used. There is no separate "compiler
infrastructure" for layers to register against; they compose by
ordinary value-level reference.

A program that wants Smalltalk-style syntax on top of Loko doesn't
register a Smalltalk adapter and switch to it. It *opens* a
Smalltalk-shaped environment *inside* the current Loko-shaped one. The
outer environment provides:

- the host grammar against which the inner grammar's rules are
  expressed (base-loko's expression syntax appears inside Smalltalk
  blocks);
- the host primitives the inner environment is *allowed* to call
  (`string-length`, `array-at`, etc., granted explicitly by the
  outer environment);
- the rendering vocabulary the inner renderer falls back to when it
  encounters forms it can't express in its own grammar;
- the parent grammar that the inner grammar's effective-rule
  resolution walks when an inner rule delegates.

The inner environment, in turn, can be the outer environment for a
*further* inner environment. The stack is open-ended.

This is the structural shape of the open object model. Every environment
sees its parent the way every object sees its class; every grammar
extends another grammar the way every class extends another class. The
mechanism is one mechanism, not a special "compiler" one.

## Discipline Carried Over

Open object model mechanics, Interloko discipline. Three rules are
load-bearing and any proposed change has to defend them:

1. **No ambient host evaluation from grammar actions.** Some
   metacircular systems' grammar actions call `(eval …)` and run
   arbitrary code at parse time. Interloko's actions emit *structural*
   results — a `FrontendForm` record AST lowering can consume — and
   never run host code at the grammar layer. This is what keeps grammar
   extension inspectable and reproducible.
2. **Capability vocabulary is enumerated, not ambient.** Host
   primitives a grammar can invoke (`string-length`, `array-at`, etc.)
   are named, granted per environment, and checkable. The shipped
   `GrammarExtensionCapability::EmitFrontendForms` is the only
   capability today; the rest of the vocabulary
   (`InspectGrammar`, `DefineGrammar`, `ExtendGrammar`, `OverrideRule`,
   `ActivateEnvironment`, `CallPrimitive(name)`) is reserved for
   later slices but the *shape* — one enum, one check site —
   is the model.
3. **Read-only first, mutation later.** Every metaobject the MOP
   exposes today is a record with a stable id and an EOP projection.
   Source-constructed environments and grammars must inhabit the same
   record shape host-registered ones do, not a parallel value system.

A proposal that erodes any of these is the failure mode. Source-level
construction of environments and grammars without these constraints is
just "more registry, with worse types."

## Minimal Background On Shipped Types

For readers cold to the codebase, the types referenced in this sketch
(verified against `crates/interloko_compiler/src/grammar_frontend.rs`):

- `LanguageEnvironment { id, slug, name, grammar_stack:
  Vec<GrammarId> }` — read-only metaobject, projected through EOP as
  `language-environment:<slug>`. Today's shipped record does *not*
  carry a `capabilities` field or a `parent` reference; both are
  proposed additions discussed later in this sketch.
- `Grammar { id, slug, name, extends: Vec<GrammarId>, direct_rules:
  Vec<GrammarRuleId>, effective_rules: Vec<GrammarRuleId> }` —
  read-only metaobject, projected as `grammar:<slug>`. Effective
  rules are computed from inheritance with override resolution. No
  `capabilities` field on the shipped record.
- `GrammarRule { id, grammar, grammar_slug, name, expression:
  String, expression_data: SourceData, projection }` — projected as
  `grammar-rule:<grammar-slug>/<rule>`. Note `expression_data`:
  rule expressions already ship in *both* a human-readable string
  form *and* a structured `SourceData` form. The structured form is
  projected and inspectable today.
- `GrammarProjection { origin: String, location: String,
  source_span: Option<Span> }`. Three `origin` strings ship today:
  `"compiler-projected"` for base-loko rules, `"compiler-projected-prototype"`
  for the staged adapter prototypes (calculator, records), and
  `"trusted-host-fixture"` for derived-host. A fourth value,
  `"source-constructed"`, is what this sketch proposes adding.
- `EffectiveGrammarRule { id, grammar, grammar_slug, name,
  selected_rule, selected_rule_grammar, overridden_rule,
  resolution }`. Resolution is `Direct | Inherited | Override`.
  Currently single-level: `derived_effective_rules` walks one
  parent's `base_rules` looking for overrides; multi-level chains
  would need an iteration not yet implemented.
- `FrontendForm { kind: Function | Class, source_span }` — the
  structural result a staged grammar adapter emits. AST lowering
  consumes these directly (commit `dafe033`).
- `FrontendExpression` — what a `FrontendForm`'s body holds. The
  current variants are minimal; `FrontendExpression::LokoText { text,
  span }` is a fallback that re-parses raw text through the base
  parser. Eliminating that fallback piece by piece is one of the
  natural pressures on this design.
- `GrammarExtensionCapability` — currently a `Copy` enum with one
  variant, `EmitFrontendForms`. Capabilities ship attached to
  staged grammar *adapters* (`GrammarExtensionDescriptor.capabilities`),
  not to environments. This sketch's proposal to attach
  capabilities to environments instead is a relocation, not an
  addition.
- `StagedGrammarAdapter` — the trusted Rust trait registered in
  `GrammarFrontendRegistry`. The trait's `parse_region` takes
  `&str`. The two shipped adapters are `CalculatorStagedGrammar`
  and `RecordsStagedGrammar` (their *grammar names*,
  `CalculatorRegionGrammar` / `RecordsRegionGrammar`, are string
  constants used for projection). There is no source-level way to
  define one.
- `GrammarFrontendRegistry` — the session-owned named-defaults
  lookup. It holds host-shipped grammar values and resolves
  `// grammar:` (whole-file environment) and `// grammar-activate:`
  (region-level extension) directives against them.

The plan (`docs/grammar_mop_plan.md`) proposes Slice A: adding
source-callable `make-grammar` and `make-language-environment`
primitives that produce the same record shapes the host registry
ships, plus session bindings (`set-parser`, etc.) so source can
drive the active environment directly. This sketch is what writing a real program against
that slice looks like.

## The Worked Example: Smalltalk Inside Loko

The example used throughout this sketch — analogous to the open object
model literature's Smalltalk-on-Lisp, but with Loko playing the host
role — is **a Smalltalk-like language implemented as a grammar layered
over Loko.** A single source file does five distinct things in one
image:

1. Defines host helpers (utility functions, class-management
   structures) in the base Loko language.
2. Constructs a grammar value, then rebinds the session's `parser` to
   it. The language switch is a value-level operation in Loko.
3. The rest of the file is parsed by that grammar — Smalltalk-style
   class declarations, method definitions, top-level expressions.
4. Method bodies offer two forms: `[ … ]` is Smalltalk; `{ … }` is an
   escape back to the host language — inline low-level code that
   directly invokes host primitives like `host-string-length` or
   `host-array-at`.
5. The same image runs the program after the language switch — there
   is no separate "compile" and "run" phase.

The structurally interesting parts for this sketch are (2), (4), and
(5): source-level grammar construction; an inline-IR escape inside a
method body; a same-image evaluation model.

## Sketched — A Two-Environment Stack

Here is what the example could look like, assuming the plan's Slice A
has shipped. The stack is two environments deep:

```
base-loko                                  — file head; host primitives
                                             and Loko helpers live here
  smalltalk-on-loko                        — inner environment; its
                                             grammar extends base-loko's;
                                             granted CallPrimitive
                                             capabilities for the host
                                             primitives it relies on
```

The outer environment provides the inner one with the host calls
Smalltalk-style methods will need. These are written as ordinary Loko
functions, then granted to the inner environment as named
capabilities.

### Outer Environment — Loko Helpers

```loko
// grammar: base-loko

define class <st-block> (<object>)
  slot arity :: <integer>, required-init-keyword: arity:;
  slot body  :: <function>, required-init-keyword: body:;
end

define function st-block-call(block :: <st-block>, args :: <vector>)
  // dispatch table by arity; not interesting for the sketch
  apply(block.body, args)
end

define function st-error(message :: <string>)
  signal(message)
end

// These are the host primitives the inner environment will be granted.
// They are ordinary Loko functions — no special status.
define function host-string-length(s :: <string>) => (<integer>)
  string-length(s)
end

define function host-array-at(a :: <array>, i :: <integer>) => (<object>)
  array-at(a, i)
end

// ... and so on for each primitive the inner environment needs
```

Nothing here is special. The outer environment is just Loko code with
some classes and helpers.

### Constructing The Inner Environment

The syntax below uses `grammar:base-loko` and
`language-environment:base-loko` as if they were Loko-level value
references. They aren't, yet — those strings are EOP projection
paths (today only addressable from workbench inspection). A real
`cai-gu31` design note has to specify how source code names
existing grammar and environment values: probably a new
namespacing convention (`registered-grammar/base-loko` or similar),
probably a lookup primitive
(`(find-registered-grammar #base-loko)`). The illustrative syntax
here treats those names as resolved values, but the resolution
mechanism is itself part of the design.

```loko
let smalltalk-grammar =
  make-grammar(
    name: #smalltalk-on-loko,
    extends: grammar:base-loko,
    direct-rules: [
      rule(name: #st-method,
           expression: source-data:'unysend ":"_ identifier methodbody',
           ...),
      rule(name: #methodbody,
           expression: source-data:'"["_ statements "]"_  |  "{"_ inline-host "}"_',
           ...),
      rule(name: #inline-host,
           expression: source-data:'identifier (expression)*',
           ...),
      // ... more rules
    ]);

let smalltalk-env =
  make-language-environment(
    name: #smalltalk-on-loko,
    parser: smalltalk-grammar,
    parent: language-environment:base-loko,
    capabilities: [
      // Granted from the outer environment's authority
      call-primitive(#host-string-length),
      call-primitive(#host-array-at),
      call-primitive(#host-set-array-at),
      call-primitive(#host-array-length),
      // ... one per allowed primitive
    ]);

set-parser(smalltalk-env.parser);
```

Three things to notice:

1. **`parent: language-environment:base-loko`** is the matryoshka link.
   The inner environment knows its outer.
2. **`capabilities:`** is an explicit grant. The outer environment is
   authorizing the inner one to call these specific Loko functions.
   The granting authority is implicit (it's the current session's
   environment), but the *granted set* is named.
3. **`set-parser(smalltalk-env.parser)`** changes the reader's
   grammar from this point in the file to end-of-file. The whole tail
   of the file is now Smalltalk.

#### The Phase-Model Problem This Surfaces

This example presupposes a capability the shipped pipeline does not
yet have: **interleaved read-eval**. Today's compilation is batch —
source → parse → AST → sem → lower → tape → run. The runtime
evaluation of `let smalltalk-grammar = make-grammar(...)` happens
*after* the entire file is already parsed by `syntax.rs`. There is
no point in the current pipeline where `set-parser` could change
how subsequent source is read, because all reading is already done
before any evaluation runs.

Making this example actually work end-to-end requires either:

- **An interleaved phase model**, where `set-parser` is a recognized
  phase boundary the reader honors mid-file. This is closer to
  Maru/OMeta and to Lisp's READ/EVAL/PRINT loop. It's a substantial
  pipeline change.
- **A compile-time-only declaration**, where `set-parser` is a
  *static* directive recognized by the parser frontend (similar to
  today's `// grammar:` and `// grammar-activate:` workbench
  directives) rather than a runtime call. Source can declare which
  grammar is active for a region, but cannot compute one to use.
  Much smaller change; loses the value-level dynamism the rest of
  this sketch argues for.
- **A staged separation**, where the grammar-construction part of
  the file runs first in a pre-pass that builds the environment,
  and the rest of the file is parsed in a second pass using it.
  Halfway between the two — preserves dynamism in the construction
  phase, batch evaluation otherwise.

The plan (`grammar_mop_plan.md`) currently invariant-states
"Existing Loko programs keep compiling unchanged. The default
session bindings reproduce today's behavior bit-for-bit." That's
compatible with options 2 and 3, but option 1 requires explicit
opt-in. **A real `cai-gu31` design note has to commit on which
phase model Slice A targets** — the current sketch glosses past
this and the worked examples assume option 1 without saying so.

### The Body — Smalltalk With Inline Host

```loko
// from this point forward, the file is parsed by smalltalk-grammar

Example : Object ()

Object print     { host-print self }
Object println   [ self print. Example newline. self ]

String size      { host-string-length self }
String at: n     { host-array-at self n }
Array at: n      { host-array-at self n }

Integer + other  { host-integer-add self other }

Object subclassResponsibility
  [ Example error: 'a subclass should have overridden this message' ]

Example statistics.
```

`[ … ]` is parsed as Smalltalk by the inner grammar and lowered into
ordinary Loko expressions (message sends become function calls,
identifiers are looked up in scope, etc.).

`{ … }` is parsed by an `inline-host` rule whose action emits a
`FrontendExpression::InlineHost` variant — see the next section.

The whole file is one image: the inner environment was constructed by
running Loko code in the outer environment, and the Smalltalk body
runs in the same session that defined the helpers.

## Actions vs Expressions

Before going further, a distinction the rest of this sketch depends on:
**actions** and **expressions** are not the same thing in Interloko's
frontend, and conflating them is the exact failure mode the discipline
exists to prevent.

| | Where it lives | When it runs | What it can do |
|---|---|---|---|
| **Action** | In a grammar rule, attached to a recognizer | At parse time, on rule match | Emit a `FrontendForm` or `FrontendExpression` value, structurally. Never invoke host code, never call `eval`. |
| **Expression** | Inside a `FrontendForm` body (a `FrontendExpression` variant) | Never at parse time; lowered to AST later by the active environment's evaluator | Carry primitive references, names, literals. AST lowering, not the action, decides if and how to give them meaning. |

The crisp invariant: **actions produce expressions; expressions are
inert until AST lowering chooses to give them meaning, with capability
checks at the meaning-giving step.**

A worked illustration of the next section: when the inner grammar's
`inline-host` rule recognizes `{ host-string-length self }` inside a
method body, its *action* emits a `FrontendExpression::InlineHost`
value referencing the primitive `host-string-length`. The action does
*not* call `host-string-length`. AST lowering — running later, with
access to the active environment's capability set — checks whether
this environment may invoke that primitive, and either lowers the
expression to a host call or emits a `denied-primitive` diagnostic.

The boundary matters because:

- **Capability checks have a stable site.** They run at AST lowering,
  once per expression instance, against the *active* environment.
  Capability checks scattered across grammar actions would be much
  harder to reason about (does the action's enclosing environment
  count? the parent's? the registered adapter's?).
- **Grammar-time stays reproducible.** An action that emits structural
  values is deterministic and inspectable. An action that runs host
  code is neither.
- **The MOP can describe everything.** Expressions are records with
  EOP projection. Actions that emit them are inspectable through
  the affordances already shipped — `show-grammar-extension`
  surfaces the staged-region emission record, and a proposed
  `show-frontend-forms` (not yet shipped) would render expression-
  level detail. There is nothing happening at parse time that the
  MOP can't describe.

Collapsing the distinction — letting actions run code, or letting
expressions execute at parse time — would eliminate the capability
boundary and most of the reason to have a metaobject protocol for
grammars at all. The open object model literature's `eval`-in-actions
shape is what this distinction explicitly rejects.

## Inline Low-Level IR Within A Block

The `{ … }` escape inside a method body is the place where structural
discipline meets practical necessity. The inner grammar can't express
every operation it needs (integer arithmetic, host I/O, primitive
collection access); the outer language can. The open object model
literature handles this by letting grammar actions `eval` raw code at
parse time.
That breaks every invariant the Interloko discipline preserves.

The shape that fits Interloko's discipline is a structural one:
`{ … }` recognizes a host-primitive call and emits a new expression
variant.

### A Distinct Expression Variant

Add to `FrontendExpression`:

```rust
pub enum FrontendExpression {
    LokoText { text: String, span: Span },
    // ...
    InlineHost {
        primitive: String,
        arguments: Vec<FrontendExpression>,
        source_span: Span,
        capability: GrammarExtensionCapability,
    },
}
```

The inner grammar's `inline-host` rule recognizes `{ <primitive>
<arg>* }` inside a method body and emits this variant directly. **No
host evaluation happens at grammar-action time.** The variant is data;
AST lowering decides whether the primitive is callable from this
environment.

Note: today's `GrammarExtensionCapability` derives `Copy` and has
one variant (`EmitFrontendForms`). A capability variant carrying a
primitive name (e.g. `CallPrimitive(String)`) would remove `Copy`
and ripple through every consumer — `EMIT_FRONTEND_FORMS_CAPABILITIES:
&[GrammarExtensionCapability]`, `required_capabilities() -> &'static
[GrammarExtensionCapability]`, and all the `Vec<...>` field types.
This isn't a small ripple, and the design note (`cai-8ii0`) should
specify either how to absorb the change or whether to keep the
primitive name in a *separate* field on `InlineHost` rather than
inside the capability variant.

### A Capability Check At AST Lowering

`InlineHost` carries a capability tag (`CallPrimitive(name)` in the
reserved vocabulary). AST lowering looks up the primitive against the
active environment's `capabilities`:

```
smalltalk-on-loko has:
  CallPrimitive(host-string-length)
  CallPrimitive(host-array-at)
  CallPrimitive(host-set-array-at)
  ...

If an InlineHost references a primitive *not* in this list:
  → diagnostic: denied-primitive
    code: GRAMMAR-DENIED-PRIMITIVE
    structured args: { environment, primitive, source-span }
```

If the recognized primitive *isn't* in the allow-list, AST lowering
emits a structured diagnostic, not the call. This sketch *illustrates*
one capability-check site (AST lowering of `InlineHost`) but does
not pre-decide the capability vocabulary — that's `cai-k6p7`'s
design-note work. `cai-8ii0` depends on `cai-k6p7` precisely so the
named capability (here `CallPrimitive`) and the diagnostic code
(`GRAMMAR-DENIED-PRIMITIVE`) inherit their semantics from `cai-k6p7`
rather than being committed in advance.

Three observations:

1. The grant chain is explicit and inspectable: the outer environment's
   `make-language-environment` call lists exactly which primitives the
   inner environment can use.
2. The check is at one site — AST lowering of `InlineHost` — which is
   far easier to reason about than a general capability policy
   sprinkled through the compiler.
3. The primitive itself is just a Loko function. The "capability" isn't
   a special status; it's just "may this environment call this
   function." That keeps the host primitives in the same value space
   as the rest of Loko.

### A Workbench Affordance That Shows Them

A new `show-frontend-forms` affordance (not yet shipped; would be
added by `cai-8ii0` or an adjacent ticket) renders the inline-host
nodes visibly. Today's shipped affordances —
`show-grammar-stack`, `show-grammar-rule`, `show-parse-trace`,
`show-grammar-registry`, `show-grammar-extension` — surface region
and rule data but don't drill into expression structure inside
emitted frontend forms. Shape would be:

```
frontend-function(name: <string>.size, body:
  inline-host(primitive: host-string-length,
              arguments: [name-ref(self)],
              capability: call-primitive(host-string-length)))
```

This makes the gap between "Smalltalk method body" and "host-primitive
call" load-bearing in inspection output, the same way effective vs.
direct rules are.

### Why This Falls Out Of Matryoshka Stacking

The inline-host mechanism is what makes the inner environment depend on
the outer one in a way the source can see. Without it, the inner
grammar would need to redefine every primitive operation from scratch,
or smuggle them in via implicit knowledge. With it, the dependency is
explicit: *these are the host functions the outer environment granted
the inner one, and the inner one can only invoke them through this
specific syntactic form, checked at one specific point in the
compiler.*

Matryoshka stacking demands this surface. An environment that nests
inside another must have a structured way to depend on its outer.
`InlineHost` is that way.

## Environment As Decompilation Boundary

The other side of the parser/expander/evaluator triple is the reverse
direction. The open object model literature shows this off explicitly:
ask a method object for its `source`, and you get the original surface
text back. In simple implementations, this works because the source
snippet was stored at definition time — there is no real decompilation,
the original text was kept around.

Interloko has the materials to do something stronger, and matryoshka
stacking is what makes it meaningful. The decompilation pass for a
given form must answer: *which environment's grammar should I render
this in?* And: *if this environment can't express the form, do I fall
back to its parent?*

### Why The Environment Is The Boundary

A `frontend-function` form lowered from `smalltalk-on-loko` has the same
AST/sem/lowered-IR shape as a `frontend-function` from `base-loko`. Once
it's past frontend, the form is environment-agnostic. But to render it
back — to show a user "what did I write?" — the renderer needs the
*originating environment* to choose which grammar's syntax to print:

```
                    +-------------------+
   AST/sem/lowered  |  Environment-     |   Rendered source per env
        (shared)    |  scoped           |
                    |  decompiler       |
                    +-------------------+
                          /         \
                         /           \
              base-loko-render   smalltalk-on-loko-render
                         |              |
        define function  |              |  Object timesRepeat: aBlock
        timesRepeat(...) |              |  [
        ...              |              |    ...
        end              |              |  ]
```

The decompiler reads from semantic IR (or lowered IR) and emits source
*in the vocabulary of an environment chosen by the caller*. Same lowered
form, multiple legitimate renderings.

### What An Environment Has To Carry For This

The plan's `<language-environment>` record gains a fourth functional
slot:

```
<language-environment>(
  name,
  parser,        // grammar id ref
  expander,      // frontend-form -> AST
  evaluator,     // AST -> sem/lower/tape
  renderer,      // sem -> source text in this env's grammar
  capabilities,
  parent?)
```

`renderer` is a function from semantic IR (or AST, depending on fidelity
needed) to text the environment's grammar would accept.

### The Matryoshka Fallback

This is where stacking earns its keep. For an environment whose grammar
can't represent a given semantic form, the renderer has two options:

- **Fall back to the parent environment's renderer.** Inner
  environments are nested inside outer ones; their grammars are
  *extensions* of the parent's. When the inner grammar can't represent
  a form, the parent grammar typically can — that's what makes it the
  parent. The renderer walks up the stack until it finds an
  environment whose grammar covers the form.
- **Emit a structured diagnostic.** If no environment in the stack can
  render the form (e.g. an `InlineHost` calling a primitive no
  environment in the stack has granted access to), the renderer emits
  `unrenderable-form` with the offending semantic id, so a caller can
  route to a fallback environment outside the stack, or display the
  form in raw structural shape.

The fallback chain makes the renderer a *total* function from (env,
sem-form) to (text-or-diagnostic). It also makes the matryoshka
relationship visible in the output:

```
[smalltalk-on-loko]   Object print [ self print ]
[smalltalk-on-loko]   Object size  { host-string-length self }
                                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^
                                   rendered in inner env

[smalltalk-on-loko]   define generic dispatch-method ...
                      ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
                      could not render in inner env;
                      falling back to base-loko renderer:

[base-loko]           define generic dispatch-method(receiver :: <object>, ...)
                        ...
                      end
```

The workbench can show this fallback explicitly. The output makes the
environment stack legible.

### What This Enables

- **Round-tripping under a language switch.** Compile under
  `smalltalk-on-loko`, then ask for the source of a method *in
  base-loko's grammar*. You get the lowered Loko, not the original
  Smalltalk. Useful for debugging, for understanding what the staged
  expander did, and for finding cases where surface and semantics
  drift.
- **A real source affordance for `InlineHost` expressions.** The
  inner-env renderer emits them as `{ primitive args… }`. The
  base-loko renderer emits them as host calls. The lowered IR is
  identical.
- **Environment-shaped diff.** Two environments that parse the same
  source differently produce different sem forms; comparing their
  renderers' outputs at each layer shows precisely where they diverge.
  This is what "Interloko has a MOP" buys you that an ordinary
  compiler doesn't.
- **Capability gates at the rendering boundary too.** A renderer can
  refuse to emit a form whose capability isn't granted in that
  environment. An inner environment without `CallPrimitive(host-...)`
  cannot render an `InlineHost` calling that primitive. The
  diagnostic carries the same code the parse-time check would.

### How It Fits With Slice A

The `renderer` slot is structurally the same kind of thing as `parser`,
`expander`, `evaluator`: a function-shaped binding the session looks up.
The plan already says `expander` and `evaluator` are reserved slots
populated by host defaults in Slice A. `renderer` joins them — also a
reserved slot in Slice A, defaulting to a host renderer that emits the
environment's grammar surface.

The implications are small:

- One new artifact-graph edge: `source -> session-bindings ->
  environment-resolution -> grammar-stack -> grammar-parse -> ast ->
  ... -> renderer-output`.
- A new EOP affordance: `show-rendered-form` or `decompile-as`, taking
  a semantic form id and an environment, returning the rendered text or
  a structured diagnostic.
- The existing materialize-as-debug-projection path (used for staged
  grammar reports today) becomes one implementation of `renderer`,
  promoted from "report-only" to a first-class environment slot.

This is the most directly open-object-model-shaped feature Interloko
could plausibly ship before the capability story is concrete: the
renderer is read-only, total, capability-aware, and structurally
identical to the parser slot.

## What This Sketch Reveals

- **The matryoshka relationship is load-bearing.** Inner-outer is not
  decoration; it's how capabilities are granted, how renderer fallback
  works, and how grammar inheritance is expressed. An environment
  without a parent link is a special case (the root); environments
  without parent links are not the design target.
- **Region activation isn't enough.** A faithful translation needs
  `set-parser` to affect more than a comment-delimited region.
  Whether that's whole-file-tail, until-restore, or staged-pre-pass
  is itself an open question (see the Open Questions section). The
  point for this analysis is that today's region-bounded
  workbench-directive activation is too narrow regardless of which
  scope wins.
- **Inline IR is the natural first capability check.** `InlineHost`
  pins capability enforcement at one observable point (AST lowering of
  one expression variant), which is much easier to reason about than a
  general capability policy. It's a good wedge: small, useful,
  inspectable, and forces the capability vocabulary to be concrete
  rather than aspirational.
- **`FrontendExpression::LokoText` is the obstacle that motivates
  this.** Today, the function-body fallback re-parses through the base
  parser. Inline IR can't go through that path because the base parser
  doesn't recognize host primitives as expressions. Either `LokoText`
  gains alternation with an inline-IR recognizer, or it's replaced
  piece by piece as structural variants land.
- **The renderer is the symmetry-restoring half.** A parser without a
  renderer makes the environment a one-way valve: source goes in,
  lowered IR comes out, no way back. Adding `renderer` makes the
  environment a real boundary, with the matryoshka fallback making it
  total even when individual environments are incomplete.

## Going Deeper: Three-Environment Stacks

The two-deep stack covers the structural points. The same mechanism
scales to longer stacks, and three-deep is where matryoshka stacking
starts to do real work that two-deep can't show.

A worked variation: **a small Lisp built on top of Loko, with
Smalltalk built on top of that.** Three environments:

```
base-loko
  lisp-on-loko          — S-expression reader; cons/car/cdr/eval defined
                          as ordinary Loko host helpers
    smalltalk-on-lisp   — Smalltalk grammar whose method body { ... } is
                          parsed as a lisp-on-loko form, not as a
                          base-loko call
```

What changes with three deep:

- **Capability grants flow down two levels.** `lisp-on-loko` grants
  `smalltalk-on-lisp` the right to invoke specific Lisp primitives
  (`cons`, `car`, `cdr`, etc.). Those Lisp primitives are themselves
  defined as Loko functions, granted by `base-loko` to `lisp-on-loko`.
  Smalltalk source cannot directly invoke a Loko function; it can only
  invoke Lisp primitives, which are themselves implemented via Loko
  primitives the outer environment authorized.
- **Renderer fallback walks two parents.** A semantic form Smalltalk
  can't render falls back to the Lisp renderer; if that can't either,
  it falls back to base-loko. The output shows which environment
  produced each rendered fragment, making the stack legible.
- **The inline-IR escape becomes layered.** `{ … }` inside a Smalltalk
  method body is now a lisp-on-loko form, not a host primitive call.
  `((host-primitive …))` inside *that* lisp-on-loko form is the actual
  base-loko escape. Two `InlineHost` boundaries, one per level, each
  checked at its own capability boundary.
- **The grammars truly stack.** `smalltalk-on-lisp` extends
  `lisp-on-loko`'s grammar; `lisp-on-loko` extends `base-loko`'s. An
  effective-rule lookup for a top-level Smalltalk rule may delegate
  through Lisp rules to Loko rules, visible in
  `EffectiveGrammarRule.selected_rule_grammar`. Note: today's shipped
  `derived_effective_rules` only handles one level of inheritance —
  walking a multi-level chain is implementation work this sketch
  presupposes but does not yet specify.

Sketch:

```loko
// grammar: base-loko

// host primitives lisp-on-loko will be allowed to call
define function host-cons(head, tail) ... end
define function host-car(pair) ... end
define function host-cdr(pair) ... end
define function host-eval(form) ... end  // structural; not arbitrary host eval

let lisp-grammar =
  make-grammar(
    name: #lisp-on-loko,
    extends: grammar:base-loko,
    direct-rules: [
      rule(name: #sexpr, ...),
      rule(name: #atom, ...),
      // ...
    ]);

let lisp-env =
  make-language-environment(
    name: #lisp-on-loko,
    parser: lisp-grammar,
    parent: language-environment:base-loko,
    capabilities: [
      call-primitive(#host-cons),
      call-primitive(#host-car),
      call-primitive(#host-cdr),
      call-primitive(#host-eval),
    ]);

set-parser(lisp-env.parser);

// from here on, the file is Lisp.
// the inner environment is constructed *in Lisp*:

(define smalltalk-grammar
  (make-grammar
    :name 'smalltalk-on-lisp
    :extends grammar:lisp-on-loko
    :direct-rules (list
      (rule :name 'st-method ...)
      ; ...
      )))

(define smalltalk-env
  (make-language-environment
    :name 'smalltalk-on-lisp
    :parser smalltalk-grammar
    :parent language-environment:lisp-on-loko
    :capabilities (list
      ; smalltalk-on-lisp is granted Lisp primitives, not Loko ones
      (call-primitive 'cons-form)
      (call-primitive 'car-form)
      ; ...
      )))

(set-parser (smalltalk-env :parser))

// from here on, the file is Smalltalk.
// inline-host inside a method body is now Lisp:

Object print  { (host-eval (list 'print 'self)) }
Object size   { (host-string-length self) }   // denied!
                                              // smalltalk-on-lisp does
                                              // not have CallPrimitive
                                              // for host-string-length;
                                              // only Lisp has that.
```

The denied case is the interesting one. `smalltalk-on-lisp` cannot
directly call a Loko primitive because Loko didn't grant it that
capability — only Lisp did. To reach a Loko primitive from Smalltalk,
the program would have to define a Lisp function that calls the Loko
primitive, then invoke *that* from Smalltalk. The capability chain is
load-bearing.

This is what makes matryoshka stacking interesting rather than
decorative. Each layer has its own authority surface; capability flow
is explicit; the environment stack is the unit of trust.

**The two-deep example shows the mechanism. The three-deep example
shows why the mechanism is the right shape.**

## Open Questions

- Should `make-grammar` take rule expressions as source data (faithful
  to the open object model literature, where everything is data) or
  as a builder-style API? Source data is faithful but requires Loko
  literal-list support; builder-style is closer to existing Loko
  idioms.
- Should `set-parser` activate from the next form to end-of-file
  (faithful to the open object model shape) or until a matching
  `restore-parser`? End-of-file is faithful but harder to compose with
  multiple language switches in one file.
- Is `InlineHost` worth doing as a Slice A side-step (it's small and
  capability-gate-shaped), or does it stay reserved for Slice C?
- Does the `renderer` slot operate on semantic IR (cleaner but loses
  surface-level information like grouping and ordering), AST
  (preserves more surface), or both at different fidelities? The
  staged-grammar materialize path uses AST today; sem-level rendering
  would be a strict superset.
- Should an environment's renderer be allowed to call into its
  *parent* environment's renderer when it can't represent a form
  (matryoshka fallback above), or should that be an explicit
  caller-side decision? Matryoshka fallback is faithful to the
  stacking metaphor but obscures where rendering actually happened.
  An explicit caller-side decision keeps the boundary visible but
  makes simple uses verbose.
- How are capability grants *checked* at environment construction
  time? The outer environment passes a list to
  `make-language-environment` — but what stops Loko code from
  fabricating capabilities the outer environment doesn't possess? A
  reasonable answer is "the construction primitive consults the
  current session's environment and rejects grants exceeding it" but
  the mechanism deserves its own design note.
