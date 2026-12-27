# HF3.7G.1 — source audit (25 Dec archive)
- room/room.py:716–813: custom asset keys drive table choices; seating retry does not enforce exact counts. 847–889: room creation precedes seating; separate RNG streams already exist and should be reused.
- room/sofa_setup.py:600–610: random sofa count, local placement, batch culling. 469: random side-table count.
- room/livingroom_seating.py: retry_seating_group accepts a seating-only fallback after TV failure. Required TV must disable that fallback in the future explicit request path only.
- setup_utils.py:213–247: retry_place returns None on exhaustion; existing collider set is not extended until batch processing. Global solver must reconsider earlier placements.
- placement/object_controls.py: apply_object_controls counts exported records after generation, raises on mismatch. This is validation, not constraint solving. Preserve lock and collision checks.
- room/bed_setup.py:392: random bed count. kitchen_setup.py:441–459: random module and sink counts. Dining, office and bathroom use composite groups; individual category identities must survive group creation.
- room/room.py:987–1013, 1070–1075, 1172–1179, 1423–1433, 1556–1562, 1707–1715: native semantic groups provide starting category labels. Aggregate groups and helpers must not count as individual furniture.

New requirements.py is deliberately isolated: no changes to existing generation, no claim of enforced placement. Registry is initial, not exhaustive; anchor and relation metadata are descriptive. Next stage must map actual factories, dependent groups, locked objects and native metadata, then integrate the explicit request path. No Blender execution in this stage.
