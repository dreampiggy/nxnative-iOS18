# iOS 18 / Metal 3 performance capture

This branch adds diagnostics, not a rendering optimization. It uses the same
resource declarations, shader inputs, tracked hazards and draw order with or
without logging. Keep the system Graphics HUD disabled on iOS 18; see the
[iOS 18 device notes](ios18.md#device-findings).

## Capture a repeatable scene

1. Use a diagnostic build (`DM_METAL3=1`, without `DM_PLAYER_BUILD=1`). Record
   the commit, device, iOS version, game/update and scene. For Animal Crossing,
   distinguish the opening movie, loading into the island, and moving around
   after load. Use the same save, camera route and display settings each run.
2. Take a baseline with no new flags. Once warm, capture 20–30 seconds in
   Instruments using Game Performance / Metal System Trace. If possible keep
   one cold sample separately. Use frame duration and GPU idle gaps, not only
   the FPS average.
3. Add `DM_NVN_METAL3_PERF=1` to `Documents/env.txt` and restart. Repeat the same
   scene and save the device log. Compare frame time against the uninstrumented
   run. Use `DM_NVN_CPUPROF=1` or `DM_NVN_PASSDUMP=<frame>` on separate runs if
   needed; pass dumping is for structure, not baseline frame times.

Each active encoding thread logs one `[metal3-perf]` summary about every two
seconds when it next declares the conservative fallback set. Counts are per
window and per thread, not per frame. Reflected declarations (including the
present read set) are excluded from batch/size totals. `resources` counts
entries across fallback batches, not unique allocations or bytes resident.
`first`, `registry`, and `binding_reset` classify attempts, including
`empty_batches`; a binding reset takes precedence over a registry change.
`declare_cpu_ms` is elapsed host time in the fallback declaration path,
including the snapshot and Metal call, not GPU time. Binding counters count
native writes/reuses through the table adapter and non-null buffer lookups.

## Use the evidence to choose a change

- Large repeated fallback batches or GPU waits between independent passes:
  test complete per-encoder read/write sets first. Keep the broad fallback for
  dynamic or unknown inputs, and keep tracked hazards and resource lifetimes.
- High replay CPU with the GPU idle: compare binding writes/reuses, then test
  per-slot invalidation, set-bit iteration, or caching buffer+offset lookups.
- High GPU time and many short passes: check pass-end reasons and attachment
  load/store traffic before changing shader math. Repeated compile waits on
  first use need a separate cold-start experiment.
