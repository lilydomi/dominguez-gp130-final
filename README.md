# Aftershock Analysis: Napa and Northridge

This project compares aftershock activity following the 2014 South Napa and 1994 Northridge earthquakes.

## Scientific question

How do the aftershock decay patterns and spatial distributions differ between the two earthquakes? How sensitive are the estimated decay parameters to the magnitude cutoff and the time after the mainshock when the analysis begins?

## Workflow

The analysis is organized as a Jupyter notebook so each step can be run and inspected.

1. Download and clean earthquake catalogs using ObsPy.
2. Map aftershocks and nearby mapped faults.
3. Fit the modified Omori law using maximum likelihood.
4. Estimate a 95% confidence interval for the decay exponent, `p`.
5. Test how fitted parameters change with different magnitude cutoffs and start times.
6. Plot aftershock depth cross-sections and spatial patterns.

The main quantitative results are the fitted Omori parameters (`K`, `p`, and `c`), the confidence interval for `p`, the number of events used, and the sensitivity tests.

## Project files

- `aftershock_analysis.ipynb` — the analysis notebook; run cells from top to bottom.
- `requirements.txt` — Python packages needed to run the notebook.
- `data/` — location for the optional USGS Quaternary Fault and Fold Database shapefile.
- `outputs/` — generated catalogs, tables, and figures.

## Installation and use

Use Python 3.10–3.12. From the project folder, install the dependencies:

```bash
pip install -r requirements.txt
pip install jupyter
```

Launch Jupyter from the project folder:

```bash
jupyter lab
```

Open `aftershock_analysis.ipynb` and run the cells from top to bottom. An internet connection is required to download the earthquake catalogs. Results and figures are saved in `outputs/`.

## Fault database

To include mapped fault traces on the maps, place the complete USGS Quaternary Fault and Fold Database shapefile components in `data/`. Name the main file `Qfaults_US_Database.shp` and keep its companion `.shx`, `.dbf`, and projection files in the same folder. The fault database is optional; the notebook can run without it.
