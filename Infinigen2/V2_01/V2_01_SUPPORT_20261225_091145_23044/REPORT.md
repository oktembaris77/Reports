# V2.01 — furnished-house support regression

Source daee3d50. Before the fix 257 of 362 decorations passed the five-point probe. Furnished houses now use the existing stricter small-object support option. It records the support and rejects candidates using the existing 0.012 m placement threshold. The default for other callers is preserved.

Seeds 3, 17 and 29 verified seven rooms, 247/247 retained decorations, 8/8 mounted fixtures and 8/8 doorway approaches. No primary mesh fell outside its room. The six raw pair contacts were the previously documented bed and pillows with the mattress and furniture with rugs. The synthetic test accepts contact and rejects the floating control. The full per-rule caller and failure-path inventory remains open.
