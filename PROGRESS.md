# fem_web_viewer — progress

## What it is
A static website for sharing interactive 3D animations of FEM results. A Python exporter
(`exporter/export_case.py`) turns a VTK time series (FEBio `model.*.vtk`, ParaView `.pvd`, …) into a
compact binary bundle under `site/cases/<name>/`; a three.js page (`site/viewer.html`) plays it in the
browser with orbit/zoom, a timeline, scalar colormaps, clip planes, part toggles and screenshots.
Published from the public repo https://github.com/nmanthatis/fem-web-viewer to
https://nmanthatis.github.io/fem-web-viewer/ (GitHub Actions deploys Pages on every push to main).
Day-to-day instructions are in `USAGE.md`; the full reference is `README.md`.

## Rules
See `CLAUDE.md`: exported frames are always evenly spaced in solution time (never `--raw-steps` for
published cases); FEBio VTK files are reference coordinates + `displacement`, warped by the exporter.
FEBio runs use mm / kPa / mN / s / kg, so all stress fields are in kPa.

## What works (as of 2026-10-16)
- Presets: `--preset echo_valve` (`exporter/presets/echo_valve.json`) gives every echo-valve variant the
  same fields, parts, chordae rods, 100 frames, group `Echo valves/D-02-S-03-b`, colour defaults and
  two camera poses relative to the bounding box: **start pose** = atrial (surgeon's) view centred on
  the annulus, **thumbnail pose** = the same atrial view (user's choice; a ventricular oblique was tried first). "Reset view"
  returns to the start pose; `make_preview.py` renders from the thumbnail pose (`pose=thumb`).
- Viewer "Copy view" button → link with `cam=` (9 numbers), field, cmap, `range=`, frame, hidden
  parts, clip planes. Gallery groups nest with `/` (section + sub-heading).
- Export: linear-time resampling (`--frames N`), part filtering and naming, tensor invariants
  (vm / trace / p1), decimation, AES-GCM encryption (`--encrypt`), FEBio discrete elements (chordae)
  as rods (`--lines Chordae --line-radius r`), per-case view defaults
  (`--default-field/--default-cmap/--default-range`, stored as `defaults` in `meta.json`).
- Viewer: everything above plus instanced-cylinder rods, URL state (field, cmap, clip planes, hidden
  parts incl. `hide=rods`, frame, `zoom=`, `ui=0`), transparent-background PNG screenshots,
  light/dark theme.
- Link previews: `exporter/make_preview.py <name>` renders `preview.jpg` (Open Graph card),
  `preview.gif` + `preview.mp4` (animation, 800 px) and a share page `site/cases/<name>/index.html`
  that carries the OG tags and forwards into the viewer. Share `…/cases/<name>/` in chats; attach the
  GIF/MP4 for motion (chat apps only show static cards). Gallery cards show the thumbnail, GIF on hover.
- `publish.sh` stamps local JS/CSS references with a version on every publish (fixed a stale-cache
  "Could not load case" error on 2026-10-15).

## Published cases (both public, no passphrase)
- **Clip in RV** › `clip_rv4mmHg` — `biv_valve_pipeline/runs/01_clip_rv4mmHg/vtk_by_time/model.*.vtk`
  (65 solver files → 40 frames, 0–0.2455 s), stress + Lagrange strain, parts 0–6 named (part 7 =
  97 non-surface cells, dropped), 33.9 MB. Default view: stress vm, viridis, 0–80 kPa; start + thumbnail pose = atrial view down the tied
  annulus (absolute camera in meta.json: valve z axis, up = valve +y rotated by the 82° rz of
  `coupling.json`, annulus centroid = ring_centroid_raw + translation). Was encrypted
  until 2026-10-16 (re-exported plain at the user's request).
- **Clip in RV** › `septal_clip_rv4mmHg_midplane` ("Septal-aligned valve + clip in BiV, RV 4 mmHg") —
  `biv_valve_pipeline/runs/03_septal_clip_rv4mmHg_midplane/vtk_by_time/model.*.vtk` (51 solver files → 40 frames,
  0–0.224 s, where the run ends), valve at ann_rz 140.7° (septal leaflet on the septum) on the septal-aligned 3 mm wall,
  roller plane at mid height. Same fields, parts and default view as `clip_rv4mmHg`; atrial start pose with up rotated
  by 140.7°. 33.8 MB, preview rendered. 2026-11-10.
- **Echo valves / D-02-S-03-b** › `echo_tv_D-02-S-03-b_t0032` ("Baseline chordae (t0032)") —
  `valve_in_febio/runs/echo_tv_realvalves/chordae_D-02-S-03-b/mech_cusp_pm/pareto_search/rerun_t0032_allframes`
  (2017 steps → 100 frames, 0–0.1 s; 20 mmHg ramp 0–0.05 s then hold). Leaflets (part 0) + 49 chordae
  as gray rods r = 0.07 mm; displacement, stress, Lagrange strain, shell thickness; 8.9 MB. Default
  view: stress p1, coolwarm, 20–70 kPa. Matches the user's ParaView macro (warp by displacement,
  quads only, smooth normals).

- **Echo valves / D-02-S-03-b** › `echo_tv_D-02-S-03-b_belly_col0PM4_clamped_p23` ("Belly chordae + PM4, clamped
  annulus, 23 mmHg (identification valve)") — `stiffness_from_image/runs/pm_viewer_echo_clamped_p23_x0`
  (12 solver frames at 0.01 s -> 100 frames; uniform neo-Hookean G 29.5 kPa, t 0.6725 mm, 82 chordae rods). 2026-11-04.
- **Echo valves / D-03-S-02** › `echo_tv_D-03-S-02_t0043` ("Rule-based chordae, Pareto trial 43 (closes)") —
  `stiffness_from_image/runs/pm_viewer_echo_D-03-S-02_t43` (12 frames -> 100; 49 chordae; 20 mmHg). 2026-11-04.
- **Echo valves / D-07-S-01** › `echo_tv_D-07-S-01_t0046` ("Rule-based chordae, Pareto trial 46 (does not close)") —
  `stiffness_from_image/runs/pm_viewer_echo_D-07-S-01_t46` (11 frames -> 100; 47 chordae; 20 mmHg). 2026-11-04.
- **BiV walls from the OCS valves** (2026-11-13; published public, no passphrase, at the user's request): three static
  cases, solid geometry only (no mesh), one frame, no fields; parts LV endocardium / RV endocardium / pulmonary trunk
  lumen / outer wall, annulus as a rod ring (r 0.25 mm). Source = each build's `checkpoint_solid.cub5` (wall solid
  after all booleans, before the annulus imprint) in `biventricular/biv/biv_v2/output/runs/`:
  `biv_wall_ocs12_diseased` <- `2026-10-08_1117_diseased-septal-singletool-3mm` (the approved 3 mm wall);
  `biv_wall_ocs13` <- `2026-11-13_1405_wavetest-ocs13-flat1.0` (wedge floor 1.0, healthy-size RVOT placement);
  `biv_wall_ocs14` <- `2026-11-11_1656_ocs14-var-diseasedseptal-lv32.0` (wedge floor 0.8, OCS12-diseased RVOT
  placement; the 1650 build with the healthy-size placement lost the trunk). OCS13/OCS14 solids do not mesh yet.
  New tooling: `exporter/cubit_solid_to_vtu.py` runs `exporter/cubit/solid_facets.py` in Cubit batch to tessellate
  each surface and assign it to the nearest of the build's *_ref volumes (flat cut faces and the wedge outer skin go
  to the outer wall), and writes a .vtu with part_id + optional annulus line cells; then `export_case.py X.vtu
  --parts 0,1,2,3 --lines Annulus --line-parts 9 --line-radius 0.25 --default-field none`, then
  `exporter/annulus_camera.py NAME` (start + thumbnail pose straight down the annulus best-fit-plane normal from the
  atrial (+z) side, frame centred on the projected model and fitted to 16:9; user's choice 2026-11-13) and
  `make_preview.py NAME --frames 1`.
- **Common orientation (2026-11-13, user):** every BiV case, walls and clip-in-RV runs alike, opens and previews with
  the septal leaflet's centre (arc midpoint between its commissures, `geom_core.septal_alignment_rz`) at the top of
  the screen, looking down the annulus from the atrial side. Septal-aligned builds (both OCS12 septal cases, OCS13,
  OCS14) have the septal midpoint at 180 deg about the annulus centroid -> `--up-vec=-1,0,0`; `clip_rv4mmHg` (ann_rz
  82) has it at 121.29 deg -> `--up-vec=-0.5194,0.8545,0`. Walls: `annulus_camera.py NAME --up-vec=...`. Clip cases
  have no ring rods, so the OCS12 annulus (`pins/valve_diseased_deck/00_VALVE.inp` Annular_Nodes) is placed with each
  run's `coupling.json` (Rz about ring_centroid_raw, then + translation) and passed as `--ring-json`; they then get
  the same framing as the walls (centred on the whole model, fitted to 16:9). Pass the vector with `=` (a leading
  minus is read as a flag otherwise). All five previews re-rendered. (`--keep-pose` exists to rotate only screen-up.) Annulus rings: `rv_wedge_rings.build_rv_wedge_rings(...)['inner'][3]` with each run's
  params.json knobs.
- **Echo valves / D-03-S-02** › `echo_tv_D-03-S-02_t0043_fan5_L3` ("Fan chordae (5 branches, 3 mm), trial 43") —
  `stiffness_from_image/runs/fan_D-03-S-02/L3` (12 frames -> 100; 49 trunks + 245 branches = 294 rods; 20 mmHg). 2026-11-05.
  All three: same `echo_valve` preset and default view as the baseline case; previews rendered.

- **PMs on the RV endocardium (tips fixed in space)** › `pm_ocs13_pm3split_rv4mmHg` (run 23), `pm_ocs14_pmsnap_rv4mmHg`
  (run 24), `pm_ocs14_pm3free_rv4mmHg` (run 25) from `biv_valve_pipeline/runs/2x_*` (51 frames -> 40, chordae as rods 0.07,
  stress + Lagrange strain, public). Septal-up atrial pose via `annulus_camera.py --ring-json` (valve AnnularNodes from the
  deck) `--up-vec=-1,0,0`; previews rendered. 2026-11-16 (user request).

- **Clip release (standalone OCS14)** › `clip_release_ocs14_damp1` — `biv_valve_pipeline/runs/44_ocs14_inplace_round3_js/w0.2_damp1`
  (60 solver files -> 40 frames, t 0-0.374), the furthest in-step release run (springs to ground, log k ramp from 1e4 at t 0.26,
  damper c 1, ERROR at 0.377). Parts 0-5 named (Ground body and chordae cells dropped; chordae as rods 0.07). Stress 0-80 kPa
  (as clip_rv4mmHg). Atrial pose with the septal leaflet up via `annulus_camera.py --ring-json` (deck AnnularNodes)
  `--up-vec=0.6239,0.7814,0.0156`. 2026-11-17 (user request).

- **Clip in RV: chordae added, "saw-teeth" diagnosed** (2026-11-17, user request) — `clip_rv4mmHg` (run 01) and
  `septal_clip_rv4mmHg_midplane` (run 03) now show the 97 chordae as rods (r 0.07). Their VTK frames
  (`vtk_by_time/model.*.vtk`) are no longer on disk, so they could not be re-exported: the rods were added to the
  published bundles with the new `exporter/add_lines_from_feb.py` (DiscreteSet `Chordae` from each run's `model.feb`;
  the 97 leaflet ends match leaflet surface vertices of frame 0 to 5e-5 mm, the 7 tips of `PapillaryNodes` (zero
  displacement in the deck) are appended at their deck coordinates). Same layout as `export_case.py --lines`; camera,
  title, description, group, parts and colour defaults unchanged; previews re-rendered. The **saw-teeth** along the
  annulus are not chordae and are not an export error: they are the old 3 mm diseased wall's own mesh (part 6), whose
  384 imprinted annulus nodes are fanned to the coarse wall nodes by sliver triangles (median edge ratio 7 vs 1.1
  elsewhere) and carry 15-22 kPa against ~1 kPa on the rest of the wall, so each fan renders as a light tooth. Visible
  in a wall-only render, absent in a leaflet-only render; the OCS13/OCS14 walls (edge ratio 1.7) do not show them.
  The rods do not remove them; options left to the user (hide the wall, a separate wall colour range, or a remeshed
  wall annulus band).
- **PMs on the RV endocardium (lowered tips, fixed in space)** › `pm_ocs12_lowered_fixed` (run 54, deck of run 06,
  tips of run 51 r3), `pm_ocs13_lowered_fixed` (run 55, deck of run 23, tips of run 52 r3), `pm_ocs14_lowered_fixed`
  (run 56, deck of run 25, tips of run 53 r1) from `biv_valve_pipeline/runs/5x_*_lowerpm_fixed` (50/51/51 frames -> 40;
  run 54's last frame is t 0.098). Same recipe as runs 23-25: stress + Lagrange strain, parts 0-3 (P/A/S leaflets,
  BiV wall), chordae rods 0.07 (97/84/65), septal-up atrial pose (`annulus_camera.py --ring-json` deck AnnularNodes
  `--up-vec=-1,0,0`, checked for all three), previews rendered. Rod ends checked: leaflet ends on leaflet vertices,
  tip ends at the deck PapillaryNodes at t 0 and at `pm_fixed_lowered.json` to_xyz from t 0.02 (5e-5 mm). Leaflet
  pressure 3.06 kPa for OCS12 (run 06 deck), 5.666 kPa for OCS13/14. The OCS12 case uses the same old diseased wall,
  so it shows the same annulus saw-teeth. 2026-11-17 (user request).
- **PMs tied to the RV endocardium** › `pm_ocs13_patch_tie_r8` (run 59 r8, `biv_valve_pipeline/runs/59_ocs13_pmpatch_js/r8`):
  run 23's deck with each tip tied to all wall nodes within 8 mm (cone weights, 22-29 nodes), tips not lowered.
  Same recipe as the lowered-fixed cases (40 frames, stress + strain, parts 0-3, chordae rods 0.07); camera copied
  from `pm_ocs13_lowered_fixed` (same mesh, septal-up). Rod tip ends checked against the FEBio tip positions at
  t 0.1 (0 mm). 2026-11-18 (user request).
- **End diastole (4 → 5 mmHg)** › `diastolic_ocs12_run62`, `diastolic_ocs14_run62` (run 62, `biv_valve_pipeline/runs/
  62_diastolic_fill/ocs1x`: hand-fit chordae, one spring curve; PM tips tied to the wall at their original positions, so
  they move with it, up to 4.4 / 2.9 mm) and `diastolic_ocs13_run64`, `diastolic_ocs14_run64` (run 64,
  `runs/64_realchordae_fixedpm_diastolic_js/ocs1x`: real per-region Ogden chordae with trunk slack, PM tips fixed at
  their deck positions, Strategy 1 wall). Protocol: leaflet + RV + trunk 0 → 4 mmHg by t 0.03, hold to 0.07, 5 mmHg by
  0.09, hold to 0.13. 51 frames -> 40, t 0-0.13. Same recipe as runs 54-56: stress + Lagrange strain, parts 0-3,
  `--lines Chordae --line-radius 0.07` (97/65/84/65 rods; run 64's per-chord parts 4-87 all come through as rods),
  septal-up atrial pose (`annulus_camera.py --ring-json` deck AnnularNodes `--up-vec=-1,0,0`; cameras identical to
  runs 54-56), previews rendered, public. 30.9 / 19.8 / 25.1 / 19.8 MB. Run 62 OCS13 and run 64 OCS12 ended in ERROR
  and are not published. The OCS12 case shows the old diseased wall's annulus saw-teeth. Published in commit 8be6e21
  (its Pages deploy failed twice at deploy-pages "no artifact named github-pages" after a successful 364 MB upload;
  went live with the next publish). 2026-11-20 (user request).
- **Solver comparison (standalone OCS12)** › `ocs12_febio_vs_abaqus` ("OCS12 diseased: FEBio (left) vs Abaqus (right),
  PM pull then 5.666 kPa"): one case holding both meshes. FEBio = `biv_valve_pipeline/tests/chordae_slack_calibration/
  variants/r5_annulus_afterpm` (51 frames, t 0-0.07, 97 chord springs as rods); Abaqus =
  `.../rounds/abaqus_ocs12_vtk/abaqus.0-41.vtk` (same nodes and leaflet quads, 4542 truss segments as rods), times
  mapped to the FEBio clock with `abaqus_febio_time.vtk.series`, shifted +71.7 mm in x (1.3 x valve width). Both
  displacement series resampled linearly onto 51 frames (dt 0.0014) and merged per frame by
  `scratch/merge_ocs12_febio_abaqus.py` into `scratch/ocs12_febio_vs_abaqus/merged.pvd` (not committed), then
  `export_case.py merged.pvd --fields displacement --parts 0-5 (FEBio/Abaqus P/A/S) --lines Chordae --line-radius 0.07
  --frames 51`. Camera: `annulus_camera.py --ring-json` (both annulus copies) `--up y`, atrial view, FEBio left.
  End-state median leaflet distance 0.86 / 1.04 / 0.89 mm (P/A/S), sides 26.5 mm apart at the end. 2026-11-20 (user
  request). Same day (commit 5a7df68), stress added because the user expected the Abaqus side to carry it: cell
  scalars `stress|vm`, `stress|p1` (kPa) on both sides. FEBio: 3D von Mises and max principal of the VTK `stress`
  tensor. Abaqus: membrane stress = 0.5 (S_neg + S_pos) x 1000 from
  `biv_valve_pipeline/tests/chordae_vs_abaqus/abq/ex/abq_leaflet_S.npz` (S4R labels = FEBio quad ids, mapped by id;
  frame k = abaqus.k.vtk), components interpolated on the FEBio clock, then plane-stress von Mises and max in-plane
  principal. End vm median P/A/S 83/73/59 (FEBio) vs 95/85/76 kPa (Abaqus). Fields `displacement,stress|vm,stress|p1`,
  default view stress vm 0-200 kPa; 41.2 MB. (This stress note is not committed yet.)

- **Valve in the contracting BiV (T0-pressure curve)** › `biv_ocs13_pmheads_contraction_run70` (run 70,
  `biv_valve_pipeline/runs/70_ocs13_pmheads_contraction_js`, NORMAL TERMINATION at t 0.17): OCS13 valve in the BiV wall
  with PM heads, fill to 4 mmHg, then 4 -> 40 mmHg with T0 from the C2ft curve, LV 8 mmHg. `export_case.py --fields
  displacement,stress,Lagrange_strain --parts 0-5 (3 leaflets, wall active / passive / outflow) --lines Chordae
  --line-radius 0.07 --frames 51` (the 51 solver frames, 0.0034 s apart, no interpolation; 84 rods, VTK parts 6-89).
  Camera copied from `pm_ocs13_patch_tie_r8`; preview rendered; public; 35.7 MB. Part names cannot contain commas
  (`--part-names` splits on them). Commit e5c62a1, 2026-11-23 (PROGRESS entry itself not committed).

## Tried / set aside
- Demo cases (`sphere_demo*`, `leaflet_frame40`) removed from the site on 2026-10-13; their synthetic
  input frames moved to `archive/test_data/` on 2026-10-16 (generator only in git history).
- Chrome `--screenshot --virtual-time-budget` for headless checks: captures before WebCrypto/rAF
  finish. Replaced by the DevTools-protocol driver now inside `make_preview.py` (`Chrome` class;
  `window.fem.setFrame` hook in the viewer). Run with plain `python3`, not `-I`.
- Black chordae rods: invisible on the dark theme; settled on gray.
- The Claude-in-Chrome extension was not connected in these sessions; headless Chrome covered it.

## Status and next step
The user is starting a long run of a chordae variant ("belly chordae") of valve D-02-S-03-b with many
frames. When it finishes:
`export_case.py "<run>/t00NN.*.vtk" --name echo_tv_D-02-S-03-b_<variant> --title "Belly chordae (t00NN)" --preset echo_valve`
→ `make_preview.py <name>` → `publish.sh`. It lands next to the baseline under Echo valves / D-02-S-03-b
with the same poses and colour range. The poses were chosen by Claude on 2026-10-16; the user may
refine them with "Copy view" (then edit the preset and the existing case's `meta.json`).
(Manifest idea: a `cases.toml` manifest + `build_all.py` would make re-exports one command, offered
but not requested). Open nice-to-haves: per-case camera presets, side-by-side comparison, vector
glyphs, volume export. The encryption path is untested since both cases went public
(`make_preview.py --passphrase` exists but has not been exercised on a real encrypted case).

- **Clip in RV** › `biv_ocs13L_clip_run83` (run 83, `biv_valve_pipeline/runs/83_ocs13L_clip4_then_contract_js`, ERROR
  TERMINATION at t 0.1766 / 26.4 mmHg, last frame t 0.1733 ~25 mmHg): run 79 base, grasp at 11.7 mmHg, release to 4, close arms,
  repressurize + contract. Published twice the same evening by two sessions (6a2e38b 21:34: 52 frames, stress|vm 0-200;
  e8d6dea 21:38 + follow-up: replaced it). Live version: `export_case.py --fields displacement,stress,Lagrange_strain
  --parts 0-8 (3 leaflets, 3 wall, 3 clip) --lines Chordae --line-radius 0.07 --frames 47 --default-field stress|p1
  --default-range 0,500`, description states the error termination. Single distorted anterior-leaflet elements give stress
  up to 1e21 in two frames (t ~0.14-0.15) and `Infinity` in meta.json (JSON.parse rejects it): stress min/max/frameMin/
  frameMax capped by hand to the largest frame value under 1e5. Camera copied from run 70; preview rendered; public;
  36.8 MB. Share link: https://nmanthatis.github.io/fem-web-viewer/cases/biv_ocs13L_clip_run83/ (2026-11-25).
  Exporter does not guard against non-finite values yet.

- **Clip in RV** › `biv_ocs13L_fibres` (2026-11-29, user: the final fibre result on the viewer to navigate): one frame, OCS13
  layered wall (runs 76/79/83) with the rule-based fibre field (make_fibers.py, smooth 2, frame mode). Built by
  `presentations/11_30_26/material/fibres_to_viewer.py` -> `fibres_viewer_ocs13L.vtu`: part 0 wall surface (point fields
  helix angle / depth / LV-RV), part 1 fibres as crossed ribbons (4 tris per element) carrying the element value, so the
  fibres colour by the field. `--frames 1`, defaults helix -76..60 coolwarm, run 70's camera, preview; public; 14.1 MB.

- **Clip in RV** › `biv_ocs13L_clip_run90` (2026-11-29, user: "upload run 79 and 90 to the fem viewer ... add their links to
  the presentation"): run 90 (`biv_valve_pipeline/runs/90_ocs13L_clip_grasp_fixed_local`, workstation 4.12, NORMAL
  TERMINATION at t 0.2344, 40 mmHg): run 83's deck with the clip pose held fixed after the grasp. Run 83's recipe:
  `--fields displacement,stress,Lagrange_strain --parts 0-8 --lines Chordae --line-radius 0.07 --default-field stress|p1
  --default-range 0,500`, but `--frames 51` (62 solver frames, t 0-0.2344, dt 0.0047; keeps the bundle at 39.9 MB).
  Septal-leaflet elements spike to ~1e19 kPa at t 0.075 and 0.141: stress ranges capped to the largest frame value under
  1e5, as run 83. Run 83's camera; preview rendered; public.
  https://nmanthatis.github.io/fem-web-viewer/cases/biv_ocs13L_clip_run90/
  Run 79 was already live (`biv_ocs13_layered_contraction_run79`, 6fb1520), not re-exported.
- **Tool page** `site/tools/clip_rig_ocs13L/index.html` = `biv_valve_pipeline/tools/clip_rig_79_ocs13L_4mmHg.html`
  unchanged (Commissure Clip Rig, OCS13L at 4 mmHg; three@0.128.0 from jsdelivr). Not in the gallery index.
  https://nmanthatis.github.io/fem-web-viewer/tools/clip_rig_ocs13L/ (user: to show it ad hoc).

- **Run 143: OCS13 diseased closed shape in the BiV — PUBLISHED 2026-12-17 17:04 (commit 20db1ec, live page checked)** (2026-12-17, user: "can you
  upload all steps to the fem_web_viewer? make a new page or folder and put them there with notes for me"). 25 cases
  `r143_*` (116 MB with previews; site now 821 MB, GitHub Pages' soft limit is 1 GB) in one gallery section with
  sub-headings A-F, plus a notes page `site/run143.html` (15 steps in order: the user's reason, what was done, the
  README's numbers, cards to the cases; pending cases as dashed cards). Everything is generated by
  `biv_valve_pipeline/runs/143_ocs13dis_target_chordae/scripts/web_export.py` from `scripts/web_manifest.py`
  (`--list`, `NAME ...`, `--all`, `--page`); it writes a .vtu (static shapes) or a deformed-coordinate .vtu series
  (runs, every other one of the 51 evenly spaced solver frames -> 26 frames) and calls `export_case.py` and
  `make_preview.py`. Parts: three leaflets, wall / trunk / papillary heads or a cap / ceiling, chords or an annulus
  ring as rods. Fields: height above the annulus plane (per frame), distance to the case's target, largest principal
  stress (non-finite -> 0, capped at 1e5), plus gap / height-above-cap fields on static shapes. Camera written by the
  script: down the annulus normal, septal leaflet up (biv frame up = (-1, 0, 0), as the other OCS13 cases), centred on
  the annulus; cases with a cap or a chord set open from the ventricular side.
  New in the site itself: `site/index.html` reads the optional `cases/group_notes.json` (`{section: {href, label}}`)
  and puts a link next to that section's heading; `site/run143.html` is a plain page using `style.css`.
  Checked with headless Chrome (CDP): gallery shows the 25 cards and the notes link; notes page 15 sections, 25
  thumbnails loaded, no console error; all 25 cases open and render at their last frame without console errors.
  Published with: `./publish.sh "add run 143 steps (25 cases) and notes page run143.html"`.
  Pending cases (export by name when their runs end): `r143_f3_caprun_cut5`, `r143_f4_caprun_cut3`,
  `r143_f5_caprun_cut8_rin0p1`, `r143_f6_caprun_cut8_rin0p1_rout0p25`, `r143_g1_cut8_stiff_chords`,
  `r143_g2_cut8_closure`.
  Added later on 2026-12-17 (commits a4e5967, f0e044d, 1b7d468): cap runs for the 5 / 3 / 10 / 12 mm cuts, the
  closer-contact cap run, the stiff-chord slack run, the closure check and the BiV run with the 8 mm-cap chords;
  notes page text updated each time. Now 33 `r143_*` cases; **site 912 MB of the 1 GB Pages soft limit**, so
  further cases need something else to go first (ask the user before removing anything).
