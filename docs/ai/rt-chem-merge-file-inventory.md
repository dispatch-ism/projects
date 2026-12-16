# RT/chem merge file inventory

This records the file choices for bringing William Lake's RT/chem tip
into the development continuation. The audited endpoint diff is from
`26067f318` to `c6a338268`, its common ancestor is `0300f90243`, and
the implementation base is `26-12-15-dev-candidate` at `ab7c2de1b`.
See the [merge hand-off](merging-RT-chemistry-with-ISM-and-VB.md)
and [index-slot registry hand-off](index-slot-registry.md).

| Category | Diff entries |
| --- | ---: |
| Active framework sources to keep from dev until proven infeasible | 54 |
| Compiled sources to take from the RT/chem tip | 34 |
| RT/chem Fortran include consumed during compilation | 1 |
| Older framework sources superseded on dev | 2 |
| Python analysis utilities to review | 13 |
| Experiment build and run inputs | 4 |
| Data tables | 3 |
| Additional build and link inputs to review | 22 |
| Git ignore rule for the supplied stellar table | 1 |
| Excluded from the RT/chem integration pass | 584 |
| **Total endpoint diff** | **718** |

The initial source filter retained 110 entries. Keeping the additional
build inputs left 586 exclusions. The compiler dependency files exposed
`cooling_rates.f90`, which is included by `cooling_mod.f90` and is
therefore absent from `make src`. The table's path-specific
`.gitignore` exception is also needed to carry that tracked data file
in a normal import. The corrected inventory has 134 entries to retain
or review and 584 exclusions.

## 54 active framework sources

Keep the dev-candidate version until proven infeasible. Adapt RT/chem
callers to the dev API first. Of these 54 files, 26 have a net change on
the RT branch since the common ancestor. They are marked **RT delta**
below. A difference at the endpoints does not by itself establish an
RT requirement.

| Dev path | RT delta | RT path if different |
| --- | --- | --- |
| `boundaries/interface_mod.f90` |  |  |
| `boundaries/standard_boundaries_mod.f90` |  |  |
| `components/cartesian_mod.f90` |  |  |
| `components/setup_mod.f90` |  |  |
| `dispatchers/dispatcher0_mod.f90` | Yes |  |
| `extras/initial_conditions/turbulence/initial_conditions_mod.f90` | Yes |  |
| `extras/lagrangian_mod.f90` |  |  |
| `extras/non_ideal_mod.f90` | Yes |  |
| `extras/selfgravity/phi-based/selfgravity_mod.f90` |  |  |
| `hash_tables/ramses/hash_table_mod.f90` |  |  |
| `interpolation/conserve_mod.f90` | Yes |  |
| `interpolation/interp_mod.f90` | Yes |  |
| `interpolation/lagrange_mod.f90` |  |  |
| `interpolation/tilt_mod.f90` |  |  |
| `io/background_io_mod.f90` | Yes |  |
| `io/data_io_mod.f90` | Yes |  |
| `io/io_list_mod.f90` | Yes |  |
| `io/io_mod.f90` | Yes |  |
| `io/io_unit_mod.f90` | Yes |  |
| `io/legacy_io_mod.f90` |  |  |
| `io/snapshots_mod.f90` | Yes |  |
| `io/timer_mod.f90` |  |  |
| `io/trace_mod.f90` |  |  |
| `io/validate_mod.f90` |  |  |
| `lists/dll_mod.f90` |  |  |
| `lists/guards_mod.f90` | Yes |  |
| `lists/halo_mod.f90` | Yes |  |
| `lists/heap_mod.f90` | Yes |  |
| `lists/link_mod.f90` | Yes |  |
| `lists/list_mod.f90` | Yes |  |
| `lists/task_list_mod.f90` | Yes |  |
| `lists/task_mesg_mod.f90` | Yes |  |
| `mpi/mpi_buffer_mod.f90` |  |  |
| `mpi/mpi_mesg_mod.f90` | Yes |  |
| `mpi/mpi_mod.f90` |  |  |
| `offload/bunch_mod.f90` |  |  |
| `omp/org_lock_mod.f90` | Yes |  |
| `solvers/convert_mod.f90` |  |  |
| `solvers/divb_mod.f90` |  |  |
| `solvers/force_mod.f90` | Yes | `solvers/ramses/force_mod.f90` |
| `solvers/forces_mod.f90` |  |  |
| `solvers/poisson/poisson_mod.f90` |  |  |
| `solvers/ramses/parameters_mod.f90` |  |  |
| `solvers/stagger_2nd.f90` |  |  |
| `states/bits_mod.f90` |  |  |
| `sys/mem_mod.f90` |  |  |
| `sys/os_mod.f90` |  |  |
| `tasks/allow_regions_mod.f90` |  |  |
| `tasks/gpatch_mod.f90` |  |  |
| `tasks/index_mod.f90` | Yes |  |
| `tasks/patch_mod.f90` | Yes |  |
| `tasks/refine_mod.f90` | Yes |  |
| `tasks/scratch_mod.f90` | Yes |  |
| `tasks/task_mod.f90` | Yes |  |

## 34 compiled RT/chem sources and one included source

Use the RT/chem tip until proven infeasible. Import the listed source
paths as they stand at `26067f318`, then make the smallest API
adaptations on the RT/chem side. Keep the experiment's source path
when Git pairs it with similar content in another directory.

- `experiments/Stromgren_diffuse/connect_mod.f90`.
- `experiments/Stromgren_diffuse/experiment_mod.f90`.
- `experiments/Stromgren_diffuse/extras_mod.f90`.
- `experiments/Stromgren_diffuse/particle_solver_mod.f90`.
- `experiments/Stromgren_diffuse/particles_mod.f90`.
- `experiments/Stromgren_diffuse/restart_mod.f90`.
- `experiments/Stromgren_diffuse/scaling_mod.f90`. Git pairs this with `tests/chemistry/FLASH/advection/chemistry/scaling_mod.f90` on dev.
- `experiments/rt_chem_benchmark/experiment_mod.f90`.
- `experiments/rt_chem_benchmark/initial_conditions_mod.f90`.
- `extras/cooling/rt_chem/cooling_mod.f90`.
- `extras/cooling/rt_chem/dust_mod.f90`.
- `extras/sink_particles/ISM_chem_rt/SNe_mod.f90`.
- `extras/sink_particles/ISM_chem_rt/evolution_mod.f90`.
- `extras/sink_particles/ISM_chem_rt/jet_delivery_mod.f90`.
- `extras/sink_particles/ISM_chem_rt/jet_feedback_mod.f90`.
- `extras/sink_particles/ISM_chem_rt/protostar_model_mod.f90`.
- `extras/sink_particles/ISM_chem_rt/protostar_table_mod.f90`.
- `extras/sink_particles/ISM_chem_rt/sinks_io_mod.f90`.
- `extras/sink_particles/ISM_chem_rt/sinks_mod.f90`.
- `lists/ct_owned_faces_mod.f90`. Used by RT/chem through a shared caller.
- `microphysics/eos/rt_chem/eos_mod.f90`.
- `omp/cooperative_work_mod.f90`. Used by RT/chem through a shared caller.
- `solvers/ramses/hlld_eos_chem/mhd_mod.f90`.
- `solvers/ramses/hlld_eos_chem/riemann_mod.f90`. Git pairs this with `solvers/MY/ramses/riemann_mod.f90` on dev.
- `solvers/ramses/hlld_eos_chem/solver_mod.f90`.
- `solvers/rt/point_chem_diffuse/point_sources_mod.f90`.
- `solvers/rt/point_chem_diffuse/pt_diffuse_face_mod.f90`.
- `solvers/rt/point_chem_diffuse/pt_diffuse_integral_mod.f90`.
- `solvers/rt/point_chem_diffuse/pt_diffuse_mod.f90`.
- `solvers/rt/point_chem_diffuse/pt_dispatch_mod.f90`.
- `solvers/rt/point_chem_diffuse/pt_face_mod.f90`.
- `solvers/rt/point_chem_diffuse/pt_solve_mod.f90`.
- `solvers/rt/point_chem_diffuse/pt_source_reduced_mod.f90`.
- `solvers/rt/point_chem_diffuse/pt_source_response_mod.f90`.
- `extras/cooling/rt_chem/cooling_rates.f90`. Fortran include of
  `cooling_mod.f90`, checked against the compiler dependency files.

## Two superseded framework sources

Use the current framework for load balancing and task construction.
The two older source entries were selected by an RT-tip build and
require a caller review if RT/chem still refers to their interfaces.

- `lists/load_balance_mod.f90`. Dev builds
  `lists/load_balance/load_balance_mod.f90`.
- `tasks/task_factory_mod.f90`. The RT restart uses this older API.

## Supporting files

### Experiment inputs and data tables

- `experiments/Stromgren_diffuse/Makefile`
- `experiments/Stromgren_diffuse/ism.nml`
- `experiments/rt_chem_benchmark/Makefile`
- `experiments/rt_chem_benchmark/run_benchmark.sh`
- `data/stellar_evolution/mesa_z2p1e-4_protostar_to5.dat`
- `extras/cooling/rt_chem/dust_data.inc`
- `microphysics/eos/rt_chem/cooling_table_data.inc`


Carry the precise `.gitignore` exception
`!data/stellar_evolution/mesa_z2p1e-4_protostar_to5.dat` with that
supplied stellar table. Its addition is the only net difference in
`.gitignore` for these tips. The Ekström and supernova lifetime
tables are identical at both audited tips.

### Python analysis utilities

Keep dev's Python readers as the base and review RT/chem additions
against their existing snapshot and sink formats. These are endpoint
differences, including utilities changed only on dev.

- `utilities/python/dispatch/__init__.py`
- `utilities/python/dispatch/_dispatch.py`
- `utilities/python/dispatch/_sinks.py`
- `utilities/python/dispatch/_utils.py`
- `utilities/python/dispatch/graphics/__init__.py`
- `utilities/python/dispatch/graphics/_graphics.py`
- `utilities/python/dispatch/graphics/_weno.py`
- `utilities/python/dispatch/particles/__init__.py`
- `utilities/python/dispatch/particles/_packed.py`
- `utilities/python/dispatch/select/_amr.py`
- `utilities/python/dispatch/select/_planes.py`
- `utilities/python/dispatch/select/_select.py`
- `utilities/python/dispatch/select/amr_utils.py`

### Additional build and link inputs

Use the active dev build system and preserve the RT/chem package
Makefiles where they supply needed dependencies and flags. These
22 entries are in addition to the experiment files and tables above.
They include the linked entry point, which `make src` omits.

- `Makefile`
- `components/Makefile`
- `config/Makefile`
- `config/Makefile.dep`
- `dispatch.f90`
- `dispatchers/Makefile`
- `extras/Makefile`
- `extras/cooling/rt_chem/Makefile`
- `extras/initial_conditions/Makefile`
- `extras/initial_conditions/turbulence/Makefile`
- `extras/sink_particles/ISM_chem_rt/Makefile`
- `interpolation/Makefile`
- `io/Makefile`
- `lists/Makefile`
- `meshes/Makefile`
- `microphysics/eos/rt_chem/Makefile`
- `solvers/Makefile`
- `solvers/ramses/Makefile`
- `solvers/ramses/hlld_eos_chem/Makefile`
- `solvers/rt/point_chem_diffuse/Makefile`
- `sys/Makefile`
- `tasks/Makefile`

## 584 excluded endpoint differences

Exclude these from the first `Stromgren_diffuse` and
`rt_chem_benchmark` integration pass. This list was checked against
fresh builds of both RT configurations and their compiler dependency
files. It leaves out unrelated dev, Volleyball, and experiment
changes. Recheck scope if an RT-side adaptation introduces a new
dependency or a runtime feature needs additional inputs.

The entries below use `git diff --name-status 26067f318 c6a338268`
direction and order. The status describes the difference from RT to
dev. Renames count once and show both paths.

<details>
<summary>Show the 584 excluded diff entries</summary>

```text
M	AGENTS.md
M	README.md
M	components/cylinder_mod.f90
M	components/external/ramses/Makefile
M	components/external/ramses/read_external_mod.f90
M	components/restart_mod.f90
M	components/volleyball_data_mod.f90
M	components/volleyball_layer_mod.f90
M	components/volleyball_layers_mod.f90
M	components/volleyball_mod.f90
M	config/compiler/nvhpc/full_debug.mkf
M	config/deps.pl
A	data/solar_models/JCD-deardorff-corrected.dat
A	docs/HandsOn/5-VB-Sphere/index.rst
M	docs/HandsOn/index-off.rst
A	docs/ai/amr_support_mpi_contract.md
A	docs/ai/amr_support_visibility_handoff.md
A	docs/ai/artificial_inertia.md
A	docs/ai/batch_script_handoff.rst
A	docs/ai/code-formatting.md
A	docs/ai/compaction_contract.md
A	docs/ai/deep_flows_handoff.md
A	docs/ai/divb_derefinement_handoff.md
A	docs/ai/end_time_finalization_note.md
A	docs/ai/family_fence_contract.md
A	docs/ai/gc_nbor_access_protocol.rst
A	docs/ai/hlld_emf_plane_contract.md
A	docs/ai/hlld_pencil_storage_plan.md
M	docs/ai/index.rst
A	docs/ai/interp_conservative_followup_private.rst
A	docs/ai/invariant_procedures.md
A	docs/ai/ism_sink_mpi_accretion_contract.md
A	docs/ai/ism_sink_mpi_lifecycle_audit.md
A	docs/ai/leak_audit_call_graph.rst
A	docs/ai/mpi_communication_protocol.md
A	docs/ai/nbor_relations_contract.md
A	docs/ai/prec_double_handoff.md
A	docs/ai/radmc3d_export_design.rst
A	docs/ai/ramses_pencil_solver_implementation_plan.md
A	docs/ai/run_directory_conventions.rst
A	docs/ai/task_mpi_ownership_contract.md
A	docs/ai/task_unpack_contract.md
A	docs/ai/validation_workflow.rst
M	docs/ai/verbose_policy.rst
M	docs/basics/coding/capitalization.rst
M	docs/basics/coding/code.rst
M	docs/basics/coding/comments.rst
M	docs/basics/coding/modules.rst
M	docs/basics/coding/procedures.rst
M	docs/basics/init_calls.rst
M	docs/ug/index.rst
M	docs/ug/python/index.rst
A	docs/ug/vb_sphere/concepts.rst
A	docs/ug/vb_sphere/files.rst
A	docs/ug/vb_sphere/index.rst
A	docs/ug/vb_sphere/intransit.rst
A	docs/ug/vb_sphere/offline.rst
A	docs/ug/vb_sphere/paraview.rst
A	docs/ug/vb_sphere/reading.rst
A	docs/ug/vb_sphere/validation.rst
M	docs/ug/visualization/index.rst
M	experiments/Alfven-wave/Makefile
M	experiments/BE-collapse/Makefile
M	experiments/BE-collapse/stagger2/Makefile
M	experiments/BE-collapse/stagger2e/Makefile
M	experiments/BE-collapse/stagger2sm/Makefile
M	experiments/C-shock/Makefile
A	experiments/C-shock/compare_steady.py
A	experiments/C-shock/cshock_steady.py
A	experiments/C-shock/duffin_cgs.nml
M	experiments/C-shock/experiment_mod.f90
A	experiments/C-shock/extras_mod.f90
A	experiments/C-shock/iso_ntest.nml
M	experiments/GPU/test/Makefile
M	experiments/ISM/Makefile
M	experiments/ISM/amr.nml
M	experiments/ISM/chemistry/Makefile
D	experiments/ISM/chemistry/dvode.F
M	experiments/ISM/chemistry/extras_mod.f90
M	experiments/ISM/chemistry/input.nml
D	experiments/ISM/chemistry/test.f90
D	experiments/ISM/chemistry/time_mod.f90
M	experiments/ISM/cooling_test/Makefile
M	experiments/ISM/cooling_test/experiment_mod.f90
A	experiments/ISM/experiment_list_mod.f90
M	experiments/ISM/experiment_mod.f90
M	experiments/ISM/extras_mod.f90
M	experiments/ISM/input.nml
A	experiments/ISM/input/passive_blob.nml
A	experiments/ISM/large-unigrid.nml
M	experiments/ISM/restart_mod.f90
M	experiments/ISM/short-amr.nml
M	experiments/ISM/short-unigrid.nml
M	experiments/ISM/unigrid.nml
D	experiments/ISM/unigrid_uniform.nml
A	experiments/ISM/validate.nml
M	experiments/MESA/disk+cloudlet/Makefile
M	experiments/MESA/integrate/Makefile
M	experiments/MESA/multiple/Makefile
M	experiments/MESA/multiple/sink_mod.f90
M	experiments/MagLoopAdvection/Makefile
M	experiments/PIC/alfven_wave/Makefile
M	experiments/PIC/plasma_oscillations/Makefile
M	experiments/SN/Makefile
M	experiments/bifrost/Makefile
M	experiments/blast/Makefile
M	experiments/blast/boundaries_mod.f90
M	experiments/blast/experiment_mod.f90
M	experiments/bright_points/Makefile
M	experiments/brio-wu/Makefile
M	experiments/brio-wu/initial_conditions_mod.f90
M	experiments/brio-wu/input.nml
M	experiments/collapse-Li/Makefile
M	experiments/collapse-Li/experiment_mod.f90
M	experiments/convection/Makefile
M	experiments/convective_bench/surface_cooling/Makefile
M	experiments/current_sheet/Makefile
M	experiments/current_sheet2/Makefile
M	experiments/deep_sun/Makefile
M	experiments/devalborro_disk_bench/Makefile
M	experiments/dust/ISM/Makefile
M	experiments/dust/evolution/Makefile
M	experiments/dust/settling/Makefile
M	experiments/dusty_blast/Makefile
M	experiments/dusty_box/Makefile
M	experiments/dusty_devalborro/Makefile
M	experiments/dusty_shock_tube/Makefile
M	experiments/dusty_waves/Makefile
M	experiments/dwarf_galaxy/Makefile
M	experiments/dwarf_galaxy/experiment_mod.f90
M	experiments/dwarf_galaxy/extras_mod.f90
M	experiments/dwarf_galaxy/input.nml
M	experiments/dwarf_galaxy/restart_mod.f90
M	experiments/entropy_waves/Makefile
M	experiments/extended_disk/Makefile
M	experiments/extended_disk/embedded/Makefile
M	experiments/extended_disk/embedded/experiment_mod.f90
M	experiments/fluxtube/Makefile
A	experiments/gauss-dist/Makefile
A	experiments/gauss-dist/experiment_mod.f90
A	experiments/gauss-dist/extras_mod.f90
A	experiments/gauss-dist/initial_conditions_mod.f90
A	experiments/gauss-dist/input.nml
A	experiments/gauss-dist/run_convergence.sh
M	experiments/gresho_vortex/Makefile
M	experiments/hot_bubble/Makefile
A	experiments/isentropic-vortex/Makefile
A	experiments/isentropic-vortex/experiment_mod.f90
A	experiments/isentropic-vortex/extras_mod.f90
A	experiments/isentropic-vortex/initial_conditions_mod.f90
A	experiments/isentropic-vortex/python/vortex_l1.py
M	experiments/jet-launching-disk/Makefile
M	experiments/kelvin-helmholtz-instability/Makefile
M	experiments/kelvin-helmholtz-instability/extras_mod.f90
M	experiments/kelvin-helmholtz-instability/initial_conditions_mod.f90
M	experiments/magnetic_topology/politano_etal_95/Makefile
M	experiments/mhd_shock/Makefile
M	experiments/mhd_waves/Makefile
A	experiments/niMHD-sine/Makefile
A	experiments/niMHD-sine/README.md
A	experiments/niMHD-sine/centered.nml.example
A	experiments/niMHD-sine/direct.nml.example
A	experiments/niMHD-sine/experiment_mod.f90
A	experiments/niMHD-sine/input.nml
A	experiments/niMHD-sine/python/check.ipynb
R086	experiments/prototype/Makefile	experiments/obsolete/prototype/Makefile
R097	experiments/prototype/components/Makefile	experiments/obsolete/prototype/components/Makefile
R100	experiments/prototype/components/atmosphere_mod.f90	experiments/obsolete/prototype/components/atmosphere_mod.f90
R100	experiments/prototype/components/component_mod.f90	experiments/obsolete/prototype/components/component_mod.f90
R100	experiments/prototype/components/dispatch.f90	experiments/obsolete/prototype/components/dispatch.f90
R100	experiments/prototype/components/envelope_mod.f90	experiments/obsolete/prototype/components/envelope_mod.f90
R100	experiments/prototype/components/experiment_mod.f90	experiments/obsolete/prototype/components/experiment_mod.f90
R100	experiments/prototype/components/input.nml	experiments/obsolete/prototype/components/input.nml
R100	experiments/prototype/components/pebbles_mod.f90	experiments/obsolete/prototype/components/pebbles_mod.f90
R100	experiments/prototype/components/planet_mod.f90	experiments/obsolete/prototype/components/planet_mod.f90
R100	experiments/prototype/components/planets_mod.f90	experiments/obsolete/prototype/components/planets_mod.f90
R100	experiments/prototype/dispatch.f90	experiments/obsolete/prototype/dispatch.f90
R094	experiments/prototype/envelope/Makefile	experiments/obsolete/prototype/envelope/Makefile
R100	experiments/prototype/envelope/experiment_mod.f90	experiments/obsolete/prototype/envelope/experiment_mod.f90
R100	experiments/prototype/envelope/input.nml	experiments/obsolete/prototype/envelope/input.nml
R100	experiments/prototype/experiment_mod.f90	experiments/obsolete/prototype/experiment_mod.f90
R089	experiments/prototype/external/Makefile	experiments/obsolete/prototype/external/Makefile
R100	experiments/prototype/external/code/Makefile	experiments/obsolete/prototype/external/code/Makefile
R100	experiments/prototype/external/code/dispatch_mod.f90	experiments/obsolete/prototype/external/code/dispatch_mod.f90
R100	experiments/prototype/external/code/input.nml	experiments/obsolete/prototype/external/code/input.nml
R100	experiments/prototype/external/dispatch.f90	experiments/obsolete/prototype/external/dispatch.f90
R100	experiments/prototype/external/experiment_mod.f90	experiments/obsolete/prototype/external/experiment_mod.f90
R100	experiments/prototype/external/input.nml	experiments/obsolete/prototype/external/input.nml
R100	experiments/prototype/external/interface_mod.f90	experiments/obsolete/prototype/external/interface_mod.f90
R100	experiments/prototype/input.nml	experiments/obsolete/prototype/input.nml
R100	experiments/prototype/radiative_transfer/dispatch.f90	experiments/obsolete/prototype/radiative_transfer/dispatch.f90
R100	experiments/prototype/radiative_transfer/patch_mod.f90	experiments/obsolete/prototype/radiative_transfer/patch_mod.f90
R100	experiments/prototype/radiative_transfer/setup_mod.f90	experiments/obsolete/prototype/radiative_transfer/setup_mod.f90
M	experiments/obsolete/pure_advection/Makefile
M	experiments/orszag-tang/Makefile
M	experiments/orszag-tang/initial_conditions_mod.f90
M	experiments/pan/Makefile
M	experiments/photo_tr/Makefile
M	experiments/pic/Makefile
M	experiments/pic_in_patch/field_update/Makefile
M	experiments/pic_in_patch/pic_fields_unit/Makefile
M	experiments/pic_in_patch/pic_unit/Makefile
M	experiments/planet_atmosphere/Makefile
M	experiments/planetary_embryo_global_disk/Makefile
M	experiments/ramses_snapshots/Makefile
M	experiments/rayleigh-taylor/Makefile
M	experiments/rt_shadow_bench/Makefile
M	experiments/rt_static_ppd/Makefile
M	experiments/selfgravity/Makefile
M	experiments/shocked_cylinder/Makefile
M	experiments/shu-osher/Makefile
M	experiments/shu-osher/experiment_mod.f90
M	experiments/shu-osher/initial_conditions_mod.f90
M	experiments/shu-osher/input.nml
A	experiments/sine-wave/Makefile
A	experiments/sine-wave/experiment_mod.f90
A	experiments/sine-wave/extras_mod.f90
A	experiments/sine-wave/initial_conditions_mod.f90
A	experiments/sine-wave/input.nml
A	experiments/sine-wave/run_convergence.sh
A	experiments/sod-shock/Makefile
A	experiments/sod-shock/boundaries_mod.f90
A	experiments/sod-shock/experiment_mod.f90
A	experiments/sod-shock/extras_mod.f90
A	experiments/sod-shock/initial_conditions_mod.f90
A	experiments/sod-shock/input.nml
M	experiments/stellar_atmospheres/Makefile
M	experiments/template/Makefile
M	experiments/truelove/GPU-mock/Makefile
M	experiments/truelove/Makefile
M	experiments/truelove/experiment_mod.f90
M	experiments/turbulence/Makefile
M	experiments/turbulence/kitp256/Makefile
M	experiments/turbulence/stagger2/Makefile
M	experiments/turbulence/stagger2e/Makefile
M	experiments/turbulence/stagger2pic/Makefile
M	experiments/turbulence/stagger2sm/Makefile
M	experiments/turbulence/stagger3/Makefile
M	experiments/volleyball/Makefile
A	experiments/volleyball/claude_tools/README.md
A	experiments/volleyball/claude_tools/atm_diag.py
A	experiments/volleyball/claude_tools/bottom_cmp2.py
A	experiments/volleyball/claude_tools/czbase_struct.py
A	experiments/volleyball/claude_tools/flux_budget.py
A	experiments/volleyball/claude_tools/hse0.py
A	experiments/volleyball/claude_tools/hse1d.py
A	experiments/volleyball/claude_tools/mean_cmp.py
A	experiments/volleyball/claude_tools/vz_profile.py
A	experiments/volleyball/claude_tools/wait_snap.sh
A	experiments/volleyball/claude_tools/watch_run.sh
M	experiments/volleyball/experiment_mod.f90
M	experiments/volleyball/extras_mod.f90
A	experiments/volleyball/friction_mod.f90
M	experiments/volleyball/input.nml
A	experiments/volleyball/input_mini.nml
M	experiments/volleyball/mini/Makefile
D	experiments/volleyball/mini/hlld.nml
D	experiments/volleyball/mini/hlld2.nml
M	experiments/volleyball/mini/input.nml
D	experiments/volleyball/mini/mhd-65-99-hlls.nml
D	experiments/volleyball/mini/mini.nml
M	experiments/volleyball/mini/obsolete/restart_mod.f90
D	experiments/volleyball/mini/stag2.nml
A	experiments/volleyball/mini/validate.nml
D	experiments/volleyball/mini/weak_scaling.nml
A	experiments/volleyball/python/same_mesh_cmp.py
M	experiments/volleyball/python/setup_1d_atm.ipynb
A	experiments/volleyball/python/vb_sphere.py
A	experiments/volleyball/python/vb_sphere_lnu.py
A	experiments/volleyball/python/vb_sphere_pvplugin.py
A	experiments/volleyball/python/vb_sphere_run.py
A	experiments/volleyball/python/vb_sphere_step0/.gitignore
A	experiments/volleyball/python/vb_sphere_step0/load.py
A	experiments/volleyball/python/vb_sphere_step0/meta.py
A	experiments/volleyball/python/vb_sphere_step0/step0b.py
A	experiments/volleyball/python/vb_sphere_step0/step0b_mine.py
A	experiments/volleyball/python/vb_sphere_step0/test0.py
A	experiments/volleyball/python/vb_sphere_validate.py
M	experiments/volleyball/restart_mod.f90
A	experiments/volleyball/set_fields_mod.f90
A	experiments/volleyball/sphere_geometry_mod.f90
A	experiments/volleyball/sphere_io_mod.f90
A	experiments/volleyball/vbs_micro.nml
A	experiments/volleyball/vbs_micro_t0.nml
A	experiments/volleyball/vbs_micro_transit.nml
A	experiments/volleyball/vbs_sphere_io.nml
A	experiments/volleyball/vbs_thin.nml
A	experiments/volleyball/vbs_thin_rot.nml
A	extras/chemistry/FLASH/Makefile
A	extras/chemistry/FLASH/README
A	extras/chemistry/FLASH/ch_calcAbundances.F90
R095	tests/chemistry_FLASH/ch_getPEG0.F90	extras/chemistry/FLASH/ch_getPEG0.F90
A	extras/chemistry/FLASH/ch_interface.F90
R055	tests/chemistry_FLASH/cheminmo.F	extras/chemistry/FLASH/cheminmo.F90
A	extras/chemistry/FLASH/chemistry_mod.f90
A	extras/chemistry/FLASH/cma-util.F90
A	extras/chemistry/FLASH/cma_mod.f90
A	extras/chemistry/FLASH/cons_mod.f90
A	extras/chemistry/FLASH/const_rates.F90
R100	tests/chemistry_FLASH/cool.h	extras/chemistry/FLASH/cool.h
R055	tests/chemistry_FLASH/cool_func.F	extras/chemistry/FLASH/cool_func.F90
A	extras/chemistry/FLASH/cool_mod.f90
R058	tests/chemistry_FLASH/cool_util.F	extras/chemistry/FLASH/cool_util.F90
A	extras/chemistry/FLASH/coolinmo.F90
A	extras/chemistry/FLASH/coolinmo_old.F90
A	extras/chemistry/FLASH/dvode.F90
R057	tests/chemistry_FLASH/evolve_abundances.F	extras/chemistry/FLASH/evolve_abundances.F90
R079	tests/chemistry_FLASH/fs_data.h	extras/chemistry/FLASH/fs_data_mod.f90
A	extras/chemistry/FLASH/h2heat_mod.f90
A	extras/chemistry/FLASH/init_chemistry.F90
A	extras/chemistry/FLASH/isrf_mod.f90
R069	tests/chemistry_FLASH/jac.F	extras/chemistry/FLASH/jac.F90
A	extras/chemistry/FLASH/mol_data_mod.f90
A	extras/chemistry/FLASH/non_eq_mod.f90
A	extras/chemistry/FLASH/notpossible/CHANGELOG
A	extras/chemistry/FLASH/notpossible/XDR_constants.C
A	extras/chemistry/FLASH/notpossible/XDR_constants.h
A	extras/chemistry/FLASH/notpossible/XDR_coulomb_heating.C
A	extras/chemistry/FLASH/notpossible/XDR_coulomb_heating.h
A	extras/chemistry/FLASH/notpossible/XDR_fort_interface.C
A	extras/chemistry/FLASH/notpossible/XDR_fort_interface.h
A	extras/chemistry/FLASH/notpossible/XDR_interpolate.C
A	extras/chemistry/FLASH/notpossible/XDR_interpolate.h
A	extras/chemistry/FLASH/notpossible/XDR_ionizations.C
A	extras/chemistry/FLASH/notpossible/XDR_ionizations.h
A	extras/chemistry/FLASH/notpossible/XDR_xray_microphysics.C
A	extras/chemistry/FLASH/notpossible/XDR_xray_microphysics.h
A	extras/chemistry/FLASH/notpossible/tr_rpGetKappa.F90
A	extras/chemistry/FLASH/obsolete/0
A	extras/chemistry/FLASH/obsolete/Chemistry.F90
A	extras/chemistry/FLASH/obsolete/Chemistry_data.F90
A	extras/chemistry/FLASH/obsolete/Chemistry_evolve_single_zone.F90
A	extras/chemistry/FLASH/obsolete/Chemistry_finalize.F90
A	extras/chemistry/FLASH/obsolete/Chemistry_getSpecParams.F90
A	extras/chemistry/FLASH/obsolete/Chemistry_init.F90
A	extras/chemistry/FLASH/obsolete/Config
A	extras/chemistry/FLASH/obsolete/photoinit_ism_test.F90
A	extras/chemistry/FLASH/obsolete/rate_eq_simple.F90
A	extras/chemistry/FLASH/obsolete/rate_eq_test.F90
A	extras/chemistry/FLASH/obsolete/test_harness.F90
R100	tests/chemistry_FLASH/param.h	extras/chemistry/FLASH/param.h
A	extras/chemistry/FLASH/param_mod.f90
A	extras/chemistry/FLASH/photoinit_ism.F90
A	extras/chemistry/FLASH/rate_eq.F90
A	extras/chemistry/FLASH/shield_data_mod.f90
R075	tests/chemistry_FLASH/spline.F	extras/chemistry/FLASH/spline.F90
A	extras/chemistry/FLASH/standalone/Makefile_standalone
A	extras/chemistry/FLASH/standalone/equillibrium_curve/benchmark/FLASH_benchmark_equilibrium_curve.log
A	extras/chemistry/FLASH/standalone/equillibrium_curve/benchmark/benchmark_equilibrium_curve.sh
A	extras/chemistry/FLASH/standalone/equillibrium_curve/benchmark/benchmark_equilibrium_curve_plot.py
A	extras/chemistry/FLASH/standalone/equillibrium_curve/benchmark/test_standalone.nml
A	extras/chemistry/FLASH/standalone/equillibrium_curve/equilibrium_curve.sh
A	extras/chemistry/FLASH/standalone/equillibrium_curve/equilibrium_curve_plot.py
A	extras/chemistry/FLASH/standalone/test_standalone.f90
R086	tests/chemistry_FLASH/chemistry_test.nml	extras/chemistry/FLASH/standalone/test_standalone.nml
A	extras/chemistry/FLASH/standalone/test_standalone_mod.f90
R071	tests/chemistry_FLASH/validate_rates.F	extras/chemistry/FLASH/validate_rates.F90
R100	experiments/ISM/chemistry/chemistry_mod.f90	extras/chemistry/ISM/chemistry_mod.f90
R100	experiments/ISM/chemistry/constant_params.f90	extras/chemistry/ISM/constant_params.f90
R100	experiments/ISM/chemistry/cool_data.f90	extras/chemistry/ISM/cool_data.f90
R100	experiments/ISM/chemistry/cool_mod.f90	extras/chemistry/ISM/cool_mod.f90
R100	experiments/ISM/chemistry/dp_params.f90	extras/chemistry/ISM/dp_params.f90
R100	experiments/ISM/chemistry/fs_data.f90	extras/chemistry/ISM/fs_data.f90
R100	experiments/ISM/chemistry/mol_data.f90	extras/chemistry/ISM/mol_data.f90
R100	experiments/ISM/chemistry/non_eq_params.f90	extras/chemistry/ISM/non_eq_params.f90
R100	experiments/ISM/chemistry/ode_mod.f90	extras/chemistry/ISM/ode_mod.f90
R100	experiments/ISM/chemistry/rates_mod.f90	extras/chemistry/ISM/rates_mod.f90
R100	experiments/ISM/chemistry/shield_data.f90	extras/chemistry/ISM/shield_data.f90
R100	experiments/ISM/chemistry/splines_mod.f90	extras/chemistry/ISM/splines_mod.f90
A	extras/chemistry/Makefile
A	extras/codex/Makefile
A	extras/codex/mhd_extras_api_mod.f90
A	extras/codex/mhd_extras_mod.f90
A	extras/codex/non_ideal_mhd_mod.f90
A	extras/codex/non_ideal_mod.f90
M	extras/colmass_mod.f90
A	extras/initial_conditions/tests/Makefile
M	extras/initial_conditions/tests/initial_conditions_mod.f90
A	extras/initial_conditions/tests/passive_blob_mod.f90
A	extras/passive_scalar/MH/hlld_bunch/Makefile
A	extras/passive_scalar/MH/hlld_bunch/passive_scalar_mod.f90
A	extras/passive_scalar/Makefile
A	extras/passive_scalar/ramses/hlld_eos/Makefile
A	extras/passive_scalar/ramses/hlld_eos/passive_scalar_mod.f90
A	extras/retile_perturb_mod.f90
M	extras/selfgravity/dphi-based/selfgravity_mod.f90
M	extras/set_fields_mod.f90
M	extras/sink_particles/ISM/Makefile
M	extras/sink_particles/ISM/SNe_mod.f90
M	extras/sink_particles/ISM/ramses_sinks_mod.f90
M	extras/sink_particles/ISM/sinks_io_mod.f90
M	extras/sink_particles/ISM/sinks_mod.f90
M	extras/sink_particles/ramses/sinks_mod.f90
M	hash_tables/copilot/hash_table_mod.f90
M	interpolation/akima_mod.f90
M	interpolation/interpolate_mod.f90
M	io/buffered_io_mod.f90
A	io/stream_io_mod.f90
A	lists/experiment_list_mod.f90
A	lists/load_balance/Makefile
A	lists/load_balance/lb_initial_mod.f90
A	lists/load_balance/lb_method1_mod.f90
A	lists/load_balance/lb_method2_mod.f90
A	lists/load_balance/lb_method3_mod.f90
A	lists/load_balance/lb_method_mod.f90
A	lists/load_balance/lb_methods_mod.f90
A	lists/load_balance/load_balance_mod.f90
A	lists/load_balance/load_balance_old.f90
A	lists/target_search_mod.f90
A	meshes/cweno3/Makefile
A	meshes/cweno3/cweno_mod.f90
A	meshes/cweno4/Makefile
A	meshes/cweno4/cweno_mod.f90
D	meshes/cweno_mod.f90
A	meshes/muscl_mod.f90
M	microphysics/eos/ideal/eos_mod.f90
M	microphysics/eos/itable/eos_mod.f90
M	microphysics/eos/polytrope/eos_mod.f90
M	microphysics/itable_mod.f90
M	obsolete/solvers/zeus3d/solver_mod.f90
M	omp/statistics/omp_lock_mod.f90
M	solvers/AN/Makefile
A	solvers/AN/cweno_ssp/paper/Makefile
A	solvers/AN/cweno_ssp/paper/mhd_mod.f90
A	solvers/AN/cweno_ssp/pencil/Makefile
A	solvers/AN/cweno_ssp/pencil/mhd_mod.f90
M	solvers/AN/hlld/Makefile
M	solvers/AN/hlld/mhd_mod.f90
A	solvers/AN/hlld_eos/Makefile
A	solvers/AN/hlld_eos/mhd_mod.f90
M	solvers/AN/hlls_eos/mhd_mod.f90
A	solvers/AN/hlls_eos8/Makefile
A	solvers/AN/hlls_eos8/mhd_mod.f90
A	solvers/AN/non_ideal_api_mod.f90
A	solvers/AN/non_ideal_mod.f90
M	solvers/MH/hlld_bunch/mhd_mod.f90
M	solvers/MH/hlld_bunch/riemann_mod.f90
A	solvers/MY/astrea/Makefile
A	solvers/MY/astrea/ct_planes_mod.f90
A	solvers/MY/astrea/mhd_mod.f90
A	solvers/MY/astrea/parameters_mod.f90
A	solvers/MY/astrea/riemann_mod.f90
A	solvers/MY/astrea/static_mod.f90
A	solvers/MY/ramses/Makefile
A	solvers/MY/ramses/mhd_mod.f90
A	solvers/artificial_inertia/AN/artificial_inertia_mod.f90
A	solvers/artificial_inertia/Makefile
A	solvers/codex/astrea/Makefile
A	solvers/codex/astrea/ct_planes_mod.f90
A	solvers/codex/astrea/mhd_mod.f90
A	solvers/codex/astrea/parameters_mod.f90
A	solvers/codex/astrea/riemann_mod.f90
A	solvers/codex/astrea/static_mod.f90
A	solvers/codex/hlld_eos/Makefile
A	solvers/codex/hlld_eos/mhd_mod.f90
A	solvers/codex/hlld_eos/non_ideal_emf_mod.f90
A	solvers/codex/hlld_eos/predictor_mod.f90
A	solvers/codex/hlld_eos/riemann_mod.f90
A	solvers/particles/dust_in_ISM/Makefile
A	solvers/particles/dust_in_ISM/particle_io_mod.f90
R071	experiments/ISM/particle_solver_mod.f90	solvers/particles/dust_in_ISM/particle_solver_mod.f90
R091	experiments/ISM/particles_mod.f90	solvers/particles/dust_in_ISM/particles_mod.f90
A	solvers/particles/dust_in_ISM/python/__init__.py
A	solvers/particles/dust_in_ISM/python/particle_reader.py
M	solvers/ramses/hlld_eos/Makefile
M	solvers/ramses/hlld_eos/mhd_mod.f90
M	solvers/ramses/hlld_eos/riemann_mod.f90
M	solvers/rt/diffuse/rt_mod.f90
R100	solvers/rt/bundle_chains/Makefile	solvers/rt/obsolete/bundle_chains/Makefile
R100	solvers/rt/bundle_chains/mhd_rt_mod.f90	solvers/rt/obsolete/bundle_chains/mhd_rt_mod.f90
R098	solvers/rt/bundle_chains/radiative_transfer_mod.f90	solvers/rt/obsolete/bundle_chains/radiative_transfer_mod.f90
R100	solvers/rt/bundle_chains/rt_boundary_mod.f90	solvers/rt/obsolete/bundle_chains/rt_boundary_mod.f90
R100	solvers/rt/bundle_chains/rt_data_mod.f90	solvers/rt/obsolete/bundle_chains/rt_data_mod.f90
R100	solvers/rt/bundle_chains/rt_internal_mod.f90	solvers/rt/obsolete/bundle_chains/rt_internal_mod.f90
R100	solvers/rt/bundle_chains/rt_mod.f90	solvers/rt/obsolete/bundle_chains/rt_mod.f90
R100	solvers/rt/hybrid/Makefile	solvers/rt/obsolete/hybrid/Makefile
R100	solvers/rt/hybrid/rt_boundaries_mod.f90	solvers/rt/obsolete/hybrid/rt_boundaries_mod.f90
R100	solvers/rt/hybrid/rt_components_mod.f90	solvers/rt/obsolete/hybrid/rt_components_mod.f90
R099	solvers/rt/hybrid/rt_mod.f90	solvers/rt/obsolete/hybrid/rt_mod.f90
R100	solvers/rt/hybrid/rt_solver_mod.f90	solvers/rt/obsolete/hybrid/rt_solver_mod.f90
R100	solvers/rt/hybrid1/Makefile	solvers/rt/obsolete/hybrid1/Makefile
R098	solvers/rt/hybrid1/radiative_transfer_mod.f90	solvers/rt/obsolete/hybrid1/radiative_transfer_mod.f90
R100	solvers/rt/hybrid1/rt_boundary_mod.f90	solvers/rt/obsolete/hybrid1/rt_boundary_mod.f90
R100	solvers/rt/hybrid1/rt_data_mod.f90	solvers/rt/obsolete/hybrid1/rt_data_mod.f90
R100	solvers/rt/hybrid1/rt_internal_mod.f90	solvers/rt/obsolete/hybrid1/rt_internal_mod.f90
R100	solvers/rt/hybrid1/rt_mod.f90	solvers/rt/obsolete/hybrid1/rt_mod.f90
R100	solvers/rt/hybrid2/Makefile	solvers/rt/obsolete/hybrid2/Makefile
R100	solvers/rt/hybrid2/mhd_rt_mod.f90	solvers/rt/obsolete/hybrid2/mhd_rt_mod.f90
R098	solvers/rt/hybrid2/radiative_transfer_mod.f90	solvers/rt/obsolete/hybrid2/radiative_transfer_mod.f90
R100	solvers/rt/hybrid2/rt_boundary_mod.f90	solvers/rt/obsolete/hybrid2/rt_boundary_mod.f90
R100	solvers/rt/hybrid2/rt_data_mod.f90	solvers/rt/obsolete/hybrid2/rt_data_mod.f90
R100	solvers/rt/hybrid2/rt_internal_mod.f90	solvers/rt/obsolete/hybrid2/rt_internal_mod.f90
R100	solvers/rt/hybrid2/rt_mod.f90	solvers/rt/obsolete/hybrid2/rt_mod.f90
M	solvers/rt/point_source/Makefile
M	solvers/rt/point_source/rt_mod.f90
M	solvers/rt/point_sources/rt_nbors_mod.f90
M	solvers/rt/short_characteristics/rt_nbors_mod.f90
R089	solvers/ramses/solver_mod.f90	solvers/solver_mod.f90
M	solvers/stagger2/solver_mod.f90
A	tests/GPU/chemistry_proxy/Makefile
A	tests/GPU/chemistry_proxy/README.md
A	tests/GPU/chemistry_proxy/chemistry_proxy.f90
A	tests/GPU/chemistry_proxy/chemistry_proxy.x
A	tests/chemistry/FLASH/advection/chemistry/Makefile
A	tests/chemistry/FLASH/advection/chemistry/boundaries_mod.f90
A	tests/chemistry/FLASH/advection/chemistry/experiment_mod.f90
A	tests/chemistry/FLASH/advection/chemistry/extras_mod.f90
A	tests/chemistry/FLASH/advection/chemistry/input-x.nml
A	tests/chemistry/FLASH/advection/passive_scalar/Makefile
A	tests/chemistry/FLASH/advection/passive_scalar/boundaries_mod.f90
A	tests/chemistry/FLASH/advection/passive_scalar/experiment_mod.f90
A	tests/chemistry/FLASH/advection/passive_scalar/extras_mod.f90
A	tests/chemistry/FLASH/advection/passive_scalar/input-x.nml
A	tests/chemistry/FLASH/advection/passive_scalar/input-xyz.nml
A	tests/chemistry/FLASH/advection/passive_scalar/ps_move.nml
A	tests/chemistry/FLASH/advection/passive_scalar/ps_rest.nml
A	tests/chemistry/FLASH/advection/profile_plot.py
A	tests/chemistry/FLASH/advection/projection_plot.py
A	tests/chemistry/FLASH/advection/slice_plot.py
A	tests/chemistry/FLASH/homogeneous-patch/Makefile
A	tests/chemistry/FLASH/homogeneous-patch/benchmark/benchmark_equilibrium_curve_plot.py
A	tests/chemistry/FLASH/homogeneous-patch/benchmark/benchmark_patch.sh
A	tests/chemistry/FLASH/homogeneous-patch/benchmark/get_equilibrium.py
A	tests/chemistry/FLASH/homogeneous-patch/benchmark/run.nml
A	tests/chemistry/FLASH/homogeneous-patch/experiment_mod.f90
A	tests/chemistry/FLASH/homogeneous-patch/extras_mod.f90
A	tests/chemistry/FLASH/homogeneous-patch/input.nml
A	tests/chemistry/FLASH/homogeneous-patch/scaling_mod.f90
A	tests/chemistry/FLASH/homogeneous-patch/test_plot.py
A	tests/chemistry/FLASH/standalone/Makefile_standalone
A	tests/chemistry/FLASH/standalone/equillibrium_curve/benchmark/benchmark_equilibrium_curve_plot.py
A	tests/chemistry/FLASH/standalone/equillibrium_curve/benchmark/test_standalone.nml
A	tests/chemistry/FLASH/standalone/equillibrium_curve/equilibrium_curve_plot.py
A	tests/chemistry/FLASH/standalone/test_standalone.f90
A	tests/chemistry/FLASH/standalone/test_standalone.nml
A	tests/chemistry/FLASH/standalone/test_standalone_mod.f90
D	tests/chemistry_FLASH/Makefile
D	tests/chemistry_FLASH/changeE2D.py
D	tests/chemistry_FLASH/chemistry_mod.f90
D	tests/chemistry_FLASH/cons.h
D	tests/chemistry_FLASH/const_rates.F
D	tests/chemistry_FLASH/coolinmo.F
D	tests/chemistry_FLASH/dvode.F
D	tests/chemistry_FLASH/e2d.sh
D	tests/chemistry_FLASH/mol_data.h
D	tests/chemistry_FLASH/non_eq.h
D	tests/chemistry_FLASH/photoinit_ism.F
D	tests/chemistry_FLASH/photoinit_ism_test.F
D	tests/chemistry_FLASH/rate_eq.F
D	tests/chemistry_FLASH/real.sed
D	tests/chemistry_FLASH/real.sh
D	tests/chemistry_FLASH/shield_data.h
D	tests/chemistry_FLASH/test.f90
D	tests/chemistry_FLASH/time_mod.f90
A	tests/cweno5/Plot.py
A	tests/cweno5/cweno5_plot.py
A	tests/cweno5/transport_ledger.py
M	tests/interpolation/in_xyzt/test.f90
A	tests/interpolation/one_d/Makefile
A	tests/interpolation/one_d/test.f90
A	tests/interpolation/one_d/test.yml
M	tests/poisson/static_potential/solver_mod.f90
A	tests/sphere_io/Makefile
A	tests/sphere_io/check_transit.py
A	tests/sphere_io/test.f90
A	tests/sphere_io/test.yml
A	tests/sphere_io/transit/test.yml
A	tests/target_search/Makefile
A	tests/target_search/input.nml
A	tests/target_search/test.f90
A	tests/tilt_owned/Makefile
A	tests/tilt_owned/off.nml
A	tests/tilt_owned/on.nml
A	tests/tilt_owned/test.f90
A	tests/tilt_owned/test.yml
A	tests/vb_sphere/test.py
A	tests/vb_sphere/test.yml
A	tests/volleyball_sizing/Makefile
A	tests/volleyball_sizing/test.f90
A	tests/volleyball_sizing/test.yml
A	utilities/scripts/stall_report.py
A	utilities/scripts/tasklog_save.py
M	utilities/scripts/tycho/batch
A	utilities/scripts/validate.sh
```

</details>
