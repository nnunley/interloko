# Source-First Environments: Where I Think This Goes Next

Bruce — saw `cd776d6` land. The environments-as-center reframe and
the new navigation affordances (`show-grammars`, `show-direct-rules`,
`show-effective-rules`, `show-activations`) are exactly the direction
I was hoping the next moves would take. Pulling on the same thread,
here's where I think the slice after the inspection surface settles
naturally goes.

## The next step from my read of the original plan

Let source construct grammar and environment values through the same
projection path the host registry uses. `make-grammar(name, extends,
direct-rules)` and `make-language-environment(name, parser, parent?,
...)` as Loko-callable primitives. Same records, same EOP surface,
new `projection.origin: "source-constructed"` joining the three
existing values. The registry stays where you've now positioned it —
catalog plumbing — and source-constructed values sit alongside
host-registered ones.

## One phase-model commitment worth naming

The activation question for `set-parser` collapses cleanly if we
treat it as an artifact-DAG move: **a child grammar compiles as a
downstream node, with the parent grammar (and any pulled-in
siblings) as upstream dependencies.** Parents cannot depend on child
output; the DAG stays acyclic. A source file that switches grammars
mid-stream splits into multiple compilation nodes, each with its own
stable id and invalidation edges. The interleaved usage is shifting
compiles as we go — not interleaved read-eval, which would require
restructuring the pipeline.

This fits the artifact graph in `incremental.rs` by extension rather
than reorganization.

## What I'd like your read on

- Which item from the original plan you're heading toward next — the
  source-construction direction above, or something else on the
  list.
- Whether the DAG framing for `set-parser` matches the phase model
  you'd want, or whether you've been thinking about activation
  scope differently.
- Whether the slice design note is something you'd rather draft
  yourself given how much shipped substrate it touches, or whether
  I should take a first pass for you to react to.

There's a working branch (`spike/environment-stack-bootstrap`) with
deeper scratch — a Smalltalk-on-Loko worked example, a stream-shape
note, a back-half lift exploration. Available if you want to pull on
any of those threads. They're notes, not proposals.
