# RDNA1 mip-cache pressure experiment

This opt-in experiment targets VRAM residency stalls without changing requested texture levels, draw calls, shaders, resolution or presentation. It limits only the unused, zero-user kept mip cache through its existing LRU retirement mechanism. A freed allocation may leave its heap resident, and extra reloads may hurt streaming; neither a performance gain nor visual equivalence is established yet.

## Controls

In launcher Advanced > More variables, append semicolon-separated variables to the existing settings. `LARP_BENCHMARK_INTERVALS=1` logs ordered title-present intervals (microseconds) and unused kept mip cache bytes. `LARP_KEPT_MIPS_PRESSURE_MB=256` applies a 256 MiB limit to that cache when reported VRAM use reaches the existing budget target. The new policy is disabled when the variable is absent. The existing `LARP_KEPT_MIPS_MB` fixed limit remains authoritative if smaller. The pressure limit is checked at the existing trim cadence. No quality or safety defaults are changed.

## Build and test

Build with `cargo build --release -p larp` on Windows using the repository's documented MSVC/SDK prerequisites. Use a separate copy of the compatible release installation; replace its bin/larp.exe with the built executable, preserving the original installation. Use the same executable for all three modes. Warm the pipeline cache, then start each measured run from the same save, same route, same camera, same graphics settings, and comparable background conditions. Keep frame generation off and all existing quality settings unchanged. Wait for pipeline compilation before measuring. Leave automatic texture safety enabled; reject any run where it changes quality. Stop if device removal or sustained severe paging occurs.

- A: `LARP_BENCHMARK_INTERVALS=1` (neither cache cap set).
- B: `LARP_BENCHMARK_INTERVALS=1;LARP_KEPT_MIPS_MB=256` (existing fixed cap).
- C: `LARP_BENCHMARK_INTERVALS=1;LARP_KEPT_MIPS_PRESSURE_MB=256` (new pressure-only cap).

Preserve any unrelated overrides identically; do not set both caps during this experiment. Repeat in alternating order at least three times per mode; use a 120-second busy outdoor traversal and a separate steady view. Save play.log and play-out.log after each run before launching again. Record same-view screenshots and streaming transitions. Compare frame count divided by total interval time, slowest 1% mean interval converted to FPS, p95/p99 and max frame interval, long-frame count, GPU memory budget/use, unused cache bytes, paging warnings, CPU/GPU utilization, system memory and crashes. Analyze only gameplay windows, not startup/menu/load screens. Do not aggregate window percentiles as though they were individual frames. Run costly profiling separately from timing runs.

The candidate must outperform both the unchanged policy and existing fixed cap reproducibly, or demonstrate a clear cache-reuse advantage without regressions. If the unused cache never reaches the candidate cap, it cannot explain the observed stalls. Reject visible missing textures, delayed texture detail, increased dropped draws, instability or other visual regressions. Test long sessions and a higher-VRAM configuration before proposing a default change. The new policy remains opt-in pending actual hardware validation.
