# Bootstrap Replication: Mapping a Smalltalk-on-Lisp Example onto Today's Interloko

A working note documenting the scope of replicating a Maru example
program that bootstraps a Smalltalk-like language on top of Maru's
s-expression core, given only the surfaces that ship today in
Interloko. Pairs with
`docs/grammar_mop_environment_stack_sketch.md`.

(Maru is Ian Piumarta's small Lisp/Scheme dialect; the example
program studied here is the kind of file used in the COLA/STEPS
demonstrations — a single source file that defines host helpers,
evaluates a grammar literal, then continues parsing under that
new grammar.)

This is the result of the "try the parts that work today" exploration
on `spike/environment-stack-bootstrap`. The conclusion is that *the
shape of the bootstrap is not expressible in today's Interloko* — but
not because the staged-region machinery is weak. It's because the
critical move in the Maru bootstrap is a *source-level language
switch driven by source-constructed values*, which by definition
requires Slice A of the plan.

## What the Bootstrap Example Actually Does

The example program does five things in one file, in this order:

1. **Pre-grammar host code (Maru s-expr).** Defines `<block>` and helper
   structures, `define-message`, `define-class`, the `%pepsi-classes`
   array.
2. **Grammar literal.** Evaluates `{ … }` — a literal that builds a
   `<grammar>` value at evaluation time — and the resulting grammar
   becomes the file's parser.
3. **Smalltalk program body.** Parsed by the grammar from step 2.
   Class declarations (`Pepsi : Object ()`), methods
   (`Object print [ … ]` and `Object print { … }`), top-level
   expressions (`Pepsi statistics.`).
4. **Inline host escape.** `{ … }` inside a method body is an
   s-expression dropped into the method body at definition time. Maru
   evaluates the method by `eval`-ing those s-expressions later.
5. **Same-image execution.** No build step; `(eval e)` inside the
   grammar action runs every definition immediately.

The structurally interesting move is **step 2**. The grammar is *built
by Maru source code* — it's not a registered adapter. The file
*becomes* a Smalltalk file by virtue of source-level computation, not
because a directive said so.

## What Today's Interloko Has

Three relevant surfaces ship:

1. **`// grammar: <name>`** — selects a whole-file language environment
   from `GrammarFrontendRegistry`. Available environments today:
   `base-loko`, `derived-host`.
2. **`// grammar-activate: <name>`** plus
   `// staged-loko: <name>` … `// end-staged-loko`** — opens a region
   parsed by a registered staged adapter. Available adapters today:
   `calculator`, `records`.
3. **`StagedGrammarAdapter` trait** — the Rust interface that
   `CalculatorStagedGrammar` and `RecordsStagedGrammar` implement. To
   add a "smalltalk" adapter you would write a third such impl in
   `crates/interloko_compiler/src/grammar_frontend.rs`, register it in
   `BUILTIN_STAGED_GRAMMAR_ADAPTERS`, and update the registry
   `staged_adapter` lookup.

Both directives are **workbench-level**: they appear as `//` comments,
not as Loko expressions. No source-level value handles the active
grammar.

## Mapping the Five Steps

| Maru step | Today's Interloko | Status |
|---|---|---|
| 1. Pre-grammar host code | Ordinary Loko definitions before any directive | **Works** |
| 2. Build grammar from source | Source has no `make-grammar` primitive; only the compiler constructs the grammar records the MOP already projects | **Blocked on Slice A** (`cai-gu31`) |
| 3. Smalltalk body | Could work via a `// grammar-activate: smalltalk` directive *if* a `SmalltalkStagedGrammar` Rust adapter existed | **Partially expressible** (with a Rust adapter) |
| 4. Inline host escape | `FrontendExpression::LokoText` exists, but the base parser doesn't recognize host-primitive calls; a structural `InlineHost` variant doesn't ship | **Blocked on `cai-8ii0`** |
| 5. Same-image execution | Today's session pipeline compiles and runs in one process; this works | **Works** |

The honest picture: **steps 1 and 5 are free; step 3 is mechanical but
requires a real Smalltalk adapter (a Rust patch) for which we have no
appetite; steps 2 and 4 are the load-bearing ones and both are
blocked.**

## What "Trying The Parts That Work Today" Looks Like

The pieces that *can* be exercised today, without writing a Smalltalk
adapter:

### Piece A: Loko Helpers Outside Any Staged Region

```loko
define class <st-block> (<object>)
  slot arity :: <integer>, required-init-keyword: arity:;
  slot body  :: <function>, required-init-keyword: body:;
end

define function st-error(message :: <string>)
  signal(message)
end
```

This is just Loko. It compiles and runs today. It would form the "host
language" layer that a future Smalltalk adapter could grant
capabilities for. No new code needed; it's a sanity check that the
outer layer of the matryoshka has expressible idioms.

### Piece B: A Staged-Calculator Mini-Demo

The existing `calculator` adapter recognizes `name = expression` lines
and emits `FrontendForm::Function` records. It's the structural
template a Smalltalk adapter would extend. Running the existing
fixture confirms the pipeline:

```sh
cargo run -p interloko_lab -- run tools/interloko_lab/fixtures/staged_calculator.loko
# → 42
```

(Verified on this branch; the existing target/debug binary returns
`143` for `staged_records.loko` and `42` for `staged_calculator.loko`.)

What this shows: the staged-adapter pipeline works. Frontend forms
lower into AST directly (commit `dafe033`). The mechanism a hypothetical
Smalltalk adapter would use is the same mechanism `calculator` uses.
**The implementation gap to a real Smalltalk-on-Loko adapter is purely
about the adapter's parser, not the framework.**

### Piece C: An Aspirational Fixture (Not Buildable)

The fixture below is what a real translation *would* look like with
Slice A, plus `cai-8ii0` for InlineHost. It cannot run today; it's
documentation for what we're aiming at:

```loko
// grammar: base-loko

define class <st-block> (<object>) ... end
define function st-error(message) ... end

// HYPOTHETICAL — requires Slice A
let smalltalk-grammar =
  make-grammar(
    name: #smalltalk-on-loko,
    extends: grammar:base-loko,
    direct-rules: [ ... ]);

let smalltalk-env =
  make-language-environment(
    name: #smalltalk-on-loko,
    parser: smalltalk-grammar,
    parent: language-environment:base-loko,
    capabilities: [
      call-primitive(#host-print),
      call-primitive(#host-string-length),
      ...
    ]);

set-parser(smalltalk-env.parser);

// from here, the file is Smalltalk
Example : Object ()
Object print { host-print self }
Object println [ self print. Example newline. self ]
```

There is no path from this fixture to a working pipeline today. Three
things are missing:

1. `make-grammar` and `make-language-environment` as Loko-callable
   primitives (`cai-gu31`).
2. `set-parser` as a session binding rebind (`cai-gnox`).
3. `FrontendExpression::InlineHost` as a structural variant the
   adapter can emit and AST lowering can capability-check (`cai-8ii0`).

A fourth, less obvious gap: the `parent: language-environment:base-loko`
link itself. `LanguageEnvironment.parent` is a field shape proposed in
the sketch but not on the shipped record. Today's `LanguageEnvironment`
has only `id`, `slug`, `name`, and `grammar_stack` — no `parent`, no
`capabilities`. The matryoshka relationship is implicit in
`grammar_stack` ordering today, which is fine for two-deep stacks but
not for the capability-flow and renderer-fallback story the sketch
wants. Capabilities ship attached to staged adapters
(`GrammarExtensionDescriptor.capabilities`), not to environments;
relocating them to the environment record is a structural change the
sketch proposes without yet acknowledging.

## A Real Slimmest-Possible Attempt

If we wanted to get *some* end-to-end Smalltalk-flavored fixture
working today, the smallest realistic path is:

1. Write a `SmalltalkStagedGrammar` Rust adapter (parallels
   `CalculatorStagedGrammar` and `RecordsStagedGrammar`). It would
   recognize a narrow subset: class definitions, method definitions
   with `[ … ]` bodies whose contents are *only* base-Loko
   expressions (no message-send sugar, no inline host).
2. Register it in `BUILTIN_STAGED_GRAMMAR_ADAPTERS`.
3. Write a fixture `tools/interloko_lab/fixtures/staged_smalltalk.loko`
   that uses `// grammar-activate: smalltalk` and contains a tiny
   class hierarchy whose method bodies are degenerate (just a literal
   return, or a single Loko function call).

This would prove: the framework can host a third adapter; staged
forms compose with ordinary Loko in the same file; the artifact graph
threads the new environment through. It would *not* prove anything
about Slice A — it's still a host-registered adapter with workbench
directives.

The decision: **this branch does not include the Smalltalk adapter
implementation.** Reasons:

- It would short-circuit the design-note gate established when the
  grammar frontend slice was closed. The slice closed in commit
  `b4f5133` with five deferred tickets (`cai-7uy0`, `cai-rh0v`,
  `cai-k6p7`, `cai-bq64`, `cai-4xsj`); each ticket's "Acceptance
  Criteria" section requires a design note before implementation
  ("A design note defines…", "A future goal can state…", "A future
  design note names…"). Landing a third Rust adapter ahead of
  `cai-k6p7`'s capability-policy design note would commit
  implementation to a capability shape the design note hasn't yet
  defined.
- The interesting move in the Maru bootstrap is not "another adapter."
  It is "the grammar is a value source built." A Rust-side Smalltalk
  adapter would *not* exercise that, and risks creating evidence that
  the registry surface is sufficient when the whole point of the
  sketch is that it is not.
- We already have two adapters (`calculator`, `records`). A third
  adapter with similar structure adds little design pressure.

What this branch *does* commit is the documentation: the design
direction, the gap analysis, the ticket links. Implementation waits
on the design notes.

## Findings That Should Inform The Design Notes

While exploring, three things became clearer that should land in the
relevant design-note tickets:

### `LanguageEnvironment.parent` Is A Missing Field

The shipped record has fields `id`, `slug`, `name`, `grammar_stack` —
no `parent` slot, no `capabilities` slot. `grammar_stack` ordering
implicitly encodes one level of nesting, but:

- It doesn't compose for three-deep stacks (Lisp-on-Loko-on-Smalltalk).
- It doesn't carry the capability-grant relationship.
- It can't drive renderer fallback (which walks parents, not stacks).

**Action:** `cai-gu31` should explicitly add `parent: Option<LanguageEnvironmentId>`
to the proposed source-constructed environment record, and the design
note should describe how `parent` and `grammar_stack` relate (the
grammar stack is *derived* from walking the parent chain and
concatenating each environment's grammar; it isn't independent state).

### Capability Grant Semantics Need Bottom-Up Authority Check

The sketch hand-waves over *who can grant what*. The "outer
environment authorizes the inner one" rule needs teeth. The natural
mechanism: `make-language-environment` consults the *currently active
session environment* and rejects any granted capability the active
environment doesn't itself possess. Loko code in `base-loko` can grant
capabilities `base-loko` has; Loko code under `lisp-on-loko` can only
grant capabilities `lisp-on-loko` has (which are a subset of
`base-loko`'s grants, by construction).

**Action:** `cai-k6p7` should specify this check explicitly. Without
it, source-constructed environments can fabricate arbitrary
capabilities and the discipline collapses.

### `FrontendExpression::InlineHost` Belongs Adjacent To `LokoText`, Not Replacing It

The sketch suggests `InlineHost` is a strict structural alternative
to `LokoText`. Reading the actual `LokoText` site
(`crates/interloko_compiler/src/grammar_frontend.rs:1171`,
`materialize_frontend_expression`) shows it's load-bearing for
function-body content that the calculator adapter just hands off to
the base parser. Replacing it wholesale would require structural
recognition of every base-Loko expression form inside staged regions
— a much bigger lift than `InlineHost` itself.

**Action:** `cai-8ii0` should clarify that `InlineHost` *augments*
`FrontendExpression` rather than replacing `LokoText`. The longer-term
"eliminate LokoText" goal stays on the deferred list but is not
prerequisite for InlineHost.

## Status For This Branch

- **Tickets filed:** `cai-gu31`, `cai-gnox`, `cai-7h1n`, `cai-8ii0`.
  Wired to Bruce's existing tickets via dependencies and symmetric
  links.
- **Documents added:** This file, plus
  `docs/grammar_mop_environment_stack_sketch.md` and
  `docs/grammar_mop_plan.md` (the latter two were drafted before this
  branch).
- **No code changes.** Implementation work is gated on the design
  notes Bruce called for.

The honest summary: the Maru bootstrap is genuinely not replicable in
today's Interloko, and trying to fake it with another Rust adapter
would obscure the design direction this branch is working to support.
The right next move is to draft the design note for `cai-gu31` (the
foundational one everything else depends on), then return to
implementation only after that note clarifies the value model.
