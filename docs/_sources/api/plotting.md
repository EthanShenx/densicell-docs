# Plotting

The examples use `import densicell as dc` and a result from {py:func}`~densicell.analyze`. The four spatial plotting functions require {ref}`DensiCell 0.4.0.6 or later <plotting-install>` from PyPI. Single-field functions accept an optional Matplotlib axis and return the axis they draw on.

## Draw a density map

```{py:function} densicell.pl.density(result, *, ax=None, cmap="cividis", vmax=None)
Plot the smoothed local density and add a colour bar labelled in the field’s density units. Returns the Matplotlib `Axes` containing the heatmap.

* **result** — An {py:class}`~densicell.api.AnalysisResult` from a single field.
* **ax** — An existing Matplotlib axis. Omitting it creates a new figure.
* **cmap** — A Matplotlib colour map.
* **vmax** — An optional finite, nonnegative upper limit. The scale starts at zero and defaults to the field maximum. For an upper limit of zero, the displayed scale runs from zero to one.
```

```python
import densicell as dc

# result comes from dc.analyze(...)
ax = dc.pl.density(result)
ax.set_title("Local nuclear density")
```

## Locate crowded pixels

```{py:function} densicell.pl.hotspots(result, *, ax=None)
Overlay the stored crowding mask on the microscopy image, displaying the selected channel when one was specified. The title reports the percentage of crowded pixels and the cutoff in the field’s density units. To explore a different cutoff, pass a result returned by {py:func}`~densicell.api.with_crowding`.
```

```python
ax = dc.pl.hotspots(result)
```

## Map individual grid regions

```{py:function} densicell.pl.region_map(result, *, ax=None, cmap="cividis")
Draw each measured grid region at its pixel coordinates. Colour gives its estimated count divided by its area. Edge tiles retain their actual dimensions. The colour bar uses the same units as `result.regions["count_density"]`.
```

```python
ax = dc.pl.region_map(result, cmap="viridis")
```

## Read the cumulative field area

```{py:function} densicell.pl.region_ecdf(result, *, ax=None, label=None)
Plot the area-weighted empirical cumulative distribution of regional count density. A point at (3, 80) means that 80% of the field area belongs to regions with density at or below 3 in the displayed units. Supply a common axis and a legend label per curve to compare fields with matching units and grid settings.
```

```python
ax = dc.pl.region_ecdf(result, label="Field 1")
ax.legend()
```

## Compare local density across fields

```{py:function} densicell.pl.compare_density(results, *, labels=None, cmap="cividis")
Return a Matplotlib `Figure` containing the field maps in input order and one labelled colour bar. Supply a nonempty collection with matching model, object type, density units, calibration and analysis settings. The default panel labels are image names. To identify fields analyzed from arrays, supply one label per field.
```

```python
from densicell.api import analyze_inputs

results, errors, profile = analyze_inputs(["images/"])
fig = dc.pl.compare_density(results)
fig.savefig("field-comparison.png", dpi=200)
```

{doc}`Run these four examples on bundled microscopy fields </spatial-plots>`

## Set the limits for custom subplots

```{py:function} densicell.exports.shared_density_maximum(results)
Return the largest `max_local_density` as a number in the common density units. Supply a nonempty sequence of results with the same model fingerprint, object type, units and analysis configuration. Incompatible results raise `DensiCellError`.
```

```python
from densicell.exports import shared_density_maximum

# results comes from analyze_batch(...) or analyze_inputs(...)
limit = shared_density_maximum(results)
for result in results:
    dc.pl.density(result, vmax=limit)
```

{doc}`Compare microscopy fields on a shared density scale </comparing-fields>`
