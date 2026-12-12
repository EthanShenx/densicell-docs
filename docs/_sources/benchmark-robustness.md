# Robustness across imaging conditions

This benchmark examines how DensiCell V3 performs at different nuclear densities, under simulated image degradation, and on different cell cultures and staining or acquisition conditions. Each panel reports local and field density mean absolute error (MAE), hotspot F1, and error in the regional coefficient of variation.

```{figure} ../../figures/DensiCell_benchmark_overview.png
:alt: Four panels compare low, medium and high density, added noise, blur and reduced contrast, different cell cultures, and Hoechst and DAPI imaging. Added noise sharply increases density errors. The tested DAPI and non-U2OS images have lower hotspot F1 than the Hoechst U2OS reference.

DensiCell V3 results by nuclear density, image quality, cell culture and staining type. {download}`Download the full-resolution figure <../../figures/DensiCell_benchmark_overview.png>`.
```

Local density error was higher in high-density fields (0.768) than in medium-density fields (0.441). In the image-quality test, local density error increased from 0.609 on the clean reference to 3.041 with added noise at a standard deviation of 5% of the intensity range. In comparison, retaining 10% of the original contrast gave a local density error of 0.608.

Hotspot agreement was lower in the tested HaCaT, neuroblastoma and DAPI images than in the Hoechst-stained U2OS reference. Check performance on annotations from your own images when using a different cell type or acquisition protocol.
