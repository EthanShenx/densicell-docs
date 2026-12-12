(densicell-documentation)=
# DensiCell – Nuclear density mapping in Python

**Mapping cell density and spatial heterogeneity in microscopy images.**

```{container} launch-buttons
[Open DensiCell GUI](https://densicell-gui-version.streamlit.app/)
[Open in Google Colab](https://colab.research.google.com/gist/EthanShenx/4c95b46179ea83f3022c4f7bbead7d19/densicell_demo.ipynb)
```

DensiCell is a Python toolkit for measuring how nuclei are distributed in fluorescence microscopy images. Its bundled model runs on a CPU and was trained on two-dimensional images of Hoechst-stained U2OS cells. It predicts nuclear density directly from the image. Summing that density gives an estimated count for the field without having to outline each nucleus.

```{raw} html
<div id="watch-the-promo">
  <video class="densicell-promo" controls playsinline preload="none"
         width="1280" height="720" poster="_static/media/densicell-promo.jpg"
         aria-label="30-second DensiCell product demo">
    <source src="_static/media/densicell-promo.mp4" type="video/mp4">
  </video>
</div>
```

Two fields can have similar counts and very different patterns of crowding. DensiCell maps local density, measures variation across grid regions, and reports the percentage of each field above a crowding threshold. With the microscope’s pixel size, you can compare fields in nuclei per square millimetre. For experiments with several fields per well, the group tutorial shows how to give each independent replicate equal weight.

```{figure} ../../figures/DensiCell_applications.webp
:alt: Four applications of DensiCell showing nuclear counts in one field, crowding within a field, density comparisons between fields, and comparisons between experimental groups.

{download}`Download the full-resolution PNG <../../figures/DensiCell_applications.png>`
```

To try DensiCell, follow the {doc}`quick start <quick-start>` with a bundled image. Pass its path to `dc.analyze()` and plot the result with `dc.pl.density()`. You can also explore that image step by step in your browser, from the whole-field count to side-by-side crops of two grid regions. Follow the {ref}`guided GUI analysis <guided-analysis>`.

The {doc}`Python API reference <api/index>` lists the analysis, plotting and export functions. The {doc}`spatial plotting tutorial <spatial-plots>` shows how to locate crowded patches, measure the area they occupy, and compare two fields on a shared scale.

```{toctree}
:caption: Getting started
:maxdepth: 1

installation
quick-start
```

```{toctree}
:caption: Tutorial
:maxdepth: 1

Code version <mapping-nuclear-density>
GUI version <gui-version>
```

```{toctree}
:caption: Use cases
:maxdepth: 1

spatial-plots
comparing-fields
comparing-experimental-groups
```

```{toctree}
:maxdepth: 1

API <api/index>
```

```{toctree}
:caption: Benchmark
:maxdepth: 1

benchmark-software-comparison
benchmark-robustness
benchmark-fusion-ablation
```

```{toctree}
:caption: Project
:maxdepth: 1

training
authors
GitHub <https://github.com/BIA4-course/2026-27-Group-07>
```

## How the V3 model works

DensiCell combines density estimates from a residual U-Net and a fluorescence peak model. It calibrates the combined density map and sums its values to estimate the number of nuclei in the full field or a selected region.

```{figure} ../../figures/DensiCell_model_architecture.webp
:alt: DensiCell V3 architecture from fluorescence image preprocessing through parallel U-Net and fluorescence peak predictions, density map fusion, and regional count estimation.

{download}`Download the full-resolution architecture diagram (PNG) <../../figures/DensiCell_model_architecture.png>`
```

```{image} ../../logo/foot-logo.svg
:alt:
:width: 100%
:class: no-scaled-link
```
