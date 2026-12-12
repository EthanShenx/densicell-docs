# Robustness across imaging conditions

These studies examine DensiCell V3 across nuclear densities, simulated image degradation, cell cultures and acquisition settings. They use the same metrics as the {doc}`software comparison <benchmark-software-comparison>`, including relative hotspot F1. Both density errors are in nuclei per 10,000 native pixels².

```{figure} images/benchmarks/robustness-overview.png
:alt: Four panels compare density bands, simulated image degradation, cell cultures and staining. Added noise raises local density error from 0.609 to 3.041 at the lowest tested level and reduces relative hotspot F1 from 0.750 to 0.194. Both DAPI groups have higher density errors than the Hoechst reference.

The printed values are field means. Larger, darker symbols indicate better performance within each metric and panel. The legend runs from 0 for the worst observed result to 1 for the best. Use the printed values to compare across panels. {download}`Download the full-resolution figure <images/benchmarks/robustness-overview.png>`.
```

**Nuclear density.** High-density fields had higher local density MAE (0.768) and lower relative hotspot F1 (0.697) than medium-density fields (0.441 and 0.776). In low-density fields, smoothed pixel MAE was 1.309 within reference hotspots and 0.188 outside them.

**Image quality.** Adding Gaussian noise with a standard deviation of 5% of the robust intensity range raised local density MAE from 0.609 to 3.041 and dropped F1 from 0.750 to 0.194. Retaining 10% of the original contrast gave a local MAE of 0.608 and an F1 of 0.750.

**Cell cultures and acquisition.** Relative hotspot F1 was 0.677 across 41 HaCaT fields and 0.731 across eight neuroblastoma fields, compared with 0.750 for the 39 Hoechst-stained U2OS fields. Local density MAE was 3.336 for widefield DAPI and 3.155 for laser-scanning DAPI. The acquisition groups differ in cell culture and specimen preparation, so these results describe the tested cohorts.

Field counts, uncertainty intervals and representative fields are available in the [DensiCell benchmark notebook](https://github.com/BIA4-course/2026-27-Group-07/blob/635af1cbdaf349786c651de060dbbbb8331cd4d6/benchmarks/DensiCell_Benchmarks.ipynb).
