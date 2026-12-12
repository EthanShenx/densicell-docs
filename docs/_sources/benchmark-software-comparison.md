# Software comparison

Five workflows were evaluated on the same 39 Hoechst-stained U2OS fields from four held-out BBBC039 plates, with 5,135 annotated nuclei. DensiCell V3, ilastik and a PyTorch reimplementation of C-FCRN+Aux supplied density maps. CellProfiler and QuPath supplied nucleus centres, which were converted into density maps. These fields were previously examined during DensiCell development.

```{figure} images/benchmarks/software-comparison.png
:alt: Comparison of five workflows. DensiCell V3 has the lowest local and whole-field density errors and the highest relative hotspot F1. CellProfiler has the lowest regional CV error.

Bar lengths show mean scores across the 39 test fields. Colours show each workflow’s rank for that metric, with 1 as the best rank. {download}`Download the full-resolution figure <images/benchmarks/software-comparison.png>`.
```

| Workflow | Local density MAE | Whole-field density MAE | Relative hotspot F1 | Regional CV error |
| --- | ---: | ---: | ---: | ---: |
| DensiCell V3 | **0.609** | **0.242** | **0.750** | 0.046 |
| CellProfiler | 0.706 | 0.274 | 0.728 | **0.044** |
| QuPath | 0.782 | 0.362 | 0.690 | 0.086 |
| ilastik | 0.858 | 0.263 | 0.617 | 0.133 |
| C-FCRN+Aux | 1.315 | 0.606 | 0.474 | 0.120 |

The two mean absolute errors (MAEs) are in nuclei per 10,000 native pixels². Local density and the regional coefficient of variation (CV) use an 8 × 8 grid. Lower errors and higher F1 indicate better agreement. DensiCell V3 ranked first when all four measures were weighted equally.

Relative hotspot F1 follows the GUI’s scoring rule. Prediction and reference maps are each smoothed with a boundary-corrected Gaussian (σ = 24 pixels). Pixels strictly above 1.5 times their own map’s mean are hotspots. F1 is averaged across fields where it is defined.

## Local density accuracy

Spreading each DensiCell estimate uniformly across its field kept whole-field density MAE at 0.242 and increased local density MAE from 0.609 to 1.594. The Otsu connected-component baseline had a local MAE of 1.045, and the uniform training-mean baseline had a local MAE of 1.837.

The numerical exports, paired comparisons and scoring protocol are in the [DensiCell benchmark notebook](https://github.com/BIA4-course/2026-27-Group-07/blob/635af1cbdaf349786c651de060dbbbb8331cd4d6/benchmarks/DensiCell_Benchmarks.ipynb).
