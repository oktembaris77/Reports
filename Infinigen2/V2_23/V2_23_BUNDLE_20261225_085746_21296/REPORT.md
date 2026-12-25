# V2.23 — Blender bundle evidence

The wheel build embeds revision bf738fd35afe. The Blender source notice at that exact revision explicitly lists MaterialX 1.38.8, OpenImageIO 2.5.11.0, OpenColorIO 2.3.2, OpenEXR 3.2.4, FreeType 2.13.0 and OpenUSD 24.05. This supplies source-level third-party notices for these earlier gaps. It does not constitute a complete per-file bill of materials for the wheel.

Installed asset notices identify studio-world HDRIs as CC0 by Greg Zaal, matcaps as CC0 or public domain, and the datafiles/assets license as CC0. The default Workbench matcap is basic_1.exr in the covered matcap directory. Cycles supplies its own SPDX and license listing. Separately bundled OpenUSD resources need their own match where the notice does not identify a file.

The attribution matrix preserves the revision and source references of the procedural implementations. No direct asset loader was found in the listed implementations. Rights for any adapted tutorial expression remain open. Together with remaining wheel and system notice coverage, this prevents a blanket commercial clearance.

[Blender third-party notices at the installed build revision](https://github.com/blender/blender/blob/bf738fd35afe/release/license/THIRD-PARTY-LICENSES.txt)
