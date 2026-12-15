# 3D U-Net internal test results

Updated December 15, 2026. This is the public aggregate record of Yesutorwu Koku-Besa Dzidzornu's MRI motion-correction experiment in Dr. Jinwei Zhang's Intelligent MRI Lab at UMass Amherst.

## Files

- `unet-internal-test.csv` contains the 12 aggregate metric rows for the internal test cohort. The rows cover MAE, PSNR, and SSIM at four nominal corruption settings. Values retain their saved numerical precision.
- `unet-results.json` contains the same measurements with cohort, training, metric, and figure definitions.
- `../images/unet/unet-internal-test.png` and its SVG counterpart plot mean MAE before and after correction. The plot has a zero baseline. It shows group means without error bars.
- The five `case-*.png` files in that image directory preserve the original inference-display bytes. Their SHA-256 values and image dimensions are recorded in the JSON file.

## Study design

The frozen ABIDE I cohort has 544 training participants, 46 validation participants, and 46 internal test participants. The splits hold out participants and are stratified by acquisition site within ABIDE I. They do not hold out entire sites or constitute an external dataset.

A Duffy-inspired 3D residual U-Net was implemented in PyTorch and trained for 80,000 optimizer updates. The evaluated checkpoint is from update 68,000, selected by the lowest validation participant-mean brain-masked MAE at a fixed 20% nominal corruption setting. The internal test cohort was not used to select the checkpoint.

The 10%, 20%, and 30% labels describe nominal fractions of synthetic Fourier readout lines selected for translation corruption. They are not percentages of physical head movement or clinical motion grades. A protected central 7% band and rounding can reduce the realized affected fraction. Each participant has one fixed seeded realization per condition. The original scan before added corruption is the reference.

## Metric definitions

**MAE**, mean absolute error, is evaluated within the brain mask in native image intensity units. Lower is better. These intensity units are not a universal MRI scale.

**PSNR**, peak signal-to-noise ratio, is measured in decibels using brain-masked mean squared error and the reference brain intensity span from the 1st to the 99th percentile. Higher is better.

**SSIM**, structural similarity, is averaged over centers in an eroded brain mask with complete 7 × 7 × 7 voxel neighborhoods. Higher is better.

Relative MAE reduction is computed as `100 × (mean input MAE − mean corrected MAE) / mean input MAE`. It is a ratio of group means. The reductions are 29.5%, 32.7%, and 34.9% at the three added-corruption settings.

The saved 95% intervals are participant bootstrap intervals for the mean paired change, calculated with 2,000 resamples. They are not intervals for percentage reduction. A negative MAE change indicates improvement. Positive PSNR and SSIM changes indicate improvement.

## Controls and failure cases

At 0%, no synthetic motion is added. Input and reference are identical, so input MAE is zero, SSIM is one, and PSNR is infinite. The original acquisition is not thereby guaranteed to contain no natural motion. The U-Net changed all 46 no-added-motion inputs, giving mean corrected MAE 2.447. Relative MAE reduction is undefined for a zero baseline.

For that control, blank CSV or null JSON finite input PSNR fields represent the absence of finite input values. All 46 cases have infinite input PSNR, as recorded by `input_perfect_psnr_count`. The finite mean paired PSNR change and its interval are also undefined.

At 10%, eight of 46 participants had higher MAE after correction. No participant's MAE worsened at 20% or 30%, although one participant's SSIM worsened at 20%. Case B illustrates a 10% failure. An acquisition-protocol explanation remains a hypothesis awaiting metadata review.

## Figure interpretation

Each inference figure shows the original reference, corrupted input, corrected output, and corrected-minus-reference residual in three native-array views. Red residuals are positive intensity differences. Blue residuals are negative differences. The residual range is set separately for each figure, so color intensity should not be compared quantitatively across figures. Acquisition laterality is not asserted by these displays.

## Scope and next work

This experiment establishes average image-quality improvement for the tested synthetic conditions. The simulation models translations and does not model acquisition rotations, scanner phase, coil sensitivities, or spin-history effects. Image-space rotation during training is augmentation, not rotational acquisition-motion simulation.

Hippocampal segmentation Dice improvement, anatomical accuracy, and generalization to an additional collaborator dataset remain to be evaluated. The next analysis will compare reference, corrupted, and corrected parcellations. Agreement with reference-derived labels measures consistency and does not replace expert anatomical ground truth.

## Sources and acknowledgements

The numbers in these files come from this project's saved internal evaluation. They are not results reported by the original Duffy study. The model is inspired by that work, with documented implementation and dataset differences.

- [ABIDE I dataset, contributing sites, and funding acknowledgements](https://fcon_1000.projects.nitrc.org/indi/abide/abide_I.html)
- [Duffy et al. (2021), Retrospective motion artifact correction of structural MRI images using deep learning improves the quality of cortical surface reconstructions](https://doi.org/10.1016/j.neuroimage.2021.117756)
- [Original motion-correction source code](https://github.com/bduffy0/motion-correction)

This public package contains aggregate measurements and selected display figures. It contains no participant-level data tables, model weights, or raw MRI volumes.
