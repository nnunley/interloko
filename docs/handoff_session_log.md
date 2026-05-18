# Session Log: Drafting the Source-First Environments Handoff

A record of the conversational arc that produced
`docs/handoff_source_first_environments.md` and the supporting working
docs on the `spike/environment-stack-bootstrap` branch. Kept as a
companion to the handoff for two reasons: (1) so the reasoning behind
choices is recoverable later, and (2) so the failure modes the session
ran into are visible to anyone who continues this work.

The session was conducted between Norman and Claude (Opus 4.7, 1M
context). Norman supplied the design intent and made every load-bearing
decision; Claude drafted, researched, dispatched subagents, and
iterated on prose. The dialogue produced more material than survives in
the final handoff; this log preserves the trail.

## Starting context

The branch began when Norman noticed upstream had updated docs to
reflect a project rename (`cairn` → `interloko` at the project level,
`.cairn` → `.loko` for source files), pulled in nine commits including
the grammar frontend slice-closing commit (`b4f5133`), and began
sketching what should come next.

Bruce Mitchener had executed the grammar frontend slice from a plan
Norman authored, closed it with five deferred tickets in `.tickets/`,
and shipped a design note at `docs/grammar_mop.md`. The shipped note
preserved a "this slice explicitly does not own ... OMeta/Ohm
compatibility" line from Norman's original plan — slice-1 scoping
language that read in isolation as a permanent prohibition. The
misreading mattered later.

## What the session set out to do

The initial question was design-direction: what does the next slice of
grammar MOP work look like, given that Bruce closed the previous slice
with design-note gates? The answer that emerged over the session: lift
the grammar value model from "host-projected, source-inspectable" to
"source-constructable, going through the same projection path." Same
records, same EOP surface, new construction primitives.

Norman's deeper goal — surfaced as the session progressed — was for
Interloko to host an OMeta-equivalent meta-circular grammar engine in
the VPRI FONC tradition. Not for its own sake; because that's the
mechanism by which the substrate stays small enough for one mind to
hold while growing in capability. The line-count or token-count metric
is a proxy; the discipline is **holdability**.

## The arc, in episodes

### Episode 1 — Sketch and matryoshka framing

Initial sketches positioned "matryoshka stacking" of language
environments as the organizing idea: a Smalltalk-on-Loko stack, with
the inner environment nested inside the outer one's authority. Worked
example based on the Maru `test-pepsi.l` Smalltalk-on-Lisp bootstrap.

The first sketch and a bootstrap-replication note landed. PAR review
found factual errors throughout: wrong record shapes, wrong field
names, references to local filesystem paths that wouldn't survive
being read by Bruce.

### Episode 2 — Pivot away from "grammars aren't values"

Norman corrected a framing error: the shipped grammar MOP already
exposes grammars as values (with stable ids, EOP projection,
inspection affordances). The gap isn't that grammars aren't values —
it's that source can't *construct, name, or operate on* those values.
The registry isn't a "switchboard problem"; it's a sensible lookup
over already-valid values. The problem is that the lookup is the only
path to use them.

This was the right reframing. The sketch shifted from "make grammars
values" to "complete the operational vocabulary on values that already
exist."

### Episode 3 — FONC anchoring, then unanchoring

The session anchored the work to two destinations: OMeta-equivalent
capability (parsing any stream, rule inheritance, structural actions,
same-image bootstrap) and the VPRI FONC line discipline (substrate
under some target size, growth in subsystems amortized through shared
mechanism).

PAR review pushed back hard. The line-count target was unfalsifiable
as stated; OMeta-equivalence as a goal contradicted what looked like
an upstream non-goal in `docs/grammar_mop.md`. Norman corrected the
OMeta reading: the disclaimer in the shipped doc was slice-scoping
from his original plan, not permanent prohibition. The FONC target got
reframed as "trajectory not budget" — approaching the discipline from
above, expecting net-positive lines for several slices before the
shedding starts.

### Episode 4 — Calm, boring, holdable

Norman introduced a sharper test than line count: the substrate should
fit in one working memory — a person's or a model's — with enough room
left over to think about a new problem. Token count became the
falsifiable proxy.

This framing landed and held. Calm/boring/holdable as three projections
of one property — few, well-named, predictable, stable mechanisms —
became the front-door discipline. OMeta and STEPS receded to "existence
proofs" rather than co-anchors.

The framing also connected to Bruce's own pattern: tightly-scoped
commits, sharp boundaries between what a layer owns and what it
doesn't, refusal of scope creep. The calm/boring/holdable framing is a
generalization of what Bruce already does, not a departure.

### Episode 5 — Research delegation

Norman directed three parallel subagent research tasks: an honest
Smalltalk-on-Loko worked example grounded against shipped types; the
three-deep Smalltalk-on-Maru-Lisp-on-Loko stack; and the back-half lift
(execution_tape, the artifact DAG, the JIT direction).

The research produced useful findings. The back-half research caught
that `execution_tape_codegen` is a build-time opcode-table generator,
not a Cranelift-JIT translator — a misrepresentation in an earlier
draft. The Smalltalk-on-Loko research identified `FrontendForm::Function`
as zero-arg today and surfaced the substrate gap that Smalltalk methods
expose. The three-deep research surfaced that capability grants need
explicit environment scoping for the trust chain to be tractable.

The research also identified open mechanism questions that the
slice-design note would need to commit on: activation scope of
`set-parser`, authoritative form of rule expressions, override
semantics for source-constructed grammars colliding with host-registered
ones.

### Episode 6 — DAG model

Norman proposed the phase model for `set-parser`: parent grammars
compile as upstream nodes in the artifact DAG; child grammars compile
as downstream nodes; siblings can be pulled in as additional upstream
deps; no cycles. The interleaved usage is shifting compiles as we go,
not interleaved read-eval. Parents cannot depend on child output;
acyclicity is structural, not policy.

This collapsed the previous three-option indecision (interleaved read-
eval / compile-time directive / staged pre-pass) into one clean model
that fits today's artifact graph by extension rather than by
reorganization.

### Episode 7 — Handoff doc

Norman directed the deliverable should be a single handoff for Bruce,
not a sprawl of tickets and sketches. Grounded in shipped code with
file-path citations only — no cross-references to the scratch tickets
generated on this branch. Quiet OMeta reframing rather than
adversarial confrontation. Constraint-marking via three named
subsections per slice ("In this slice / Reserved for later slices /
Open questions") rather than `lifetime:` tags.

Draft landed. Strunk copyedit pass cleaned up the prose. PAR review
caught the substrate citation errors that the rest of this log
discusses.

### Episode 8 — Honest realignment

PAR review of the handoff found a substantial set of factual errors —
wrong field names, wrong line counts, wrong file paths, hidden
assumptions (sub-file artifact splitting, compile-time evaluation of
`let` for `set-parser` to work), invented runtime conventions, slot
shapes claimed as already-present that don't ship.

The errors weren't isolated. They were variants of one shape: the
draft kept compressing design intent into "this slice will…" mechanism
prose without truly knowing what implementing that mechanism would
mean. Each PAR round caught a new family of the same problem rather
than converging on a clean draft.

Norman named the root cause directly: delegating writing for a doc
this load-bearing has limits, and we'd hit them. The substrate
knowledge required to write the slice specification correctly is the
same substrate knowledge required to design it — and that's Norman's,
not Claude's. Where delegation helps is the mechanical work (counting
variants, finding wrong citations, walking DAGs) and the adversarial
work (PAR review catches real things). Where it doesn't help is the
part where writing *is* the thinking.

The session ended with the suggestion that the handoff should shrink
to intent-plus-question, that the worked examples and rewrites-and-
streams material should stay on the branch as scratch notes available
on request, and that the actual slice design note should be drafted by
Norman rather than synthesized by Claude.

## What the session produced

On the branch `spike/environment-stack-bootstrap`:

- `docs/handoff_source_first_environments.md` — the 578-line handoff
  draft. Has factual errors flagged by PAR review (see below). Not
  ready to send.
- `docs/grammar_mop_plan.md` — the longer slice plan that fed the
  handoff. Useful as background.
- `docs/grammar_mop_environment_stack_sketch.md` — the matryoshka
  sketch and worked-example exploration. Carries earlier rounds of
  prose that the handoff was supposed to consolidate.
- `docs/grammar_mop_bootstrap_replication.md` — Smalltalk-on-Loko gap
  analysis from the bootstrap-replication exercise.
- `docs/grammar_mop_rewrites_and_streams.md` — the stream-shape note,
  arguing for `stream-type` slot and structured rule expressions.
- `docs/grammar_mop_execution_stack_lift.md` — back-half lift sketch.
  Has its own factual errors (notably misrepresenting
  `execution_tape_codegen`) that the corrected research surfaced.
- `.tickets/cai-gu31.md`, `cai-gnox.md`, `cai-7h1n.md`, `cai-8ii0.md` —
  scratch tickets generated by `tk` during the session. Linked into
  Bruce's existing tickets but not authoritative.

Memory entries updated:

- `~/.claude/projects/-Users-ndn-development-cairn/memory/project_grammar_mop_direction.md`
- `~/.claude/projects/-Users-ndn-development-cairn/memory/project_grammar_mop_tickets.md`

## Open PAR findings against the handoff

These are the load-bearing items from the final PAR review against
`docs/handoff_source_first_environments.md`. They are not resolved.

**Factual:**

- The `find crates -name '*.rs' | wc -l` command in the holdability
  section counts files (returns 16), not lines. The 30,000 figure is
  the actual line count but the cited command produces something
  different.
- The relative path `../../../execution/` from `cairn/docs/` resolves
  to `/Users/ndn/execution/`, which doesn't exist. The correct
  relative path is `../../execution/`.
- `LanguageEnvironment` is described as gaining a `renderer` slot
  alongside existing `expander` and `evaluator` slots. The shipped
  record has none of these — the slice adds three slots, not one.
- `FrontendFunction` is described as carrying `name, body,
  source_span`. Shipped fields are `name, body` only; `source_span`
  is on the outer `FrontendForm`.
- `FrontendExpression::LokoText`'s field is named `source_span`, not
  `span` as the doc says.
- The doc cites `materialize_frontend_expression` at
  `grammar_frontend.rs:1171` as the re-parse site for `LokoText`. The
  function at that line only pushes text to a buffer. Actual re-parsing
  is in `ast.rs:2011-2031`.
- `parse_region` signature omits the load-bearing `source_offset`
  parameter.

**Structural:**

- The DAG model claims source files split into multiple artifact-graph
  nodes. The shipped `QueryArtifact::for_module` keys artifacts by
  `SourceFileId`; sub-file-level artifact identity doesn't exist
  today. The slice's core mechanism is unspecified.
- `set-parser` is used with the value `smalltalk-env.parser` — a slot
  read on a `let`-bound value built by a primitive call. For this to
  resolve at compile time, the compiler must compile-time-evaluate
  `let`, primitive calls, and slot access. Not listed as a
  presupposition.
- The worked example's `top-expr` lowering cites a "runtime convention"
  that calls all generated-name functions in order at program start.
  No such convention exists in shipped code; tape runs one `main`.
- The example associates Smalltalk methods with classes through
  parsing, but `FrontendForm::Class` has no methods field and the doc
  doesn't say where in the frontend-form taxonomy the binding lives.
- Capabilities are described as attaching to staged adapters in
  "where we are," then attached to environments in the worked example.
  The substrate-shape change is neither in "In this slice" nor in
  "Reserved for later slices."

**Internal contradictions:**

- The renderer slot is described as both "populated by host defaults
  in this slice" and "the next [slice] reserves them as host
  defaults" — contradicting itself within the same section.
- `<grammar>` is framed as a "new EOP value" that becomes callable
  from source. The `<grammar>` meta-class already exists at
  `session.rs:5246`; what's new is source-side construction, not the
  meta-class.

## What I'd suggest happens next

These are suggestions, not prescriptions:

- **Shrink the handoff to intent-plus-question.** Roughly 400 words
  rather than 6,000. State the calm/boring/holdable framing, the
  source-first direction, the DAG model in one paragraph, and ask
  Bruce whether the direction makes sense before writing a design
  note. This restores authorship to Norman and lets Bruce react at
  the right level.
- **Leave the worked examples and analyses as scratch.** They have
  their own factual issues, but those are notes-to-self issues with
  much lower stakes. They're available if Bruce asks "what would
  Smalltalk-on-Loko actually look like under that direction?" or
  "how does the back half fit?"
- **Drop the scratch tickets or keep them as planning notes.** They
  shouldn't be in any artifact Bruce sees as authoritative; their
  function was to organize Claude's thinking during the session.
- **Have Norman draft the actual slice design note.** When the time
  comes. The substrate knowledge required to write that note
  correctly is the same substrate knowledge required to design the
  slice. Claude can fact-check, copyedit, and adversarially review;
  Claude shouldn't draft.

## Notes for future sessions

For anyone — Norman, Bruce, or another assistant — picking up this
work later:

- **The factual errors in this branch's docs aren't random.** They
  cluster on a single shape: the assistant compressing design intent
  into mechanism prose without truly knowing what implementing the
  mechanism would mean. Watch for that compression in future drafts;
  refuse to let it pass.
- **PAR review pairs caught real things.** When subagent quota is
  available, dispatching two parallel reviewers per evaluative gate
  is worth the cost. Single reviewer is meaningfully weaker.
- **The OMeta non-goal in `docs/grammar_mop.md:14-16` is
  slice-scoping language**, not permanent prohibition. Treat it
  accordingly when revisiting.
- **Bruce's authored work follows a tight discipline.** Sharp
  boundaries, scoped commits, refusal of scope creep, deferred work
  ticketed explicitly. Design proposals that don't carry the same
  discipline will read as scope creep even when they aren't.
- **Holdability is a defensible discipline if treated as
  trajectory.** As a budget it isn't. The line "approaching the
  discipline from above, not from greenfield" was important when it
  landed; preserve it.
- **The DAG model with one-way parent-to-child dependency is
  Norman's design move.** It collapses three competing phase-model
  options into one that fits the shipped artifact graph by
  extension. Worth preserving as the framing.
