# RT/chem integration hand-off for William Lake

William, the working integration is in `~/codes/dispatch2_clean` on
`26-12-15-dev-candidate`. Aake reported a build without compiler errors
after his compatibility edits on December 16, 2026. The current checkout
contains a Stromgren executable. A fresh build of both experiments from
this exact working tree and runtime validation are still outstanding.
For another Codex thread, start with the live checkout and its status.
The local DISPATCH2 HEAD is `2e8a45421` and the published continuation
is at `ab7c2de1b`.

## 1. Codex work

- **Branch baseline.** Imported 49 files byte for byte from William's
  published `16-07-2026-rt-chem-merge-candidate` tip `26067f318` in
  commit `43db7a97f`. The selection covers `Stromgren_diffuse`,
  `rt_chem_benchmark`, the RT/chem packages, build routing and tables.
  Use the [merge file inventory](rt-chem-merge-file-inventory.md) to
  reconstruct the scope. The framework reference is the dev candidate
  and the unchanged comparison tip is `26-12-05-dev-candidate` at
  `c6a338268`. Plan for Popovas's `26-11-25-dev-candidate` after he
  compacts it.
- **Index registry.** `0408ef131` adds the registry and `ab7c2de1b`
  uses it for AN HLLD's eight core fields. The uncommitted RT port
  uses the registry for the compact four chemistry carriers, optional
  IR fields, and the fixed primitive and slope layout. It preserves
  the existing slot order and leaves the shared `index_t` API alone.
  The four stored carriers are ionized hydrogen, singly and doubly
  ionized helium, and the molecular fraction conditional on neutral
  hydrogen, all stored with the density factor. Neutral hydrogen,
  neutral helium, and electron charge are reconstructed. See the
  [registry hand-off](index-slot-registry.md).
- **Framework API removals.** `32c8b4839` moved jet checkpoint capture
  into RT gas and stellar output. `5dc299ef6`, `91b2c597a`,
  `8e5bb5e43`, and `109fc7dd4` removed the sink marker,
  `force_add`, the private dependency predictor, and
  `topology_update`. The experiment list builds private successors
  through the existing task-side `%nbor_relations()` and normal list
  publication. `2e8a45421` corrected snapshot locking and preserved
  inherited real and virtual scheduling eligibility. A focused jet
  checkpoint test passed for both arrival orders. Moving-sink
  handoff, MPI progress, and in-flight jet restart remain unvalidated.
- **RT memory.** The uncommitted memory pass removed RT-specific
  `scratch%` fields. Transport and material work use the worker
  memory pool, with lease release on acceptance or rejection. The
  patch owns its source-retry checkpoint and MHD floor diagnostic.
  Accepted faces and radiation state remain patch-owned. Both
  experiments linked in scratch with William's framework and the dev
  memory pool. The active point-source benchmark produced three
  byte-identical snapshots versus the pre-conversion executable at
  each of one and two OpenMP workers. Both runs completed without
  pool errors. This comparison covers the memory change in that
  fixture, ahead of Aake's final compatibility edits.
- **Solver direction.** `AN/hlld_eos` on this branch uses the registry
  for core MHD fields and has no passive-scalar transport.
  `AN/cweno_ssp/paper` has an implementation to study. An AN HLLD
  migration needs conservative carrier transport across patch and
  AMR boundaries, followed by composition-dependent EOS validation.

## 2. Aake's edits on top and what to challenge

Use `/data/tmp/dispatch-rt-mem.nsBB5g/dev` for the pre-edit source
comparison. This is the dev-framework copy with the registry and
memory edits, rather than the scratch copies used to bypass compiler
blockers. It already contains Aake's earlier `hash_position` fix.
The subsequent source differences are in the Stromgren and chemistry
solver Makefiles, Stromgren `extras_mod.f90` and `restart_mod.f90`,
and the chemistry solver's `mhd_mod.f90` and `solver_mod.f90`.
Stromgren `index_mod.f90` and the solver's `mhd_shared_mod.f90` are
new relative to that copy.

- **Owned CT faces.** Aake moved the standalone routines into
  `solvers/ramses/hlld_eos_chem/mhd_mod.f90`, made their patch
  argument `class(mhd_t)`, moved the ownership state into `mhd_t`,
  and dropped the standalone object from the solver Makefile. In
  William's tip the halo calls `ct_owned_begin` and `ct_owned_end`.
  The current tree shows the call to `ct_owned_advance` and no
  corresponding begin/end calls in the solver. Check how ownership
  is initialized and how fine-owned faces survive halo refill before
  treating the relocation as behaviorally equivalent. Check the
  initial values of the new CT flags as part of that review.
- **Configuration and restart state.** Aake moved the chemistry
  restart settings out of `io_t` into `mhd_shared_mod.f90`, with a
  separate singleton extending `shared_t`. Trace inherited AMR
  fields back to the authoritative `shared` instance. The solver
  reads `restart_isothermal_no_chemistry` from its RAMSES namelist,
  while extras read it from `mhd_shared` and restart populates the
  latter from `restart_params`. Check that they agree before either
  side assigns a layout. Check fresh-start defaults and whether both
  copies of the inherited hierarchy state are needed.
- **Index source selection.** The new
  `experiments/Stromgren_diffuse/index_mod.f90` matches William's
  `tasks/index_mod.f90` at `26067f318` byte for byte. It supplies
  `input_idx` for the restart and IR paths. Confirm which module
  each experiment selects in a clean build. Check the selected
  `IDX_NML` output and whether the source layout is actually read
  before the first consumer uses it. Old-snapshot conversion is
  outside this first repair.
- **Other compatibility edits.** Aake adapted the sink
  `hash_position` override to the dev signature, changed the
  non-ideal MHD check to `%is_used`, and passes `self` to
  `validate%init`. Stromgren now calls
  `data_io%check_created(iout+1)` at the same restart point as ISM.
  The source audit found that snapshot opening already makes the
  directory and that the ISM call also prepares the parameter copy
  and directory bookkeeping.
- **Working-tree boundary.** Git still shows a staged rename of the
  standalone CT file into the chemistry solver directory, although
  that destination is absent from the working tree because the
  routines are embedded in `mhd_mod.f90`. Inspect the staged and
  unstaged diffs together before committing. The two new modules
  and the earlier RT registry and memory edits also need explicit
  inclusion in the appropriate commits.

The most useful first checks are a clean build of both experiments
with source selection recorded, a fresh point-source run, a same-run
restart and a restart into a new output directory, and a coarse–fine
CT case that exercises ownership across a halo refill. Final review
should also exercise a sink crossing a patch boundary on multiple
threads and ranks. A successful compile alone leaves these behavior
questions open.
