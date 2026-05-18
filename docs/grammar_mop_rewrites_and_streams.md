# Stream Shape, Pattern Unification, and OMeta-Equivalence

A finding from looking carefully at today's `StagedGrammarAdapter`
contract, evaluated against the chunk-folding shape named in
`docs/grammar_mop_environment_stack_sketch.md`: the contract
implicitly fixes the input stream to text, which is the load-bearing
gap between Loko's current grammar machinery and the kind of
metacircular compression OMeta and STEPS demonstrate.

This isn't a separate proposal. It's the part of the sketch that
addresses OMeta's "parse any stream" property — the property that
let STEPS share grammar machinery across a parser, an optimizer, a
tree rewriter, and a layout engine, which is what kept the FONC
line budget plausible.

The recommendation in this note is small: fold a `stream-type`
slot and structured rule expressions into the `cai-gu31` design
note. A pattern-as-value follow-up (one `<pattern>` shape used by
both grammar rules and `let`/`match` destructuring) can land
later. None of this requires new record shapes the sketch hasn't
already proposed; it requires the proposed shapes to be honest
about a question they currently punt.

## Adjacent Designs Worth Noting

Several existing systems handle stream shape explicitly. Not
arguing Interloko should match them; just noting what they reveal
about the design space.

- **OMeta** treats the input stream as a parameter. The same
  grammar machinery that recognizes characters can recognize
  already-parsed abstract syntax. The OMeta optimizer in the OMeta
  distribution is itself written as an OMeta grammar that
  destructures and rewrites OMeta AST. OMeta describes this as
  "parsing any stream." Reference: Warth, *OMeta: an
  Object-Oriented Language for Pattern Matching* (OOPSLA 2007).
- **Maru** grammar actions construct values — including AST —
  using ordinary Maru code. The grammar surface doesn't fix the
  result shape; rules produce whatever values the action returns.
  Reference: Piumarta, "Open, Reusable Object Models" (2006).
- **Pattern-as-value systems** more broadly: a single `Pattern`
  shape with context-aware compilation, where the *value* is
  universal and the *compilation strategy* is environment-dependent.
  Patterns serve grammar rules, `let` bindings, and `match`
  expressions through one syntactic surface. (This is a design
  the author is also pursuing in a separate project; it isn't
  cited as published work.)

What these have in common: **grammar rules are not intrinsically
text recognizers.** They are recognizer-plus-binder pairs that
happen to apply to a character stream by default. The "stream"
itself is a value the grammar operates over.

That isn't an argument for adopting any of those designs wholesale.
It's an observation that the question "what does this grammar
recognize?" is broader than "what character sequences match?"

## Today's Interloko Surface

The shipped `StagedGrammarAdapter` trait
(`crates/interloko_compiler/src/grammar_frontend.rs:790`) has this
shape:

```rust
pub trait StagedGrammarAdapter: Sync {
    fn adapter_name(&self) -> &'static str;
    fn grammar_name(&self) -> &'static str;
    // ...
    fn parse_region(&self, body: &str, source_offset: usize) -> StagedRegionEmission;
}
```

`parse_region` takes `&str` — raw source text. Its output,
`StagedRegionEmission`, contains `FrontendForm` records (function
and class shapes) plus diagnostics and structured data.

**The contract encodes "text input" in its signature.** A staged
adapter cannot, by its interface alone, operate on anything other
than character data:

```
text → frontend forms → AST → sem → lower → tape → runtime
^^^^^^^^^^^^^^^^^^^^^^
   staged adapters live here
```

That's a sensible choice for every adapter shipped today
(`calculator`, `records`). Both genuinely operate on text. The
question is whether `&str` should be the *contract* or just the
*current practice*. If it's the contract, then any future adapter
working on a non-text stream needs a parallel interface, parallel
registration, parallel projection — exactly the kind of bifurcation
the unified value-model design is trying to avoid.

## What "Stream Shape" Looks Like If Made Explicit

The smallest adjustment that makes the existing surface honest about
streams: a `stream-type` slot on the environment value, defaulting to
`text` for every shipped adapter.

### 1. Environments Acquire A Stream-Type Tag

The `<language-environment>` record needs to declare what kind of
stream its parser operates over. Today, it's implicitly text. Adding
a stream-type field makes the difference explicit:

```
<language-environment>(
  name,
  parser,
  expander,
  evaluator,
  renderer,
  stream-type,   // NEW: text | ast | sem | runtime-value | ...
  capabilities,
  parent?)
```

Every adapter shipped today declares `stream-type: text`. Nothing
changes for them. The slot exists so future adapters whose stream
shape differs have a place to record that without an interface
parallel to `StagedGrammarAdapter`.

### 2. Rule Patterns Can Be Structured, And Mostly Already Are

The shipped `GrammarRule` carries both `expression: String` and
`expression_data: SourceData`. The string form is a human-readable
projection; the source-data form is inert structural data, projected
through MOP today. That second field is already there, already
inspectable, already populated for every shipped rule.

What's *not* yet shipped is using `expression_data` as the
*authoritative* shape — letting source-constructed grammars supply
patterns in source-data form directly, and letting rule resolution
consume them. Today the source-data form is descriptive; the
authoritative parser remains `syntax.rs`, hand-written, with rule
expressions as documentation.

The minimal honest step for `cai-gu31`: keep both fields, but treat
`expression_data` as the constructive shape for source-constructed
rules (with `expression: String` derived for rendering). For non-
text streams, this is essential — `expression_data` is the only
field that can carry patterns over non-textual values. For text
grammars, the structured form pays off independently: rule
expressions become diffable across inheritance and tooling can
render them in the active environment's vocabulary instead of
parsing the string form back.

### 3. A Shared `<pattern>` Value Type, Used By Both Grammar Rules And `match`

This third addition isn't strictly required to make the stream story
honest, but it is *enabled* by the previous two and pays off in a
useful way: if rule patterns are structured values, they can be the
same shape as `match` and `let` destructuring patterns.

A pattern is a recognizer-plus-binder. The recognition target differs
(text vs. AST nodes vs. arbitrary Loko values), but the syntactic
shape — literals, variable bindings, alternations, sequences,
repetitions, nested constructors — is one shape, not three.

Loko's existing surface lets `let` and `match` use destructuring
patterns. Loko's grammar rules use opaque strings. Unifying these is
a real simplification, not a speculative one — there is already a
`Pattern` story being lived twice.

The matryoshka design doesn't *require* this unification, but the
record shapes proposed for `cai-gu31` make it cheap. Resisting the
unification now would mean encoding "rule expression is a string"
into the value model, which is the same kind of foreclosure as
encoding "stream is text" into the adapter trait.

## Why The Spike Wasn't Written

The branch plan said "try the parts that work today" and proposed a
constant-folder as the test case. Reading the actual
`StagedGrammarAdapter` interface clarified that a constant-folder
isn't a staged adapter at all — staged adapters operate on text
streams between parser and AST. Constant folding happens post-AST,
at a layer the adapter trait doesn't reach.

A Rust pass that walks AST and folds constants would have been
straightforward, but it would have lived entirely outside the grammar
MOP. It wouldn't be an adapter, wouldn't be in the registry, wouldn't
project through EOP — it would just be a separate compiler pass with
no relationship to the grammar surface at all.

That's the finding: **the adapter trait's `&str` signature draws a
line at the parser/AST boundary**, and anything operating past that
line lives in different infrastructure today. Not a problem to fix
in this slice; a fact worth recording before the design note for
`cai-gu31` commits the value model to mirror that same boundary.

## Implications For The In-Progress Design Notes

### `cai-gu31` (env/grammar value model)

The shape currently proposed for `<language-environment>` is text-
oriented by default. Two small extensions keep options open without
adding slice work:

- **A `stream-type` field on `<language-environment>`.** Initially
  takes only one value (`text`); the slot exists so a future
  adapter contract doesn't need parallel infrastructure.
- **Structured rule expressions on `<grammar>`.** `GrammarRule.expression`
  becomes a source-data value rather than a `String`. Even for text
  grammars this pays off — the MOP can describe rule structure
  instead of treating it as opaque.

Both are small enough to land inside Slice A. Resisting them now
encodes assumptions into the value model that future work would have
to undo.

### Possible New Ticket: `<pattern>` As A Shared Value Type

Loko already has destructuring patterns in `let` and `match`. The
proposed `<grammar-rule>` shape also has patterns. They are currently
unrelated. Unifying them — one `<pattern>` value type used in both
places, with environment-dependent compilation — is one specific
fold that pays off across more than the grammar surface.

This isn't urgent and doesn't need to land with `cai-gu31`. Worth
filing as a follow-up so the question doesn't get lost.

### Not A New Ticket Yet: Whatever Lives Past The Parser/AST Line

Anything operating on AST, sem-IR, or further is outside the grammar
MOP today. Whether it ever *should* be inside the grammar MOP is a
separate question with its own scope, prerequisites, and design
considerations. The right move for this branch is to not foreclose
the possibility while building the value model, not to design for
it.

The thing to avoid is encoding "stream is text" so deeply that
revisiting it requires breaking changes. With the two extensions
above, the value model stays agnostic.

## What This Says About The Sketch

The matryoshka sketch implicitly assumes text streams. Two small
adjustments make that assumption explicit instead of implicit:

1. **The environment record gets a `stream-type` field**, with `text`
   as the only currently-defined value.
2. **Rule expressions become structured values** rather than strings.

Neither adjustment changes what the sketch can express today. Both
are visible to a reviewer as "the design committed on this question
rather than punting it to a `String` field."

That's the goal for this branch's deliverables: defensible commitments
on the small questions, with the larger questions left genuinely
open rather than implicitly foreclosed.

## Status

This doc updates the implications for `cai-gu31` and surfaces one
potential follow-up ticket (shared `<pattern>` value). It does not
file a new ticket; the recommendation is to fold the `stream-type`
and structured-expression points into the existing `cai-gu31`
design note rather than splitting them out.

The branch's deliverables remain: the four tickets, the sketch, the
bootstrap-replication doc, and this stream-shape note.
