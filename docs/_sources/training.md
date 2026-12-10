# Train the V3 model

Reproduce the V3 nuclear-density training recipe using the public BBBC039 microscopy images and annotations. You’ll need access to the course repository. Open its source checkout, activate a Python 3.11+ environment, and run the following on a compute server. The recipe trains a residual U-Net, refines it with the Gaussian-density objective, then fits the fluorescence branch and compares it with the U-Net on held-out validation plates. [Source checkout and training guide](https://github.com/BIA4-course/2026-27-Group-07/blob/main/docs/TRAINING.md#reproduce-the-v3-nuclear-model)

```bash
python -m pip install -e .
python scripts/reproduce_v3.py --output runs/ica-v3 --device cpu --threads 8
```

The script downloads the dataset on first use. Pass `--raw-dir` to reuse existing official BBBC039 archives. When the fluorescence branch passes validation, the calibrated weights and freeze record are saved as `runs/ica-v3/nuclei_v3.pt` and `runs/ica-v3/nuclei_v3.freeze.json`. Review `runs/ica-v3/v3_scores/selection.json` for the validation decision.

Use the resulting weights to analyze a new image.

```python
import densicell as dc

result = dc.analyze("image.tif", checkpoint="runs/ica-v3/nuclei_v3.pt")
dc.pl.density(result)
```

The training guide lists the exact settings and describes how to evaluate the frozen weights on the historical test plates. [Training settings and evaluation](https://github.com/BIA4-course/2026-27-Group-07/blob/main/docs/TRAINING.md#train-and-refine-the-u-net)
