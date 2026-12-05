# Batch analysis and export

## Analyze a folder

```{py:function} densicell.api.analyze_batch(inputs, output, checkpoint=None, config=None, metadata=None, overwrite=False, *, colour_scale="per-image")
Analyze the images and export the results. Returns `(results, errors)`. Each successful field contributes an {py:class}`~densicell.api.AnalysisResult`. Each per-image error has an `image` name and an `error` message.

* **inputs** — A sequence of file or folder paths. Each folder contributes supported images directly inside it.
* **output** — Destination folder. Choose a new or empty folder, or pass `overwrite=True` to replace DensiCell-managed outputs, including the `images/` subfolder.
* **checkpoint**, **config** — The same model and settings as {py:func}`~densicell.analyze`.
* **metadata** — Optional CSV path. The `image` column must use unique, exact input filenames. Add `group` and `replicate` for experimental comparisons, and both `pixel_size_um_x` and `pixel_size_um_y` for calibration.
* **colour_scale** — Use `"per-image"` for a separate colour range per field or `"shared"` for a common one. Shared scaling uses {py:func}`~densicell.exports.shared_density_maximum`.
```

```python
from densicell.api import analyze_batch

results, errors = analyze_batch(["images"], "results", colour_scale="shared")
for error in errors:
    print(error["image"], error["error"])
```

Pass the returned `results` to {py:func}`~densicell.pl.compare_density` to inspect the fields together in a notebook.

Open `results/report.html` to browse the run. If a field raised a warning or failed, **Warnings and failed images** lists the filename and message above the measurements. When a field fails, that section also links to `errors.csv`. A constant-intensity field can complete with a zero count and a warning about unusable signal.

`summary.csv` contains one row per successful field and `regions.csv` contains one row per grid region. When every field has a group and a replicate ID, `group_summary.csv` summarizes the mean densities of independent replicates. The experimental-groups notebook also shows how to save one row per replicate. {doc}`Compare experimental groups </comparing-experimental-groups>`

## Inspect results before export

```{py:function} densicell.api.analyze_inputs(inputs, checkpoint=None, config=None, metadata=None)
Analyze the same file or folder inputs as {py:func}`~densicell.api.analyze_batch`. Returns `(results, errors, profile)` in memory. The model profile is a dictionary that can be passed to {py:func}`~densicell.exports.export_batch`. If every image fails, DensiCell raises `DensiCellError`.
```

```{py:function} densicell.exports.export_batch(results, output, profile, errors=(), overwrite=False, *, overlay_opacity=0.55, colour_scale="per-image")
Write the batch report, figures, tables and run settings from a nonempty collection of results. Pass the profile and errors from `analyze_inputs`. `overlay_opacity` controls the density layer on the original image from transparent (0) to opaque (1). Destination and colour-scale settings follow `analyze_batch`. Returns `None`.
```

```python
from densicell.api import analyze_inputs
from densicell.exports import export_batch

results, errors, profile = analyze_inputs(["images"])
export_batch(results, "reviewed-results", profile, errors, overlay_opacity=0.4)
```

## Export a single field

```{py:function} densicell.exports.export_image(result, output, overlay_opacity=0.55, *, shared_maximum=None)
Save an existing field result to a folder. The files include the heatmap, overlays, `regions.csv`, the raw and smoothed density arrays, and `analysis.json`. Pass a common numeric upper limit as `shared_maximum` to match exports from other fields. Existing files with these output names are replaced. Returns `None`.
```
