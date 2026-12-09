# Data

Raw and processed data are not in the repository, except for the hand-drawn labels. All data were processed in UTM zone 35N (EPSG:32635).

| Dataset | Provider / access | Date | Format | Licence / sharing |
|---|---|---|---|---|
| PlanetScope surface reflectance (harmonised to Sentinel-2) | Planet Education and Research Program | 23 Mar 2017, 7 Apr 2026 | GeoTIFF, 3 m | not shareable |
| Sentinel-2 L2A | Microsoft Planetary Computer (downloaded in notebook 01) | spring 2017, 2021, 2026 | GeoTIFF, 10 m | Copernicus, free and open |
| ESA WorldCover 2021 | Microsoft Planetary Computer (downloaded in notebook 01) | 2021 | GeoTIFF, 10 m | CC BY 4.0 |
| Natura 2000 | European Environment Agency | end 2024 | GeoPackage | EEA, reuse with attribution |
| Airbnb listings | Inside Airbnb (insideairbnb.com/get-the-data), South Aegean | Sep 2026 | CSV | CC BY 4.0 |
| Hand-drawn building outlines | own (`labels/buildings.gpkg`) | 2017, 2026 | GeoPackage | shared in this repository |

Manual steps: download the PlanetScope images into `raw/raster/`, Natura 2000 into `raw/vectors/` and the Airbnb file into `raw/airbnb/`. Everything else is created by the notebooks.

Labels: layer `buildings_2026` has 405 outlines in 17 squares of 600 m; layer `buildings_2017` has 78 outlines in the 4 test squares.# Data

- **PlanetScope** (2017, 2026): Planet Education and Research Program, not shared
- **Sentinel-2 and ESA WorldCover**: downloaded in notebook 01 from Microsoft Planetary Computer
- **Natura 2000** (end 2024): European Environment Agency
- **Airbnb listings** (September 2026): Inside Airbnb
- **Hand-drawn building outlines**: `labels/buildings.gpkg` (2026: 17 squares; 2017: 4 test squares)
