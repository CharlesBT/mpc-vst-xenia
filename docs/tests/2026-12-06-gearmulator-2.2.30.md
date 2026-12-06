# Gearmulator 2.2.30 migration · 2026-12-06

The candidate is based on `9a3b588` with the local source changes in this checkout. Gearmulator is pinned to `451e71abb1bd4c7edb35d7fc7d514456270c7218`. See [source provenance](../../src/VENDORED.md) for the scope of the import.

The XT startup, teardown, lazy allocations, and audio rings retain the MPC adaptations. The host clock still starts on the 24-PPQN grid. It now uses the upstream seek and loop markers without firing a second restart on a seek.

## Local verification

- **Source integration.** The upstream comparison matched the existing DSP56300, mc68k and AsmJit revisions. The Git whitespace check passed.
- **BLD-02 · ARM64 module.** **Pass.** The Linux AArch64 candidate exports only `VSTPluginMain`, requires glibc up to 2.34, and has no RPATH or RUNPATH. Module SHA-256 `3246c4b3cfefd7925ce3c55ad69dc0ee09c6cb3031a7314d4d14b2d2d4bb94d8`.
- **Native checks.** The Windows x64 synthLib suite passed all 14 cases, including host clock, seeks, loop wraps, and resampler latency. The bounce-mode and CPU-topology harnesses passed.

## MPC One Gen 2

**Not run.** The hardware session was deferred. On-device CPU, PSS and playable latency, saved-project recall, and Arrange Bounce to Audio Track (AUD-05) remain to be measured with the exact ARM64 module. For AUD-05, the bounced track must be verified after reopening with the source muted.
