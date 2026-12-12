# Software comparison

This benchmark compares DensiCell V3 with ilastik, CellProfiler and QuPath on annotated fluorescence images of U2OS nuclei. DensiCell and ilastik estimate density directly. CellProfiler and QuPath detect nuclei, and their detections are used to calculate density and spatial measurements.

```{figure} ../../figures/DensiCell_software_comparison.png
:alt: Comparison of four tools on local and field density error, hotspot F1, and regional variation error. DensiCell V3 has the lowest local and field density errors, QuPath has the highest hotspot F1, and CellProfiler has the lowest regional variation error.

Software comparison on four measures of density and spatial heterogeneity. {download}`Download the full-resolution figure <../../figures/DensiCell_software_comparison.png>`.
```

DensiCell V3 had the lowest mean absolute error (MAE) for local density (0.609) and whole-field density (0.242). QuPath had the highest hotspot F1 (0.753), and CellProfiler had the lowest error in the regional coefficient of variation (0.044, compared with 0.046 for DensiCell V3). Lower values indicate better agreement for the error measures, and higher F1 indicates better agreement in hotspot locations.
