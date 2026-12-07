# Analysis

## Analyze an image

```{py:function} densicell.analyze(image, *, checkpoint=None, config=None)
Estimate count and density using the bundled nuclear model. Returns an {py:class}`~densicell.api.AnalysisResult`.

* **image** — A path to a PNG, TIFF, JPEG or BMP file, or a NumPy array of finite intensities shaped `(height, width)` or `(height, width, channels)`. Select a single plane from a Z-stack or time series before analysis.
* **checkpoint** — Optional path to a trained DensiCell checkpoint.
* **config** — An optional {py:class}`~densicell.AnalysisConfig`. For a multichannel fluorescence image, specify the channel that contains the nuclear stain.
```

```python
from importlib.resources import files
import densicell as dc

image = files("densicell").joinpath("assets", "demo", "field_01.tif")
result = dc.analyze(image)
print(result.summary["estimated_count"])
```

The {ref}`guided GUI analysis <guided-analysis>` uses this same field. Open **Show Python equivalent** at each step to connect the image, measurements and regional crops to their Python expressions.

## Configure the analysis

```{py:class} densicell.AnalysisConfig
Pass these settings to `dc.AnalysisConfig(...)` as keyword arguments.
```

| Setting | Default | Meaning |
| --- | --- | --- |
| `channel` | `None` | Zero-based index of the image channel to analyze. With `None`, pass the image channels through to the model. |
| `pixel_size_um_x`, `pixel_size_um_y` | `None`, `None` | Physical pixel width and height in µm. Supply both positive values to express density per mm². Omit both for density per 10,000 px². |
| `bandwidth` | `24.0` | Gaussian smoothing standard deviation in original-image pixels. |
| `bandwidth_um` | `None` | Gaussian smoothing standard deviation in µm. With pixel calibration, this takes precedence over `bandwidth`. |
| `grid_size` | `64` | Width and height in pixels of each grid region. Edge regions can be smaller. |
| `crowding`, `crowding_value` | `"relative"`, `1.5` | Set the crowding cutoff as a multiple of the field mean (`"relative"`, greater than 1), a density in the reported units (`"absolute"`, zero or above), or a field percentile (`"percentile"`, strictly between 0 and 100). |
| `tile_size`, `overlap` | `256`, `64` | Inference tile size and overlap in pixels. A tile size of zero processes the whole field at once. |
| `threads` | `4` | Number of CPU threads for model inference. |
| `tta` | `False` | Average predictions from the original field and three flipped views when enabled. |

## Read a result

```{py:class} densicell.api.AnalysisResult
The result of analyzing one image. Read its attributes directly in Python.
```

| Attribute | Contents |
| --- | --- |
| `summary` | A dictionary of field measurements and model information. `estimated_count` is the summed prediction. `mean_local_density` and `max_local_density` use the units in `density_unit`. `regional_cv` is the area-weighted standard deviation of grid count densities divided by their mean and is undefined at zero mean. `crowded_percent` is the percentage of the field above the cutoff in `crowding_threshold`. |
| `regions` | A pandas DataFrame with one row per grid region, its pixel bounds and area, estimated count, count per unit area, mean local density and crowded percentage. |
| `density` | A 2D array of predicted counts per pixel. Its sum gives the field count estimate. |
| `local_density` | A 2D array of smoothed densities in `summary["density_unit"]`. This is what `dc.pl.density` displays. |
| `crowded` | A 2D boolean mask identifying pixels above the crowding cutoff. |
| `image`, `source` | The input intensities as a channels-last NumPy array, and the file path (`None` for an array input). |
| `config`, `warnings` | The applied settings and a list of messages about the prediction. |

Use {py:func}`~densicell.pl.hotspots` to inspect the crowded mask. The regional table feeds {py:func}`~densicell.pl.region_map` and {py:func}`~densicell.pl.region_ecdf`. The first shows where density varies. The second shows how much area each density range occupies.

{doc}`Explore the field measurements in the code tutorial </mapping-nuclear-density>`

## Reuse a model or a prediction

```{py:class} densicell.api.Analyzer(checkpoint=None, config=None)
Load a model once. The checkpoint and configuration follow the same conventions as {py:func}`~densicell.analyze`.
```

```{py:method} densicell.api.Analyzer.analyze(path, config=None)
Analyze a file path or NumPy image using the loaded model. Optionally override the spatial or channel settings for this image. Returns an {py:class}`~densicell.api.AnalysisResult`.
```

```{py:function} densicell.api.with_crowding(result, policy, value)
Return an {py:class}`~densicell.api.AnalysisResult` with the selected crowding policy, cutoff, mask, and field and regional percentages. The calculation reuses the existing density map. Choose `policy` and `value` using the `crowding` and `crowding_value` rules above.
```

```python
from densicell.api import with_crowding

top_density = with_crowding(result, policy="percentile", value=90)
print(top_density.summary["crowding_threshold"], top_density.summary["density_unit"])
```
