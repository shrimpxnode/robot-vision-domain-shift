# Experiment notes and reproducibility

## Historical evidence

The source coursework report (2026), Section 4.8, and defense slides describe two training configurations. The saved notebook output records Ultralytics 8.4.58, Python 3.12.13, PyTorch 2.11.0+cu128 and an NVIDIA A100 GPU. Both runs completed 150 epochs. The reported metrics have been transcribed, not recomputed. Figures in `assets/` other than `metrics_comparison.png` were extracted from the coursework report (Figures 4.2 and 4.19–4.23). The precision-recall plot displays validation mAP50 of 0.751, matching the RGB validation output, not the test result of 0.736. The confusion matrix is included as reported, without asserting a split not established by its caption.

## Important discrepancies

- The RGB split-building cell printed 242 train / 69 validation / 36 test images, but training/evaluation logs show 166 validation images and 97 RGB test images. The original code did not clear the existing RGB split folders. Stale files are a plausible explanation; the cause and actual overlap cannot be verified without the dataset and original split map.
- The mixed dataset test log reports 125 images, versus 97 for the RGB baseline. Different evaluation populations prevent attribution of the metric difference to training modality alone.
- The original split map uses exact filename stems; unmatched depth images receive a deterministic fallback assignment. This does not guarantee independent scenes if filenames differ or several views share a scene.
- The source table reports a wall AP50-95 delta of -0.012. Subtracting the displayed rounded values (0.506 - 0.517) gives -0.011. The CSV uses the displayed numbers; full-precision values were not supplied.
- No repeated-seed experiment or statistical hypothesis test is present in the notebook. The historical result does not establish a causal or statistically significant degradation, nor a general conclusion about RGB-D fusion.

## Changes made for the portfolio edition

The notebook was reorganized with English Markdown sections, noisy saved outputs removed, the unused t-test import removed, Ultralytics pinned to the logged version, source filenames sorted, output paths isolated in a fresh run directory, checks for duplicate stems and missing annotation files added, and an optional common-RGB-test evaluation appended. Unmatched depth stems are printed for review. Training hyperparameters are retained. The edited notebook has been structurally validated but not executed or retrained; exact historical scores cannot be reproduced without the original dataset, split map and weights.

## Suggested next experiment

1. Reconstruct the scene-level grouping and audit all split counts and duplicate images.
2. Compare both models on exactly the same RGB test images; separately report performance on the same held-out depth images.
3. Repeat with multiple seeds and quantify uncertainty using an appropriate paired scene-level method.
4. Investigate real depth measurements and dedicated RGB-D fusion rather than mixing separate image modalities.
