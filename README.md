# landcover-lake-ice-project

This repository contains Quarto-based R code and supporting data for the article "Elucidating the influence of land cover on ice phenology across lakes in the northern contiguous United States"

![DOI](https://img.shields.io/badge/DOI-coming%20soon-lightgrey)

🌐 **Rendered HTML report:**\
[View the analysis report](https://aman-basu.github.io/landcover-lake-ice-project/scripts/index.html)

## Project overview

Lake ice phenology is influenced by climate, lake morphology, and surrounding landscape conditions. This project examines how regional landscape patterns and local land cover relate to lake ice timing, and separates the association with land cover from the regional climate that land cover follows.

The analysis includes:

- Lake inclusion, from the compiled ice phenology of 2,705 lakes to the 948 study lakes (each ice event keeps its longest period with enough dates; no imputation)
- Regional landscape clusters: comparison of four landscape clusters of 100 km equal-area hexagons, with and without each lake's climate
- Local land cover within hexagons: choosing the hexagon width that best holds the regional climate fixed (125 km), and comparing lakes within the same hexagon
- Night and day temperature around developed lakes (Daymet)
- Random forests of ice-on and ice-off with land cover from 1–300 km of the shore, with and without each lake's location

## Repository structure

``` text
landcover-lake-ice-project/
├── data/
│   ├── hex_shp/                  # 100 km equal-area hexagons of the regional analysis
│   ├── model/                    # Saved results of the slow steps (.rds)
│   ├── hex_stats.csv             # Hexagon-level land-cover and human-pressure variables
│   ├── lake_landcover_buffers.csv.gz  # Annual NLCD land-cover pixels within 1–300 km of each lake
│   ├── lake_climate_cru.csv      # CRU TS climate of each lake
│   ├── lake_climate_era5land.csv # ERA5-Land temperature of each lake
│   ├── lake_climate_daymet.csv   # Daymet temperature of each lake
│   ├── lake_elevation_daymet.csv # Elevation of each lake (Daymet)
│   └── README.md                 # Data files, and the lake ice records shared on Figshare
├── docs/
│   ├── scripts/
│   │   └── index.html            # Rendered Quarto HTML report
│   ├── site_libs/                # Quarto-generated website assets
│   └── search.json
├── scripts/
│   └── index.qmd                 # Main Quarto analysis document
├── _quarto.yml                   # Quarto project configuration
├── .gitignore
├── LICENSE
└── README.md
```

## How to run

1.  The lake ice records (the compiled lake ice dataset `ice_phenology_all.csv`, 2,705 lakes, and the lake table `lakes.csv`) are not in this repository. They are shared on Figshare (DOI to be added; see `data/README.md`): download them into `data/`. The lake-level extracts of the public products are already in `data/`.
2.  Render `scripts/index.qmd` with Quarto (`quarto render scripts/index.qmd`), or run its chunks in RStudio. Paths are relative to the project root through `here::here()`. The figures and tables of the manuscript and Appendix S1 are written to `output/`.
3.  Chunks marked `eval: false` are the slow steps. Their results are saved in `data/model/`, and the chunk after each loads them. To rerun everything, delete `data/model/*.rds` and set these chunks to `eval: true` (about an hour on 14 cores).

The HTML report shows the code and the figures; the tables of Appendix S1 and the other results are written as CSV files to `output/`.

R packages: here, tidyverse, sf, maps, future, future.apply, factoextra, rstatix, zyp, mgcv, fixest, ranger, blockCV, mlr3, mlr3learners, mlr3tuning, mlr3spatiotempcv, DALEX, pdp, ggradar, ggrepel, patchwork, knitr.
