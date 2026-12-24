# V2.21 — PASS

Source commit 05ce3772

Four logical CPUs, 5.8 GiB WSL RAM. Seeds 0–5, validated living-room JSON. All 24 layouts passed physical validation and matched the serial JSON per seed.

| Workers | Threads per worker | Elapsed seconds | Peak sampled child RSS MiB |
|---:|---:|---:|---:|
| 1 | 4 | 165.391 | 831 |
| 2 | 2 | 89.909 | 1464 |
| 4 | 1 | 83.024 | 2812 |
| 6 | 1 | 79.96 | 4420 |

Seed 3 profiling identified small-object decoration (16.58 s cumulative) and Blender view-layer updates (13.32 s self time). These timings can overlap. Profile output matched batch JSON.

The first cProfile wrapper reached Blender's fast process exit before writing stats. The repeated profile saved stats before teardown. The runner rejected duplicate seeds and existing output, and returned failure for two intentionally invalid jobs.
