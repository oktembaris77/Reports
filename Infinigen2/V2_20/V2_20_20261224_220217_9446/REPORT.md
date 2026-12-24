# V2.20 — PASS

- Source commit: 818eabe8
- Pytest: 35 passed, including JSON/NPZ pose equivalence and GLB references.
- Seed 5 custom bedroom storage: four visible instances, layout validation PASS.
- Automatic and configured polygon openings: six automatic and two configured records verified, including configured locks.
- JSON-only and JSON plus Blender export produced byte-identical layout.json.
- Original seed 0–5 regression: 6/6 PASS.
- Seed 5 paired measurements: 23.53 s / 681400 KiB JSON, 23.35 s / 697300 KiB JSON plus Blender. This pair does not establish a speedup.
