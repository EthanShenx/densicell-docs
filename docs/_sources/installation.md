# Installation

Use DensiCell in a Python script or notebook, or open the [hosted GUI](https://densicell-gui-version.streamlit.app/). Local analysis runs on a CPU. The package includes the trained nuclear-density model and two example microscopy images. [DensiCell on PyPI](https://pypi.org/project/densicell/)

## Install in Jupyter

Open a notebook with a Python 3.11 or newer kernel. Run this cell to install DensiCell in the environment that the notebook uses.

```ipython
%pip install --upgrade densicell
```

If you previously imported DensiCell in this session, restart the kernel after upgrading. Then run this cell to check which version the notebook is using.

```python
import densicell as dc

print(dc.__version__)
```

Once the version appears, you can analyze your first image. [Quick start](quick-start.md)

(plotting-install)=
## Install DensiCell for spatial plotting

The spatial plotting functions require DensiCell 0.4.0.6 or later. Run this cell to install a compatible release from PyPI, then restart the kernel if you already imported DensiCell.

```ipython
%pip install --upgrade "densicell>=0.4.0.6"
```

```python
import densicell as dc
print(dc.pl.__all__)
```

The list should include `density`, `hotspots`, `region_map`, `region_ecdf`, and `compare_density`. Continue to {doc}`the worked example <spatial-plots>`.

## Install the graphical interface

Open the hosted GUI to try the {ref}`six-step guided analysis <guided-analysis>` with the bundled A06 field. To run it on your own computer, follow {ref}`Launch the GUI <gui-launch>` to install the GUI extra and open the app.

## Run in Google Colab

You can also run the public example in your browser. Open the notebook and choose **Runtime → Run all**. Its first cell installs DensiCell into the Colab session. [Open the example in Colab](https://colab.research.google.com/gist/EthanShenx/4c95b46179ea83f3022c4f7bbead7d19/densicell_demo.ipynb)
