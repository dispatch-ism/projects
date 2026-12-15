# Index-slot registry

## Continuation with William Lake

Start from DISPATCH2's pushed `origin/26-12-15-dev-candidate` at
`ab7c2de1b56ace39136e56ac6c29fb6102fcb70e`. Use the unchanged
`26-12-05-dev-candidate` at `c6a338268` as the comparison reference.
Lake's source reference is
`origin/16-07-2026-rt-chem-merge-candidate` at `26067f318`. The branch
audit and build probe are recorded in the
[RT/chem merge hand-off](merging-RT-chemistry-with-ISM-and-VB.md).

| DISPATCH2 commit | Content |
| --- | --- |
| [`0408ef131`][registry-commit] | Reusable registry and its Makefile dependency |
| [`ab7c2de1b`][pilot-commit] | AN HLLD's registration of its core patch slots and primitive aliases |

The two commits reproduce the exact tree of the tested pilot
`1a01688de`. The local pilot checkout is
`/lustre/astro/aake/codes/dispatch2_index_registry`.
`/lustre/astro/aake/codes/dispatch2_clean` is the RT/chem source checkout.

## Registry agreement

- Each extension first calls its predecessor's `pre_init` and then
  requests its own slots. Freeze the resulting layout before allocating
  storage. A registry instance owns one numbering scheme. Independent
  workspaces such as an EOS equilibrium solve can use their own instance.
- Declare a field with `request(name)`. Use `request(name, index=i)`
  to attach a different label to an existing slot. Requesting the same
  label returns its slot. A conflicting slot assignment fails at setup.
  Use `lookup` to resolve a field, with `optional_field=.true.` when
  zero is an acceptable result for an absent field. Cache the numbers
  with short `_i` names outside the numerical loops.
- Labels are variable-length strings stored with deferred-length
  Fortran characters. Label comparison trims trailing blanks and
  preserves case. The diagnostic tables show both label-to-slot and
  slot-to-label mappings. The AN pilot prints them with solver
  `verbose > 1`.
- Aliases share a number. The array holding the value establishes its
  physical meaning. For example, conserved slot 2 holds x-momentum
  and primitive slot 2 holds x-velocity. Slopes can use the primitive
  index and a separate direction dimension.
- AMR can choose optional fields during a patch's `pre_init` based on
  local properties. The common MHD slots can use experiment-wide
  aliases. Cache optional indices against the patch's layout. A live
  layout change requires explicit state transfer and reallocation.

```fortran
d_i   = idx%request ('density')
px_i  = idx%request ('x-momentum')
lnd_i = idx%request ('log density', index=d_i)
ux_i  = idx%request ('x-velocity', index=px_i)
call idx%freeze ()
```

## Packed schema and pilot scope

The implemented packed registry uses 32-bit words. Its version-1 header
contains the version and entry count. Each entry contains a one-based
slot, an exact label byte count, and the label bytes. Bytes fill each
word from low to high bits, with zero padding to the next word. Stream
writers should write the words as little-endian. Python converts
one-based slot numbers to zero-based offsets when indexing arrays.
`unpack` validates the complete record before replacing the destination
registry.

The AN HLLD pilot registers eight core slots and records primitive
aliases while checking against the solver's existing compile-time
indices. It populates the legacy patch `index_t` from these numbers.
Production MPI and snapshot I/O still use their current layouts.
The standalone pack/unpack format has been exercised in Fortran and
decoded independently in Python.

A receiver must be able to handle arbitrary request order. Include the
registry and the field labels for the array being sent when the layout
can vary. Keep that information within the concrete task's payload and
preserve the existing MPI envelope and receive-owner lifecycle. A
receiver with a different layout maps the incoming fields by their
labels. The owning component handles missing fields and physical
conversions. Use the same schema for stream snapshots. These production
connections remain to be implemented.

## Validation to reproduce

- The baseline and pilot both passed `make OPTS=quick -j` in
  `experiments/ISM` with its default `AN/hlld_eos` solver. The simple
  one-rank, one-thread case produced three byte-identical MHD snapshots
  and matching `IDX_NML`. The pilot also completed a four-thread smoke.
  The serialization probe checked aliasing, independent instances,
  exact label lengths, padding, and rejection of malformed input.
- The richer case restarted both builds from the same dust-free
  snapshot with one seeded moving sink. Use a periodic $4^3$ patch grid
  with $8^3$ cells per patch, `levelmin=levelmax=5`, refinement off,
  self-gravity on, and `use_direct=f`. Set `dt_max=0.00025`,
  `out_time=0.0005`, and `end_time=0.0015`. Use two dust particles
  per cell, `trace_every=8`, dust-to-gas ratio 0.01, and backreaction
  enabled. The restart loads the seed sink, with `n_ad_hoc=0` on
  restart.
- Across four outputs, MHD, sink, and tracer files were byte-identical,
  `IDX_NML` matched, and individual dust records matched by ID. The
  final output contained 55,761 ordinary dust particles and 9,728
  tracers. Self-gravity appended `phi` after the eight MHD slots.
- In this setup the fresh-start path left dust empty. Starting from a
  dust-free snapshot populated it through the particle input path.
  Both tips hit the same bounds error in the direct sink-force path,
  which is why the rich case used potential-based forces. Dust sidecar
  cell momentum and count arrays varied even between repeat runs of
  the same baseline executable. Compare the individual particles
  and gas, sink, and tracer outputs for this regression.
- On the cluster, the exact inputs and comparisons are under
  `/data/tmp/dispatch-index-registry-rich.1OnNnD`, including
  `seed/rich.nml`, `pilot-seeded/rich.nml`,
  `seeded-comparison.txt`, and `repeat-comparison.txt`.
  The rich pilot executable was stamped `1a01688de`, whose tree
  equals the pushed two-commit tip. Treat the temporary paths as
  provenance. The commits and this note are the durable references.

## First RT/chem follow-up

With William, agree on the existing meanings of the compact four
chemistry fields, the legacy seven-field restart mapping, and the
optional IR fields. Use those identities to prototype RT/chem requests
and cached indices on the dev continuation. Keep the existing dev
framework APIs wherever an RT-side adaptation can express the behavior.
Transport attempt storage and ownership, checkpoint and retry methods,
sink topology, the snapshot callback, and upper-face CT still need
their own review. The compile-only bypasses in the earlier probe
identify those interfaces.

[registry-commit]: https://bitbucket.org/aanordlund/dispatch2/commits/0408ef131bc733e6b65dc6124ee50d8d85dfbb08
[pilot-commit]: https://bitbucket.org/aanordlund/dispatch2/commits/ab7c2de1b56ace39136e56ac6c29fb6102fcb70e
