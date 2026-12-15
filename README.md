# Yesutorwu Dzidzornu — Research & Projects

Public homepage: https://yesutorwu.github.io/

This is the personal research hub. The existing MRI case study remains at https://yesutorwu.github.io/mri-segmentation-research/.

## Pages
- `index.html`: introduction and featured work
- `projects.html`: project directory
- `about.html`: background and research interests
- `updates.html`: milestones and next steps
- `mri-motion-correction.html`: completed 3D U-Net internal evaluation, figures, failure analysis, and planned downstream work
- `assets/style.css`: responsive visual styles
- `assets/unet-results.js`: accessible, progressively enhanced Case A image tabs
- `assets/images/unet/`: five original inference PNGs and the aggregate MAE chart
- `assets/data/`: aggregate internal-test data, study metadata, and metric/provenance notes

GitHub Pages serves `main` from the repository root. No build step or paid service is required. Images currently use the already-public MRI website asset URLs; keep that repository available or copy the approved display images here before retiring it.

## December 15, 2026 research update

The featured project reports the completed Duffy-inspired 3D U-Net experiment on ABIDE I: 544 training, 46 validation, and 46 internal test participants. Training ran for 80,000 updates; validation selected update 68,000. The reported 29.5%, 32.7%, and 34.9% MAE reductions are ratios of cohort means at 10%, 20%, and 30% nominal synthetic corruption. The page includes the eight worsening MAE cases at 10% and the no-added-motion control. Protocol analysis, hippocampal Dice evaluation, and additional-dataset inference remain planned. MRE and tissue mechanics are future research interests.

The inference figures are unchanged display PNGs from the user's saved results. All metric tables and the aggregate chart are derived from the saved internal test summary. Public downloads contain aggregate data only. See `assets/data/README.md` for the scientific scope and source attribution. The original ASHS case study remains linked and retains its completed reproduction evidence.

## Add another project
1. Create a dedicated project page or project site.
2. Copy the `article.project` block in `projects.html` and replace its title, image, description, status, and link.
3. If appropriate, feature it on `index.html`.
4. Add a dated update to `updates.html`. Distinguish planned work from completed results.
5. Preview, check links and mobile layout, commit the changes, and publish to `main`.

Use only approved public figures. Keep raw MRI, datasets, atlases, credentials, private correspondence, and collaborator data outside this repository. No license granting reuse is added by default.

## Local preview
Run `python3 -m http.server 8766 --bind 127.0.0.1` in this directory, then open http://127.0.0.1:8766. Stop with Ctrl+C.
