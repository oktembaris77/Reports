# Independent engine commercial license findings

| Disposition | Findings and action |
|---|---|
| Suitable under documented terms | BSD-3-Clause Infinigen source and permissive package-level terms in DEPENDENCY_DISPOSITION.md. Keep applicable copyrights, license texts and disclaimers. The default room path constructs meshes and material nodes from source. Source licensing and redistribution of every embedded input are distinct questions. |
| Restricted | Installed bpy has GPL metadata and Blender documents GPL-sensitive distribution of integrations using its Python API. Commercial operation is permitted under the applicable license. A hosted process and delivery of a worker image have different obligations. certifi and tqdm include MPL terms for covered files. OpenCV bundles Qt and media components. SciPy and NumPy bundle native runtimes, Shapely bundles GEOS, and Pillow and Matplotlib bundle codecs or fonts. Audit each shipped file against its own notice and corresponding-source requirements. |
| Excluded | Project-owner policy excludes SSR and 3D-FRONT code, models, rules, statistics, datasets and assets. No installed package was established to forbid all commercial use. An imported asset with verified noncommercial or no-redistribution terms must be excluded from customer delivery requiring those rights. |
| Uncertain | The installed Cython inventory has Apache-2.0 metadata but lacks an installed notice file. Tutorial acknowledgments in certain materials, foliage and camera projection are provenance leads. Verify whether code or assets were reused. Imported GLBs, other model files, locked scenes and caller GLB URIs require their own provenance. Native artifact and bundled-content reconciliation remains incomplete. |

No blanket dependency removal is justified by the current evidence. Preserve the Blender worker for the existing generator. If a future proprietary distribution cannot satisfy a component license, isolate the delivery boundary or replace the component before shipping. Exclude unverified imports from a transferable catalog until rights are documented. Replace copied tutorial material where the required rights cannot be verified.

Sources: [Blender license](https://www.blender.org/about/license/), [Blender distribution FAQ](https://www.blender.org/support/faq/), [Mozilla MPL FAQ](https://www.mozilla.org/en-US/MPL/2.0/FAQ/).
