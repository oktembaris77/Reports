# V2.23 — camera provenance remediation verified

Source dae9629f. Camera intrinsics now derive from the Blender perspective view frame. Four tests matched the Blender projection independently, including lens shift and nonsquare pixels. The acceptance selection passed 167 tests and original seed regression matched 6/6.

The previously cited calibration implementation has been replaced in the current source. Other attributed procedural implementations and full native notice reconciliation remain open. V2.01 and V2.24 remain open. Docker work has not started.
