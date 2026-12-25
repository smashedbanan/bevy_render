# bevy_render 0.20.1, patched for ExtractMeMaybe

The `bevy_render` 0.20.1 package as published on crates.io (upstream
[bevyengine/bevy](https://github.com/bevyengine/bevy) commit
`a0577b5c6a7b208719dd761c5c6a7a539e472a97`, path `crates/bevy_render`; see `.cargo_vcs_info.json`),
with this README in place of Bevy's, as the first commit, so that a `[patch.crates-io]` entry takes
its dependencies from crates.io as the published crate does. The commits after it are the changes,
each marked `emm:` in the source, and fixes from upstream `main`, as upstream wrote them and
unmarked. Licensed as upstream: MIT or Apache-2.0 (`LICENSE-MIT`,
`LICENSE-APACHE`).

## Changes

- `prepare_indirect_parameters_build_jobs` makes one indirect-parameters build job per run of
  contiguous batch ranges of a view, phase and mesh class (`join_contiguous`), not one per batch
  set. Each job is a `set_bind_group` and a dispatch in each of bevy_pbr's early, late and main
  `*_build_indirect_parameters` passes for a camera, and in its early and late shadow passes
  (`per_view_shadow_pass`) for a shadow view. wgpu encodes each at `finish` and puts a barrier
  before it, since the passes write `read_write` storage. A sorted phase has a batch set every few draws, so a
  big scene's camera had 4,000-12,000 jobs, each run three times, and they kept the GPU fully busy.
  The build shader reads a job only as `[first_batch_index, last_batch_index)` and each batch's own
  batch set, so a joined job builds the same batches.
  [ExtractMeMaybe#937](https://github.com/smashedbanan/ExtractMeMaybe/issues/937) has the
  measurements.
- `batch_and_prepare_sorted_render_phase` (GPU preprocessing) looks every item of a sorted phase
  up first, then batches them serially in item order as before (`look_up_sorted`). A phase of
  1,024 items or more is looked up in 512-item chunks on the `ComputeTaskPool`, each task writing
  its chunk of a list sized up front, in a scope that waits without running the pool's other
  tasks (`scope_with_executor(false, ..)`): with `scope`, or Bevy's `par_chunk_map_mut`, the
  waiting thread ran unrelated tasks inside this system. Each lookup is
  `GetFullBatchData::get_index_and_compare_data`, which for meshes is a few cache misses into big
  hash maps (the mesh instances, and before the per-mesh table below, the mesh allocator's slab
  map four times, once an element class), so a big transparent phase spent most of the system
  waiting on them one at a time. The function and `SortedRenderPhasePlugin` now need
  `SystemParamItem<GFBD::Param>: Sync` and the compare data `Send`. On Streets the system's mean
  went from 3.98 to 1.80 ms a frame with `scope`, and its median to about 1.07 ms with this and
  the per-mesh table.
  [ExtractMeMaybe#1209](https://github.com/smashedbanan/ExtractMeMaybe/pull/1209) has the
  measurements.
- `MeshAllocator` keeps every allocated mesh's `MeshSlabs` in a table by mesh
  (`slabs_by_mesh`), updated where `free_meshes` and `allocate_meshes` change `key_to_slab`.
  `mesh_slabs` and the metadata, vertex, index and morph target slices read it: one lookup a
  mesh, where `key_to_slab` takes one a mesh and element class, four for `mesh_slabs`. The sorted
  batching above and the draws (`SetMeshBindGroup`, `DrawMesh`) look meshes up for every item
  every frame; on Streets these lookups were about 6.7 ms of CPU a frame, two thirds of it in
  `mesh_slabs`. In debug builds `mesh_slabs` asserts the table agrees with `key_to_slab`; the
  slices read the table directly, so that debug builds don't pay the assertion's four lookups a
  slice. Allocations staged through `MeshAllocator`'s `DerefMut` to the slab allocator bypass the
  table: nothing does that in Bevy or ExtractMeMaybe.
- A system's command encoders are finished on the `ComputeTaskPool` from the moment the system
  ends (`impl Drop for RenderContext`), not all at once in `PendingCommandBuffers::finish` after
  the whole graph has run: each pending encoder becomes a `PendingCommandBuffer::Finishing` task,
  and `finish` blocks on them after its scope, so the buffers keep their order and the submission
  is the same. A pool of fewer than two threads, or a system that panicked, leaves the encoders for
  `finish`'s scope, as before. wgpu defers a render pass's encoding to `CommandEncoder::finish`,
  and the graph's systems are chained, so a finish on the system's own thread (tried first)
  lengthened the chain: Streets -8 to -15% FPS. A task of its own leaves the chain at once and the
  finish overlaps the systems after it; `finish` then waits only for what is still running.
  `RenderContext::add_command_encoder` hands an unfinished encoder over in order, for a system that
  records on the pool, as ExtractMeMaybe's transparent pass does. With that pass recording every
  run on the pool, Streets gained 8.6, 6.3 and 2.5% FPS (wide, indoor, shadow), Customs 2.4, 5.8
  and -1.9%, Factory 1.2, 5.2 and 1.9%, within a few points of run-to-run noise.
  [ExtractMeMaybe#1219](https://github.com/smashedbanan/ExtractMeMaybe/pull/1219) has the
  measurements.
- `.cargo-ok` is not tracked. The first commit carried it from the unpacked package, but it is not
  part of the published crate: it is cargo's mark of a finished unpack, which cargo writes into its
  own checkout of this repo.

## Backports from upstream main

Commits from bevyengine/bevy `main` after the 0.20 branch, each applied to this crate with
`git format-patch --relative=crates/bevy_render` and `git am`, its upstream author kept. Only
bevyengine/bevy#25708 needed a change for 0.20.1 (below).

- bevyengine/bevy#25816 (`7c82c4c2`): `DirtySpecializations` finds last frame's pending
  specialisations and queueings by main entity among this frame's visible entities. 0.20.1 kept
  the render entity a mesh had when it went pending, so a mesh whose render entity changed while
  it stayed visible, as adding a component that requires `SyncToRenderWorld` does, lost its
  pending specialisation. Queueing now drops a pending mesh that is no longer visible, as
  specialisation already did. smashedbanan/bevy_pbr carries the related bevyengine/bevy#25815.
- bevyengine/bevy#26473 (`ea068131`, its `maths.wesl` half): `pow5`, a `pow(x, 5.0)` that takes a
  negative `x`, which smashedbanan/bevy_pbr's Schlick Fresnel calls; the rest of the commit is
  there.
- bevyengine/bevy#25708 (`a4caf9f0`, as its 0.20 backport bevyengine/bevy#27126 has it, not merged
  upstream yet): `DirtySortKeys` holds the entities whose `GlobalTransform` changed this frame, and
  `SortedRenderPhase::get_main_mut` finds a retained item by its main entity. smashedbanan/bevy_pbr
  has the other half, which moves the sort centre of a transparent mesh that moved, and lists the
  moved meshes without `extract_dirty_sort_keys`' scan of every mesh. The backport also takes one
  line of bevyengine/bevy#26020 (`05afffdd`), in `render_resource/atomic_pod.rs`: `impl_atomic_pod`
  accepts a trailing comma after a field's setter, which the backport's `bevy_pbr` half writes and
  doesn't build without. Its `bevy_sprite_render` half, the same fix for `Transparent2d`, is not
  taken: that crate isn't forked, and ExtractMeMaybe draws no 2D meshes.
- bevyengine/bevy#26095 (`9f671713`, its `bevy_render` half): `clear_scene_unpacking_buffers` drops
  every view's bin unpacking jobs with the metadata they index into. 0.20.1 cleared a view's jobs
  only as it wrote new ones, so a view that stopped drawing a phase, as a camera does once its
  prepass is taken off, kept its last jobs and ran them each frame on other jobs' metadata.
  smashedbanan/bevy_pbr has the other half, which clears the bind groups made for the jobs.
