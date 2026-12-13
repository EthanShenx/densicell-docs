# API

Import DensiCell as `dc` in a Python script or notebook. Start with {py:func}`~densicell.analyze` for one image and {py:func}`~densicell.pl.density` to see its local density map.

```python
import densicell as dc
```

```{toctree}
:hidden:
:maxdepth: 1

analysis
plotting
batch
```

## Analysis

| Entry | Purpose |
| --- | --- |
| {py:func}`dc.analyze <densicell.analyze>` | Estimate count and spatial density in one image. |
| {py:class}`dc.AnalysisConfig <densicell.AnalysisConfig>` | Select a channel and set calibration, smoothing, grid and crowding parameters. |
| {py:class}`densicell.api.AnalysisResult` | Access the field summary, regional table, density maps and crowding mask. |
| {py:class}`densicell.api.Analyzer` | Reuse a loaded model across images. |
| {py:func}`densicell.api.with_crowding` | Apply a new crowding cutoff to an existing prediction. |

## Plotting

| Entry | Purpose |
| --- | --- |
| {py:func}`dc.pl.density <densicell.pl.density>` | Draw the local density map on a Matplotlib axis. |
| {py:func}`dc.pl.hotspots <densicell.pl.hotspots>` | Highlight crowded pixels on the microscopy image. |
| {py:func}`dc.pl.region_map <densicell.pl.region_map>` | Map the estimated count per unit area of each grid region. |
| {py:func}`dc.pl.region_ecdf <densicell.pl.region_ecdf>` | Read the percentage of the field area at or below each regional density. |
| {py:func}`dc.pl.compare_density <densicell.pl.compare_density>` | Compare compatible fields in one figure with a shared colour bar. |
| {py:func}`densicell.exports.shared_density_maximum` | Find a common upper colour limit for comparable fields. |

## Batch analysis and export

Use `analyze_batch` to analyze folders, attach sample metadata and write a report. The {doc}`batch API <batch>` includes a runnable example.

| Entry | Purpose |
| --- | --- |
| {py:func}`densicell.api.analyze_batch` | Analyze files or folders and write a report, figures and tables. |
| {py:func}`densicell.api.analyze_inputs` | Collect results, per-image errors and the model profile in memory. |
| {py:func}`densicell.exports.export_batch` | Write a report and tables from results already in memory. |
| {py:func}`densicell.exports.export_image` | Save one field’s maps, images, measurements and settings. |

For the training, count calibration, and evaluation functions, see the {doc}`V3 training guide <../training>`.
