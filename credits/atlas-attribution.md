# BodyParts3D anatomical surfaces

**BodyParts3D, © The Database Center for Life Science (DBCLS), licensed under CC Attribution 4.0 International.**

- Atlas: https://lifesciencedb.jp/bp3d/
- Current official license and attribution requirements: https://dbarchive.biosciencedbc.jp/en/bodyparts3d/lic.html
- License: https://creativecommons.org/licenses/by/4.0/
- Source compatibility version: 4.3; native original OBJ downloads.

The official archive changed the dataset license to CC BY 4.0 on February 27, 2025. Older pages may still display the preceding license; the current archive license is cited above.

## Changes in this application

Native surface meshes were grouped by coronary structure and converted to indexed web geometry. All surfaces use one common coordinate transform, preserving their spatial relationships:

`site = [(nativeX − 21)/32, (nativeZ − 1245)/32, (−nativeY − 125)/32]`

Site axes: +X patient left, +Y superior, +Z anterior. The native-axis interpretation was checked against chamber and coronary landmarks. Scaling is a display normalization of the source millimeter coordinates. Vertex values are rounded to five decimal places in display units. No vessel centerlines or branch connections were invented. No geometric smoothing or decimation was applied. Surface normals are computed for display shading. Colors, grouping, label anchors, interactive selection, and 2D projections were added by the Coronary Atlas contributors.

The 3D coronary view and 2D projections use the identical indexed triangle surfaces. Submillimeter seams between separately supplied source segments are retained; they are not evidence of an absent vessel segment. Small branch surfaces and the atlas anatomy are not a substitute for patient imaging. The displayed great vessels are partial: ascending aorta, aortic arch, brachiocephalic trunk and left subclavian trunk. The lower left common carotid is not supplied in the selected source set and is not fabricated.

## Included source meshes

| Display group | Native file identifiers |
| --- | --- |
| Left main | FJ2737 |
| LAD | FJ6164 |
| Diagonals | FJ2633–2640, FJ2642, FJ2648 |
| LAD septal perforators | FJ2732–2734 |
| Other LAD anterior/conus branches | FJ2632, FJ2641, FJ2643–2647 |
| LCx | FJ6182 |
| LCx branches | FJ3661–3666 |
| RCA | FJ2723 |
| Right marginal branches | FJ2667, FJ2668, FJ2672, FJ2674, FJ2675 |
| RCA conus branches | FJ2670, FJ2676 |
| RCA anterior ventricular branches | FJ2671, FJ2673, FJ2677 |
| PDA | FJ2692, FJ2695–2700 |
| Posterior ventricular branches | FJ2714–2722 |
| PDA septal branches | FJ2735, FJ2736 |
| Ventricular myocardium | FJ2428 |
| Left and right atrial walls | FJ2438, FJ2439 |
| Ascending aorta and arch | FJ3413, FJ3411 |
| Brachiocephalic / left subclavian trunks | FJ3417, FJ3479 |

The source download includes original OBJ files in `assets/bodyparts3d-heart-source.zip`, an asset manifest with native names, identifiers, hashes and bounds, and the reproducible compiler `scripts/compile-anatomy.py`. Branch groups retain source-defined generic identities; no unsupported D1/D2, OM1/OM2 or PL1/PL2 numbering is asserted.

No DBCLS endorsement of this application is implied. Application code and cine clips have separate licenses.

## Optional thoracic cage (October 14, 2026)

BodyParts3D, © The Database Center for Life Science licensed under CC Attribution 4.0 International. Downloaded from the [official Anatomography backend](https://lifesciencedb.jp/bp3d/), using compatibility version 4.3 component IDs. [Official license](https://dbarchive.biosciencedbc.jp/en/bodyparts3d/lic.html).

The optional rib cage uses 59 native components: left/right ribs 1–12, left/right costal cartilage 1–10, manubrium/body/xiphoid and thoracic vertebrae T1–T12. No rib paths were invented. `assets/bodyparts3d-rib-cage-source.zip` includes original unmodified OBJ files and a manifest with source labels, IDs and SHA-256 hashes. The latest matching sternum components FJ6400/FJ6297/FJ6272 are included once; older duplicate sternum surfaces are excluded.

`compile-rib-cage.py` averages vertices in 2 mm spatial grid cells and drops collapsed/duplicate faces, then applies the exact same common patient-coordinate transform as the cardiac model. This reduces 232,822 original triangles to 113,698 background triangles. No organ-specific translation, rotation or rescaling is applied. The translucent cage is simplified anatomical context; it is not an independently validated diagnostic bone model. It is off by default and appears only in the anatomy inspection panel, never as simulated X-ray attenuation. Native atlas asymmetries and reconstruction limitations remain.
