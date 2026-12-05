# Explore nuclear density in the GUI

Where are the crowded patches in a microscopy field? This walkthrough starts with a Hoechst-stained U2OS image bundled with DensiCell, then compares it with a second field. By the end you will have a report, heatmaps on a common density scale, and a table of measurements for each field.

## Use the hosted demo

**[Open DensiCell GUI](https://densicell-gui-version.streamlit.app/)** in your browser. No installation is needed. Choose **Single image → Case studies** to analyze the first field, or **Batch analysis → Bundled examples** to compare both fields on a shared density scale.

An uploaded image is sent to the server for processing. The demo accepts single-frame PNG, JPEG and BMP images and single-page TIFFs, up to 2 million pixels and 16 MiB per uploaded file (32 MiB decoded). For images that need to stay on your computer, launch the local GUI. The local version also supports folders and separately trained models.

(gui-launch)=
## Launch the GUI on your computer

Open a terminal and activate your Python environment (Python 3.11 or newer). If you need a new environment, the commands below create one in the current folder.

**macOS or Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows PowerShell**

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
```

Install DensiCell with its GUI extra, then launch it. For later sessions, activate the same environment and run just the second command.

```bash
python -m pip install --upgrade "densicell[gui]"
densicell gui
```

Open `http://127.0.0.1:8501` in your browser. Keep the terminal open while you work. The **Single image** tab opens with two case studies, so you can try the complete workflow before uploading any images.

```{figure} images/gui/launch.png
:alt: DensiCell's Single image tab with the two bundled microscopy case studies and their Run buttons.

The two case studies come from BBBC039. A06 · Site 6 illustrates crowding, and B20 · Site 2 illustrates seeding uniformity.
```

## Analyze one image

Leave the sidebar at its defaults and click **Run A06 · Site 6 case study** under **Single image → Case studies**. **Estimated nuclei** gives the count for the entire field. The estimate can be fractional because DensiCell sums a density map across the image.

In **Prediction view**, select **Heatmap** to compare the original image with its local density. Switch to **Crowded regions** to highlight pixels above the crowding threshold in orange. The default threshold is 1.5 times this field’s mean local density. **Crowded area** gives the percentage of the field above that threshold. **Regional variation (CV)** measures how unevenly nuclei are distributed across grid regions.

```{figure} images/gui/analyze.png
:alt: A06 microscopy image beside its density heatmap. Above the images are the estimated count, crowded area and regional CV.

With the defaults, A06 has an estimated 74.3 nuclei, 29.5% crowded area and a regional CV of 1.005. **Linked zoom** lets you inspect the same patch in the image and heatmap.
```

For your own field, select **Upload image**, choose a 2D microscopy image and check the preview. For a multichannel image, open **Advanced settings → Select a stain channel** and enter the zero-based index of the nuclear stain. If you know the pixel dimensions, select **Use physical pixel size** and enter both width and height in µm. Click **Analyse image**. Calibrated densities are reported in nuclei/mm².

```{figure} images/gui/upload.png
:alt: Upload image selected with a TIFF preview and the Analyse image button.

The preview lists the filename, image dimensions and channel count. Here the bundled TIFF was uploaded through the same control you would use for your own field.
```

## Explore the measurements after analysis

Scroll below the heatmap to the regional density histogram. Each bar counts grid regions whose estimated count per unit area falls within the interval on the horizontal axis. Hover over a bar to read its density range and number of regions. Each grid region contributes once, including partial regions at the image edges. Open **Region measurements** to inspect individual regions.

```{figure} images/gui/region-histogram.png
:alt: Histogram of A06 regional densities. Most of its 99 regions fall in the two lowest density intervals, with a few above 15 nuclei per 10,000 square pixels.

With a 64-pixel grid, 55 of the 99 regions in A06 fall in the lowest density interval. The heatmap shows where the denser regions occur.
```

Try these changes on A06. The GUI recalculates measurements from the existing prediction as you adjust the controls. You can also do this with uploaded images and completed batches.

1. In **Advanced settings**, change **Region width (pixels)** from 64 to 128. The histogram and regional CV now describe 30 larger regions instead of 99. The whole-field estimate stays at 74.3 nuclei.
2. Increase **Neighbourhood bandwidth (pixels)** to smooth the heatmap over a wider area. Select **Crowded regions** and adjust **Crowding rule** to see how the cutoff changes the highlighted area.
3. If you know the specimen pixel dimensions, enable **Use physical pixel size** and enter the width and height in µm. The density axis and table now use nuclei/mm².

For the shared-scale example below, restore the defaults of 64-pixel regions, 24-pixel bandwidth, no physical calibration, and a crowding cutoff of 1.5 times the image mean. When working with your own images, changing the stain channel or model requires a fresh analysis.

## Compare fields on a shared density scale

1. Open **Batch analysis**. Under **Image source**, select **Bundled examples**, then click **Analyse batch (2 images)**.
2. In **Image summaries**, select the row for `field_01.tif`. Under **Density colour scale**, choose **Shared across batch** and leave **Prediction view** on **Heatmap**.
3. Select `field_02.tif` in the same table. The viewer switches to the second field. The colour bar beneath the heatmap keeps the same limits, so a given colour represents the same local density in both fields.

```{figure} images/gui/shared-scale.png
:alt: B20 selected in the two-row batch summary, with Shared across batch active and a heatmap ranging from 0 to 8.7 nuclei per 10,000 square pixels.

Both heatmaps now span 0 to 8.7 nuclei per 10,000 pixels². B20 reaches the top of that scale. A06 peaks at 7.72, so its densest patch appears less bright.
```

For your own batch, choose **Upload files**. The local GUI also accepts a **Local folder** and supports up to 20 images. The hosted demo accepts up to two fields per batch. Shared colours require compatible fields, including matching units, calibration, model and spatial settings. For a worked example of choosing the stain channel and calibrating a batch, see {doc}`comparing-fields`.

The default crowding rule still uses each field’s own mean. To compare the area above one numerical cutoff, choose **Shared absolute density** under **Crowding rule**.

If your fields have different pixel sizes, supply both `pixel_size_um_x` and `pixel_size_um_y` for each named image in the **Optional group or calibration CSV**. Those per-image sizes take precedence over the sidebar calibration. After replacing the metadata CSV, click **Analyse batch** again.

## Export the results

Stay in **Batch analysis**, scroll below the viewer and regional measurements, and click **Export results**. The download, `DensiCell_results.zip`, includes every successfully analyzed field in the batch. The exported figures use the selected colour scale and cover the full field, even if the viewer is zoomed in.

```{figure} images/gui/export.png
:alt: The Export results button beneath the regional measurements in the batch view.

Export after choosing the colour scale and crowding rule you want recorded in the report.
```

Extract the ZIP and open `report.html` in a browser. Keep the extracted folder together so the report can load its figures.

If any field raised a warning or failed, read **Warnings and failed images** above the measurements. For example, a constant-intensity image can yield a zero estimate because it has no usable signal. Check its warning before interpreting zero as an absence of nuclei. A failed image has a filename and reason in the same section, with a link to `errors.csv`.

| To inspect | Open |
| --- | --- |
| Estimated count, mean density, crowded area and regional CV for each field | `summary.csv` |
| Estimated count and density for each grid region | `regions.csv` |
| Heatmaps, overlays and figures highlighting crowded pixels | `heatmap.png`, `overlay.png` and `crowded.png` in each field’s folder under `images/` |
| Density values and the colour limits used in the figures | `density.npy`, `local_density.npy` and `analysis.json` in the same folder |

To compare independent experimental replicates, continue to {doc}`comparing-experimental-groups`. To stop the local app, press **Ctrl+C** in its terminal.
