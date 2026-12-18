# Coronary cine attribution

## Published distal RCA comparisons

The comparison viewer pairs the selected simulator recording with original figures from other patients. The source annotations apply only to the published images. No comparison changes the model angles or the recording's branch coordinates. The two LAO recordings from Aquilina et al. have no source labels for PDA or PLV. No independent adjudication of those two recordings was located.

- Chen et al. *Direct subxiphoid pericardioscopic visualization of epicardial ventricular tachycardia mapping and ablation*. Heart Rhythm O2, 2022. [Figure 2, panel B](https://pmc.ncbi.nlm.nih.gov/articles/PMC8859809/#fig2). DOI 10.1016/j.hroo.2022.01.001. © 2022 Heart Rhythm Society. [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/). pmc8859809-2.jpg is the complete unmodified figure. The viewer starts zoomed in on the lower right LAO angiogram. The full figure includes surgical images.
- Veeraraghavan et al. *The Missing Coronary: A Case Series of Inferior Wall Myocardial Infarction Due to Coronary Anomalies*. Cureus, 2024. [Figure 6](https://pmc.ncbi.nlm.nih.gov/articles/PMC11343326/#FIG6). DOI 10.7759/cureus.65288. © 2024 Veeraraghavan et al. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). pmc11343326-6.jpg is the unmodified figure. This AP cranial example after intervention illustrates anomalous supply to the circumflex territory.

## Simulator recordings

Angiographic clips: Aquilina O, Grech V, Felice H, Debono J, Fenech A.
*Normal adult coronary angiography.* Images Paediatr Cardiol. 2006;8(2):1–16.
© Images in Paediatric Cardiology.

Source: https://pmc.ncbi.nlm.nih.gov/articles/PMC3232562/
License: Creative Commons Attribution-NonCommercial-ShareAlike 3.0 Unported.
https://creativecommons.org/licenses/by-nc-sa/3.0/
Legal code: https://creativecommons.org/licenses/by-nc-sa/3.0/legalcode

Clips are unchanged; filenames were shortened. Use is noncommercial with
attribution and applicable ShareAlike conditions. No endorsement is implied.
They are examples from real patients, separate from the atlas teaching model.

| Local file | Article figure | Recorded projection |
| --- | --- | --- |
| l-laocran.mp4 | 15 | LCA LAO 45°, cranial 20° |
| l-laocaud.mp4 | 17 | LCA LAO 45°, caudal 30° |
| l-apcran.mp4 | 18 | LCA PA 0°, cranial 30° |
| l-raocran.mp4 | 19 | LCA RAO 35°, cranial 20° |
| l-raocaud.mp4 | 20 | LCA RAO 35°, caudal 30° |
| r-lao.mp4 | 22 | RCA LAO 45°, neutral tilt |

| Local file | Article figure | Recorded projection |
| --- | --- | --- |
| l-raocaud20.mp4 | 12 | LCA RAO 20°, caudal 20° |
| l-rao10.mp4 | 13 | LCA RAO 10°, neutral tilt |
| l-raocran10.mp4 | 14 | LCA RAO 10°, cranial 20° |
| l-lao45.mp4 | 16 | LCA LAO 45°, neutral tilt |
| r-pa.mp4 | 23 | RCA PA 0°, neutral tilt |
| r-rao.mp4 | 24 | RCA RAO 30°, neutral tilt |
| r-laocran.mp4 | 25 | RCA LAO 45°, cranial 20° |

## Poster frames

For figures 15, 17–20 and 22, the corresponding `.jpg` files are still frames extracted at 55% of each clip’s duration for the player poster. Frames were encoded as JPEG with no annotations or anatomical edits. They retain CC BY-NC-SA 3.0 and the above attribution.

## Three additional recorded views

Ivan Kruzhilov, Ivan Bessonov, Mikhail Panasiuk, Iuliia Iarkova, Ruslan Utegenov, Artem Shadrin, Maksim Kashtanov, Stanislav Sapozhnikov, Dmitrii Marchak, Alexey Frolov, Ivan Poddiakov, Stepan Botman, Pavel Blinov and Andrey Savchenko. Coronary Angiography SYNTAX dataset, main cohort. https://huggingface.co/datasets/MesserMMP/coronary-angiography-syntax/tree/bfd0797ab5c91f94e08e84b11110af064ec9b0b8
Creative Commons Attribution 4.0 International. https://creativecommons.org/licenses/by/4.0/

Only pixel data from the original anonymised DICOM sequences was encoded into H.264 MP4. All frames are retained in order at 512 × 512 and 15 frames per second. JPEG posters use the middle frame. There is no rotation, mirroring or anatomical editing. These are examples of projections. No diagnostic classification or endorsement is implied.

| Local file | Projection | Source file | Frames |
|---|---|---|---:|
| l-apcaud.mp4 | LCA RAO 0.87°, caudal 28.59° | chunk2 / IM-2086-0068-0001.dcm | 64 |
| r-lao30.mp4 | RCA LAO 29.90°, cranial 0.15° | chunk4 / IM-0612-0035.dcm | 35 |
| r-laocaud.mp4 | RCA LAO 42.85°, caudal 9.97° | chunk5 / IM-0959-0053.dcm | 46 |

Source paths, SHA-256 hashes of the DICOM files, frame counts, cine rates and the primary and secondary positioner angles from (0018,1510) and (0018,1511) are in atlas/cine-sources.json. Angle signs follow https://dicom.nema.org/medical/dicom/current/output/chtml/part03/sect_C.8.7.5.html. These three recordings have their own licence. The noncommercial conditions on the Aquilina material still apply to the collection.

## Teaching overlay

The optional moving labels in Coronary cineangiography are additional annotations for this atlas. They are separate from the original recordings and any text embedded in them. The annotations for the journal clips follow CC BY-NC-SA 3.0 as above. The DICOM-derived annotations follow CC BY 4.0 as above.

Each entry in atlas/tracks.json is keyed to the local MP4 and the label in the film. Points are zero-based pixel centres from the top left, in presentation order at 12 fps for the journal and 15 fps for the DICOM sequences. Each visible point was chosen on that recording and refined locally from image intensity. Nulls omit the pointer when contrast is poor. The points identify a segment of the named vessel. They do not track a specific tissue point, stenosis or lumen boundary. The 3D heart is a different subject. Training use only, pending independent review by an interventional cardiologist.

Eight left coronary views include selected diagonal or obtuse marginal branches. The straight and cranial LAO 45° right coronary films include the posterior descending artery (PDA) and posterolateral ventricular branch (PLV). A note beside the label controls explains that PDA and PLV are inferred from the anatomy. Both need specialist confirmation. The source films do not independently label those vessels. Other views omit branches where origin, overlap or contrast limits identification.

The model shares the vessel or branch group colour via atlas/cine-vessels.js. D1 and D2 follow the numbering in the selected film and highlight the model’s diagonal group. OM highlights the circumflex branches, PLV highlights the posterior ventricular branches and PDA highlights the atlas PDA. These group highlights cannot establish branch identity in a different patient.

For review, pause and scrub each run, compare the ring centre with the opacified vessel and verify its origin and course across adjacent frames. Recheck every point after any change to source media, cropping, timing or frame order. The automated tests verify software alignment and media identity, and cannot establish anatomical correctness.
