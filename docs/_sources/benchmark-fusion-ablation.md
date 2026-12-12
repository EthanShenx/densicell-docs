# V3 fusion ablation

This study varied the weight of the fluorescence-peak branch in DensiCell V3. A 0% peak weight uses the U-Net alone, a 50% weight is the released blend, and a 100% weight uses the peak branch alone.

## Test results

The study fitted a count scale for each weight on 36 validation fields before scoring on 39 test fields. The composite weights local density, 4 × 4 regional, 8 × 8 regional and count errors at 40%, 30%, 15% and 15%, respectively. Lower is better, with the released blend set to 1.000. Relative hotspot F1 uses the {doc}`same rule as the software comparison <benchmark-software-comparison>`.

| Peak weight | Composite error | Count MAE (nuclei per field) | Relative hotspot F1 | CPU seconds per field |
| --- | ---: | ---: | ---: | ---: |
| 0% (U-Net only) | 1.115 | **7.676** | 0.701 | 3.636 |
| 25% | 1.026 | 8.170 | 0.729 | 3.737 |
| 50% (released) | **1.000** | 8.744 | 0.750 | 3.737 |
| 75% | 1.019 | 9.373 | **0.757** | 3.737 |
| 100% (peak only) | 1.091 | 10.143 | 0.747 | **0.105** |

The released blend had the lowest composite error, and the 75% blend had the highest hotspot F1. On the 16 denser test fields, peak-only count MAE was 18.301 nuclei per field, compared with 14.302 for the released blend. The CPU timings cover normalization and inference on one four-thread macOS arm64 run. The first field was excluded, and fused timings reuse measurements of the shared computation.

## Validation results

Each held-out validation plate used a count scale fitted on the other three plates. The 75% blend had the lowest validation composite error (0.742 against the V2 reference). Relative hotspot F1 was 0.796 for the 75% blend and 0.800 for the peak-only model.

The full results and per-field scores are in the [V3 fusion ablation notebook](https://github.com/BIA4-course/2026-27-Group-07/blob/635af1cbdaf349786c651de060dbbbb8331cd4d6/benchmarks/DensiCell_V3_Fusion_Ablation.ipynb).
