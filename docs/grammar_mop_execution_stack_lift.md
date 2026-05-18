# Lifting the Execution Stack Into the Discipline

A companion to `docs/grammar_mop_environment_stack_sketch.md` that
extends the calm/boring/holdable framing to the *back half* of the
substrate: lowered IR, the execution-tape adapter, query
invalidation, and the runtime. Where the grammar sketch addresses
the front half (text → frontend forms → AST), this note examines
the back half (sem → lower → tape → run) and asks the same
question: which mechanisms are calm and well-shaped today, which
ones bifurcate or surprise, and where do the natural folds lie.

A Bruce-stated longer-term goal is a Cranelift-backed JIT for
`execution_tape`. This sketch positions today's tape adapter, the
invalidation shell, and the runtime layout against that direction,
and identifies where holding the discipline today preserves the
JIT option without committing to it.

This is exploratory, not a slice plan.

## What's Shipped, And Where It's Calm

Four subsystems share the back half:

- **`lower.rs`** owns the lowered executable IR. `Module` →
  `Function` → `Instr` is a register-allocated, label-based linear
  IR with explicit instructions for constants, arithmetic, calls,
  branches, host calls, and slot access.
- **`tape.rs`** adapts lowered IR to the external `execution_tape`
  crate. `TapeModule { program: VerifiedProgram, runtime:
  RuntimeLayout, functions: Vec<FuncId>, main: Option<FuncId> }`
  is the artifact. Emission goes through
  `execution_tape::asm::ProgramBuilder`; the result is verified
  before it's returned.
- **`execution_tape`** is the external bytecode/verifier substrate
  (a separate workspace Bruce maintains alongside
  `execution_graph`, `execution_tape_codegen`,
  `execution_tape_conformance`, etc.). Interloko consumes it as a
  crate dependency. Today it's interpreted; the Cranelift-JIT
  direction lives there, not in Interloko.
- **`incremental.rs`** owns the query/invalidation graph.
  `QueryArtifact` is a closed enum (Source → EnvironmentResolution
  → GrammarStack → GrammarParse → Parse → AST → Bind →
  Diagnostics → MethodLookup → MethodLowering → MethodTape →
  GenericDispatcher → LoweredModule → TapeProgram → RuntimeResult).
  Each artifact has a stable `ArtifactKey`; dependencies form an
  explicit edge list.

Each subsystem is calm in roughly the same shape the grammar MOP
is calm:

- **Stable identity throughout.** `FunctionId`, `FuncId`,
  `ArtifactKey`, `DefinitionId`, `SourceFileId` — every artifact
  the back half produces has a stable id that survives trivia
  edits. The invalidation shell uses these as cache keys.
- **Read-only artifacts.** `TapeModule.program` is a
  `VerifiedProgram` — once it exists, it doesn't mutate. New
  versions are new artifacts.
- **Closed enums where the surface is small.** `Instr`,
  `QueryArtifact`, `TapeError`. Each variant is exhaustive,
  inspectable, and tagged with a stable code or kind.
- **Explicit dependency tracking.** `ArtifactEdge` makes the
  pipeline dependency graph an inspectable data structure, not
  ad-hoc method calls.
- **Boundary respected.** `tape.rs`'s module doc-comment is
  precise: "This module owns only bytecode emission for
  already-lowered Interloko functions." Generic dispatch, object
  construction, slot reads, and slot writes arrive as lowered
  instructions and are encoded as ordinary calls, branches,
  constants, and host calls. There are no Interloko-specific
  opcodes in tape.

This is the substrate behaving the way the discipline asks for.
Where it doesn't yet — and where the JIT goal exposes pressure —
is interesting.

## Where The Surface Bifurcates Or Surprises

### Two Execution Paths Are Latent Today

The current pipeline runs lowered IR through tape interpretation.
A Cranelift JIT would add a second path: lowered IR through
machine code. Three honest framings of what that means:

- **Tape stays the canonical IR; JIT is a tape-to-native
  translator.** `execution_tape_codegen` is positioned to be this.
  Interloko emits tape; tape gets executed either interpretively
  or via JIT; the interpretation vs JIT decision is invisible to
  Interloko. **This is the calm framing.** One IR, two
  implementations, transparent switching.
- **Tape and native are siblings.** Interloko emits tape *or*
  native depending on context (debug vs production, cold vs hot,
  etc.). The decision lives in Interloko or in the caller, not
  in tape. **This is the bifurcating framing.** Two paths through
  the substrate, two sets of failure modes, two artifact kinds in
  the invalidation graph.
- **Native goes through tape's verifier.** The JIT consumes
  verified tape, not lowered Interloko IR directly. **This is the
  boring framing**, because it adds no new verifier surface — the
  JIT inherits tape's correctness contract.

The first and third framings collapse to the same calm
mechanism: tape is the verified canonical, and execution mode is
a deployment concern. The middle framing is the failure mode the
discipline argues against.

The current code is consistent with the calm/boring framing.
`TapeModule.program: VerifiedProgram` is already the JIT's input
shape (whenever JIT lands). Nothing in Interloko today commits to
the bifurcating framing. **Holding the discipline here means
resisting any new code path that emits IR-other-than-tape.**

### Lowered IR Is Already The Pinch Point

`lower::Instr` is the substrate's most chunk-heavy interface. New
language features tend to add variants; new optimizations tend to
add variants; new dispatch shapes tend to add variants. The
shipped enum has ~30+ variants and is the natural place where
"calm" pressure mounts.

The discipline test for any new `Instr` variant: does it fold
into an existing variant with a parameter, or does it add a
distinct mechanism? Examples from the existing variant set:

- `ConstI64`, `ConstBool`, `ConstU64` — three variants for three
  primitive types. Could be one `Const { dst, value:
  ConstValue }` with a tagged value enum. Today's shape costs
  three chunks; the folded shape costs two (one `Const` and one
  `ConstValue`) but with each `ConstValue` variant carrying
  meaning. Net-zero in this case; the trade-off is whether
  readers want to scan instruction variants or value variants.
- `StringLiteral`, `SymbolLiteral` — two variants both
  constructing host objects of a specific class. Could be one
  `HostObjectLiteral { dst, kind: ObjectLiteralKind }`. Same
  trade-off.

These aren't urgent. The point is that `Instr` is where the
discipline gets a daily workout. The Cranelift JIT direction
will add pressure on this enum (JIT-friendly instruction shapes
may differ from interpretation-friendly ones); the boring
framing — tape as canonical, JIT as backend — protects
`lower::Instr` from JIT-shaped intrusion.

### Invalidation As The Substrate's MOP

`QueryArtifact` is closer in spirit to the grammar MOP than its
name suggests. Each variant is a record of "what kind of work
exists in the compiler"; the edge list is "how work depends on
other work." This is metaobject-protocol-shaped: the artifact
graph is a value the compiler can describe, not implicit state.

The grammar MOP work in the sketch proposes lifting grammar
values into source-constructable shape. The analogous question
for invalidation: **should the artifact graph itself be a value
source can inspect, and (later) extend?**

Today: no. `QueryArtifact` is closed. A new artifact kind
requires a Rust patch. Compare against the grammar registry's
trajectory — closed enum (today) → registry (already shipped) →
source-constructable values (proposed). The artifact graph would
trace the same arc:

1. **Today**: closed `QueryArtifact` enum.
2. **Near-term calm**: project the artifact graph as MOP records
   the workbench can inspect (likely a small piece of work; the
   data is already there).
3. **Longer-arc fold**: source-side artifact kinds, so a Loko
   library that introduces a new pipeline phase (a custom
   optimizer, a static analyzer, a profile-guided pass) gets
   invalidation for free, by registering an artifact kind with
   its dependencies.

The middle step is the calm slice. It mirrors the read-only MOP
projection that started the grammar work. The longer-arc fold is
where the discipline's "fold subsystems into shared mechanism"
property pays off most: a pipeline phase, a Cranelift codegen
artifact, a profile-guided recompile, a JIT cache invalidation
— all become artifact kinds in the same graph, with the same
invalidation semantics.

### Runtime Layout Lives In Two Places

`RuntimeLayout` (from `interloko_runtime`) carries host class
shapes, slot offsets, and dispatch tables. `TapeModule` carries
the verified program plus a `RuntimeLayout`. These travel
together at the tape boundary but are produced separately:
`sem.rs` decides class/slot shape, `interloko_runtime` decides
the runtime layout, `tape.rs` packages them with the program.

This is fine today. It becomes interesting under JIT: a JIT
needs the runtime layout to emit machine code for slot access,
method dispatch, and host-call ABI. If the JIT lives in
`execution_tape_codegen` (the natural place), it consumes
`VerifiedProgram` *and* `RuntimeLayout`. Either:

- `execution_tape` learns about `RuntimeLayout` (couples it to
  Interloko-shaped layouts), or
- `RuntimeLayout` becomes generic enough that other languages
  using `execution_tape` describe their own (decouples it), or
- the JIT is parameterized on a layout trait (decouples without
  generality demands).

The third is the calm framing. It keeps `execution_tape` boring
(it doesn't know about object models), keeps `interloko_runtime`
boring (it provides a layout, not a JIT), and puts the coupling
behind a small trait surface in `execution_tape_codegen`.

This is Bruce's call, not Interloko's. The Interloko side just
needs to *not* commit to a `RuntimeLayout` shape that depends on
JIT-specific concerns.

## What The Discipline Asks Of The Back Half

Three concrete asks, in increasing scope:

### Calm Ask: Project the Artifact Graph

Add EOP projection for the artifact graph the way the grammar
MOP is projected. `inspect artifact-graph:session`,
`show-artifact-dependencies`, `show-artifact-invalidation`.
Read-only, no source-level extension yet. Small slice; same
shape as the grammar MOP's slice 1.

This is the natural follow-up to the timing-metrics work
(`5dbc6f6`, `6ddf3a9`, `59af4ef`) that already attaches duration
and work counts to artifacts. The metrics ship; what's missing
is the MOP-shaped projection of the graph itself.

### Boring Ask: Tape As Canonical For All Execution Modes

Hold the line that `TapeModule.program: VerifiedProgram` is the
canonical execution artifact. The JIT (when it lands) consumes
verified tape, not lowered Interloko IR. The interpreter
consumes verified tape. Future modes (debug stepping, time-
travel debugging, replay) all consume verified tape. **Resist
the temptation to emit a different IR shape for a "better"
target.**

The cost of holding this line: occasional inefficiency at the
edges (tape may not be the most JIT-friendly shape; tape may not
be the most debugger-friendly shape). The benefit: one IR, one
verifier, one set of failure modes. Three subsystems instead of
nine.

### Holdable Ask: Pipeline Phases As First-Class Records

The longer-arc fold: make pipeline phases — including new ones —
construct themselves through the same machinery the grammar MOP
will eventually expose. A pipeline phase is:

- A function from one artifact kind to another.
- An entry in the invalidation graph.
- A set of capability requirements (memory, file system, network,
  CPU time).
- A diagnostic shape it can emit.

If `<pipeline-phase>` were a source-constructable record, then a
Loko library shipping a custom optimizer, analyzer, or transform
would:

- declare its input and output `QueryArtifact` kinds;
- register its dependency edges;
- declare its capability needs;
- inherit invalidation, caching, and projection for free.

This is the same fold the grammar sketch proposes for grammars,
applied to compiler phases. It's the place the back-half work
*meets* the front-half work: both are special cases of "things
source can declare through MOP records, get inspection and
invalidation for free, and compose with other things of the same
kind."

The slice for this is much later than the grammar work, and may
never need to happen — but the discipline says: **don't foreclose
it**. Specifically, don't encode pipeline phases so deeply into
Rust trait hierarchies that lifting them later requires breaking
changes.

## What This Means For The JIT Direction

The Cranelift-JIT goal is consistent with the discipline if:

1. **The JIT consumes verified tape**, not lowered Interloko IR.
   This keeps tape as the canonical, keeps Interloko's pipeline
   unchanged, and puts the codegen concern in the right
   workspace (`execution_tape_codegen`).
2. **The JIT shares the invalidation graph.** A `JitCompiled`
   artifact kind, dependent on `TapeProgram`, invalidated by the
   same edges. The JIT's recompilation triggers are the same as
   the interpreter's cache invalidations.
3. **Runtime layout coupling stays behind a small trait.**
   `execution_tape_codegen` doesn't import
   `interloko_runtime::RuntimeLayout`; it takes a `LayoutPolicy`
   trait that Interloko implements. Other languages using
   `execution_tape` provide their own.
4. **The JIT is opt-in, not load-bearing.** Interpretation
   remains the default. JIT is a performance lever, not a
   correctness path. This keeps tape's verifier as the
   correctness gate and JIT as a transparent optimization.

None of this is novel. It's the disciplined version of every
existing tape-plus-JIT story. The point of writing it down is
that doing it the *other* way — JIT-direct from lowered IR, or
JIT-aware runtime layouts in Interloko — would cost the
discipline. The JIT could land either way; the calm/boring/
holdable framing strongly prefers the first.

## Concrete Slices The Back Half Could Take

In order of cost and scope:

1. **Artifact-graph MOP projection.** Small. Mirrors the grammar
   MOP's read-only slice. Surfaces the artifact graph as
   inspectable records. Likely under 500 lines net.
2. **Tape-as-canonical assertion in the design docs.** Zero
   lines of code. Just write down the invariant: nothing emits
   IR-other-than-tape; no execution mode bypasses verification.
   Makes the discipline reviewable.
3. **Capability shape for artifact kinds.** Each
   `QueryArtifact` variant carries a (currently inert) capability
   set: memory budget, file-system access, network access, host
   primitive grants. Tiny additions, big optionality. Mirrors the
   grammar capability story.
4. **Pipeline phase records as MOP values.** The longer-arc
   fold. Big slice. Should not land until the grammar MOP value
   model has settled (cai-gu31 and its successors).

The first three together cost much less than the grammar work
this branch is otherwise about, and would extend the discipline
across the full pipeline rather than just the front half.

## What This Note Doesn't Claim

- It doesn't propose specific tickets. The slices above are
  candidates, not commitments.
- It doesn't commit Bruce to any direction. The
  `execution_tape_codegen` Cranelift work is in his workspace,
  on his timeline. This note positions Interloko-side choices
  against that direction without dictating it.
- It doesn't claim the back-half work is as urgent as the
  front-half grammar work. The grammar work has shipping
  momentum and open tickets; this is groundwork for a later
  cycle.
- It doesn't claim the JIT will happen. Bruce-stated goal,
  publicly noted, not on a deadline.

What it *does* claim: **the discipline that motivates the
grammar MOP work applies symmetrically to the back half**, and
the same calm/boring/holdable framing produces useful invariants
for choices that have to be made (or not made) as the JIT
direction firms up.
