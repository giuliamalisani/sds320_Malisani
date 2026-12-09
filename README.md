# Building for tourism? Mapping new buildings on Sifnos

SDS320 Spatial Data Analytics, ETH Zürich, Fall 2026 — Giulia Malisani

## Summary
This project maps buildings on Sifnos (Greece) in 2017 and 2026 with deep learning semantic segmentation, and relates the change to Natura 2000 protected areas and to Airbnb listings as a proxy for tourism.

## Research questions
1. How much did the building area of Sifnos grow between 2017 and 2026?
2. How much of this growth reached Natura 2000 protected areas?
3. Does this growth coincide with tourism, measured through Airbnb listings?

## Data
See `project/data/README.md`.

## Methods
Two U-Net models (ResNet-34 encoder, `geoai` package) were compared: one trained on 10 m Sentinel-2 images with ESA WorldCover labels, one on 3 m PlanetScope images with hand-drawn building outlines. Both were tested on the same four 600 m squares. The PlanetScope model was then applied to the whole island to map new buildings, which were compared with Natura 2000 and Airbnb listings (Spearman correlation per 600 m square).

## Repository structure
- `project/notebooks/`: the four notebooks (see run order below)
- `project/data/`: data folders and `README.md` with the sources
- `project/results/figures/`: all figures
- `project/environment.yml`: conda environment

## How to run
1. **Create the environment** (needs conda or miniconda): conda env create -f project/environment.yml
2. **Activate it:** conda activate sds320
3. **Add the data** that cannot be downloaded automatically (see `project/data/README.md`):
   - PlanetScope images → `project/data/raw/raster/`
   - Natura 2000 GeoPackage → `project/data/raw/vectors/`
   - Inside Airbnb listings → `project/data/raw/airbnb/`
4. **Run the notebooks** in `project/notebooks/` in this order (the Sentinel-2 split uses the test squares from notebook 02):
   1. `01_sentinel_worldcover.ipynb`, sections 1–4
   2. `02_planet_handlabels.ipynb`
   3. `01_sentinel_worldcover.ipynb`, sections 5–10
   4. `03_results.ipynb`
   5. `04_compare_sentinel_planet.ipynb`
## Results
- Building area grew from about 120 ha to 152 ha (+26 %) (`new_builtup_2017_2026_clean.png`).
- Natura 2000 covers about a quarter of the land but only about 1 % of the building area.
- New building area and Airbnb listings per square are correlated (ρ = 0.61) (`airbnb_vs_new_builtup.png`).
- PlanetScope model F1 = 0.78–0.79, Sentinel-2 model F1 = 0.23–0.45 (`comparison_metrics_bars.png`).

## Limitations
- The two models differ in both resolution and labels, so their performance gap cannot be attributed to resolution alone.
- Both models were evaluated pixel by pixel against hand-drawn outlines, which are themselves uncertain at 3 m.
- The PlanetScope model misses part of the building area, so absolute areas are likely too low, but the estimated change is reliable.
- The link with Airbnb is a correlation, not a cause, and Airbnb covers only part of tourism.
- Only building footprints were mapped; new floors, extensions and swimming pools are not captured.
- PlanetScope images cannot be shared, so the PlanetScope part can only be rerun with own Planet access.

## AI use
Claude (Anthropic) helped adapt the course example code to my project, assisting my transition from R to Python and debugging code. All code and results were checked and revised by me.
