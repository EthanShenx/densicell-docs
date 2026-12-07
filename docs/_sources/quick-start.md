# Quick start

Estimate how many nuclei are in one field and see where they cluster. Start with the Hoechst-stained U2OS image included in DensiCell. If this is your first session, install the package first. [Installation](installation.md)

## Analyze the example image

Run this cell in your notebook. The path points to the image inside your installed package.

```python
from importlib.resources import files

import densicell as dc

image_path = files("densicell").joinpath("assets", "demo", "field_01.tif")
result = dc.analyze(image_path)
print(f"Estimated nuclei in the field: {result.summary['estimated_count']:.1f}")
```

With DensiCell 0.4.0.4, this field gives an estimate of **74.3 nuclei**. The model sums estimated nuclear density across the image, so the count can be fractional.

## Plot nuclear density

```python
ax = dc.pl.density(result)
```

Brighter areas have a higher estimated local density. With the default settings, the colour bar gives nuclei per 10,000 square pixels.

For a closer look at this field, the {doc}`spatial plotting tutorial <spatial-plots>` shows the crowded pixels and the density of each grid region. For these plots, use {ref}`DensiCell 0.4.0.6 or later <plotting-install>`. Browse the {doc}`plotting API <api/plotting>` for signatures and examples.

## Use your own image

For a single-channel nuclear image, substitute the path to your TIFF. Relative paths start in the notebook’s working directory.

```python
result = dc.analyze("images/my_field.tif")
ax = dc.pl.density(result)
```

To examine crowding, regional variation and the per-region table, follow the {doc}`code tutorial </mapping-nuclear-density>` or work through the same field in the {ref}`guided GUI analysis <guided-analysis>`. For a multichannel image or a measurement in nuclei/mm², follow {doc}`Compare microscopy fields on a shared density scale </comparing-fields>`.
