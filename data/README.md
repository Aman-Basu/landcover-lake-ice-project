# Data folder

This folder holds the data read by `scripts/index.qmd`: the hexagons and their land-cover and human-pressure variables, the lake ice records and the lake table, the lake-level values already extracted from the public climate and land-cover products, and the saved results of the slow steps. Every file is ready for direct analysis: the code reads it as it is, and no raster or product is processed in `scripts/index.qmd`.

The datasets support three parts of the analysis:

1. **Regional landscape clusters**: lake ice phenology among four landscape clusters of the 100 km equal-area hexagons, with and without each lake's climate.
2. **Local land cover within hexagons**: lakes compared within the same 125 km hexagon, and night and day temperature around developed lakes.
3. **Random forests of ice-on and ice-off**: land cover from 1–300 km of the shore, with and without each lake's location.

## Folder structure

```text
data/
├── hex_shp/                          # in this repository
│   ├── hex_100km_equal_area.dbf
│   ├── hex_100km_equal_area.prj
│   ├── hex_100km_equal_area.shp
│   └── hex_100km_equal_area.shx
├── model/                            # in this repository: saved results of the slow steps
├── hex_stats.csv                     # in this repository
├── ice_phenology_all.csv             # on Figshare (lake ice records)
├── lakes.csv                         # on Figshare (lake ice records)
├── lake_climate_cru.csv              # in this repository (lake-level extracts)
├── lake_climate_era5land.csv         # in this repository (lake-level extracts)
├── lake_climate_daymet.csv           # in this repository (lake-level extracts)
├── lake_elevation_daymet.csv         # in this repository (lake-level extracts)
├── lake_landcover_buffers.csv.gz     # in this repository (lake-level extracts)
└── README.md
```

`scripts/index.qmd` also writes three files here: `ice_phenology.csv` (the analysis file: 948 lakes, 24,301 lake-seasons, 1985–2024), and `ice_on_ml.csv` and `ice_off_ml.csv` (the random forest datasets).

## Hexagons

| File | Description | Use |
|---|---|---|
| `hex_shp/` | Shapefile of the equal-area hexagons, 100 km wide (flat side to flat side; 8,660 km² each; EPSG:5070). The grid covers the lakes with coordinates, and the 106 hexagons that hold at least one of them are kept. Column `hex_id`. Keep the four components (`.shp`, `.shx`, `.dbf`, `.prj`) together. | Each lake takes the landscape cluster of its hexagon; map of the clusters (Figure 2c). |
| `hex_stats.csv` | One row per hexagon (`hex_id`). Each variable is the mean over the years of its dataset: `Developed_mean`, `Forest_mean`, `Planted_Cultivated_mean` (% of the classified Annual NLCD pixels), `night_light_mean` (harmonized DMSP–VIIRS night light), `total_waste_discharged_m3_d` (HydroWASTE discharge, m³ per day), `footprint_mean` (Human Footprint), `influance_mean` (human modification, stored on the 0–65,535 scale of the source rasters), `population_mean` (GlobPOP, total of the cells), `nonrenewable_total_capacity_mw` and `renewable_total_capacity_mw` (WRI power plants, MW), `road_density_mean` (GRIP, m/km²). The other land-cover columns (`Barren_mean`, `Herbaceous_mean`, `Shrubland_mean`, `Water_mean`, `Wetlands_mean`) are not used. | The 11 variables above: k-means clustering, PCA biplot and radar plot (Figure 2a–b), and the description of the clusters (Appendix S1: Table S5). |

## Lake ice records

`ice_phenology_all.csv` and `lakes.csv` are not in this repository: they are shared on Figshare (DOI to be added). Download them into this folder.

| File | Description | Use |
|---|---|---|
| `ice_phenology_all.csv` | One row per lake and ice season (43,159 lake-seasons of 2,705 lakes; seasons labeled by the year they start, 1842–2025, with dates from 1843 to 2025). Compiled from the Community Lake Ice Collaboration (CLIC; Sharma et al. 2023; 1,143 lake records) and the Minnesota DNR records (Walsh et al. 2025; 1,980 lakes), with duplicate records of one lake merged and implausible dates removed (Appendix S1: Section S1, Figure S1). Main columns: `lake_id`, `year`, `ice_on_date`, `ice_off_date`, `ice_on_doy` and `ice_off_doy` (days since 1 September), `source` (CLIC or DRUM), `qc_flags`. | Lake inclusion, the ice metrics and the random forest datasets. |
| `lakes.csv` | One row per lake (2,705 lakes): `lake_id`, `state`, `lat`, `lon` and `coord_source`; `source`, `source_codes` and `merged_ids` (the records merged into the lake); the LAGOS-US match (`lagoslakeid`, `lagos_method`, `lagos_dist_m`, `lagos_area_km2`) and the HydroLAKES match (`Hylak_id`, `hylak_method`, `hylak_dist_m`, `hylak_area_km2`); `lake_area_km2`, `shore_len_m` and `shore_dev` (LAGOS-US LOCUS), `max_depth_m` (LAGOS-US DEPTH), `dnr_km2`; the period of each event (`n_on`, `on_first`, `on_last`, `n_off`, `off_first`, `off_last`), `inclusion`, `include` and `shared_polygon_flag`. | Lake characteristics; the inclusion is recomputed in the code and checked against `include`. |

> 🚨 **Note:** <span style="color:red">These files will be shared publicly soon.</span>

## Lake-level extracts of the public products

Values extracted at each of the 948 study lakes. All seasons are labeled by the year they start; `window` is the part of the season the value covers.

| File | Description | Use |
|---|---|---|
| `lake_landcover_buffers.csv.gz` | Annual NLCD land-cover pixels within *b* km of the shore of each lake, for every NLCD year (1985–2024). The shore is approximated by a circle with the lake's LAGOS-US area. Columns: `lake_id`, `nlcd_year`, `buffer_km` (1–30 km in steps of 1 km, from 30 m pixels; 35–150 km in steps of 5 km and 160–300 km in steps of 10 km, adding the 30 m pixels within 30 km to 240 m and 480 m overviews beyond), `n_valid` (classified pixels), `n_dev` (developed), `n_forest` (forest) and `n_cult` (planted-cultivated). The share of a class is `100 * n_class / n_valid`. | Land cover within 10 km (clusters, within-hexagon models, random forests), within 1–30 km (Appendix S1: Figure S5), within each forest's own buffer (Figures S7 and S8) and within 1–300 km (Figure S9, Table S7). |
| `lake_climate_cru.csv` | CRU TS 4.10 (0.5°) values of the cell of each lake, seasons 1980–2024. Columns: `lake_id`, `cell`, `var`, `window`, `year`, `value`. Mean temperature (`tave`, °C) for October–December (`fall`), February–April (`spring`), December–February (`djf`) and November–March (`nm`); temperature, precipitation (`precip`, mm/month) and cloud cover (`cloud`, %) for September–February (`ml_ice_on`) and December–May (`ml_ice_off`). | Background temperature and warming rate; predictors of the random forests; background temperature of the night and day test. |
| `lake_climate_era5land.csv` | ERA5-Land (0.1°) 2 m temperature (`t2m`, °C) of the cell of each lake for `fall`, `spring` and `djf`, seasons 1980–2024. Columns as in the CRU TS file. | Finer climate in the climate-bias test and the within-hexagon models. |
| `lake_climate_daymet.csv` | Daymet V4 (1 km) daily minimum (`tmin`), maximum (`tmax`) and mean (`tmean`) temperature (°C) of the pixel of each lake, averaged over `fall`, `djf`, `spring` and `nm`, seasons 1991–2019 (October 1991 to April 2020). Columns: `lake_id`, `var`, `window`, `year`, `value`. | Night and day temperature (Appendix S1: Section S7, Figure S6). |
| `lake_elevation_daymet.csv` | Elevation of the Daymet pixel of each lake (`lake_id`, `elevation_m`). | Covariate of the within-hexagon models and of the night and day test. |

## Saved results of the slow steps (`model/`)

Chunks marked `eval: false` in `scripts/index.qmd` write these files, and the chunk after each reads them, so the report renders without rerunning the grid searches, the resampling and the random forests.

| File | Description |
|---|---|
| `hexagon_placements.rds` | The hexagon of every lake in 500 random placements of each of 61 hexagon widths (10–315 km). |
| `scale_search.rds` | Development effects, with and without the finer climate, for the mean ice-off and the ice-on trend at every width and buffer: used to choose each random forest's own buffer. |
| `scale_search_regional.rds` | Mean climate bias of the SDs and trends of ice-on and ice-off by width and buffer: used to choose the 125 km width. |
| `hexagon_placements_125km.rds` | The 500 placements of the 125 km grid. |
| `effects_125km.rds` | Development effects within 125 km hexagons, as modeled and with the finer climate, and with land cover within 1–30 km of the shore. |
| `night_test_125km.rds` | Daymet night and day temperature per 10 percentage points of developed land within 125 km hexagons (500 placements, 100 hexagon resamples each). |
| `rf_ice_on_*.rds`, `rf_ice_off_*.rds` | Random forests without land cover, with land cover within 10 km, and with land cover within each event's own buffer: test performance, permutation importance and the profiles of % developed. |
| `rf_location_*.rds`, `rf_location_developed_*.rds` | The random forests with land cover from 1–300 km, with and without the lake's latitude and longitude, on the spatiotemporal test split, and the partial dependence and accumulated local effects of % developed. |

## Public products

| Dataset | Resolution | Used for | Source |
|---|---|---|---|
| Annual NLCD Collection 1 (ver. 1.1) | 30 m; annual, 1985–2024 | land cover around each lake; hexagon variables | U.S. Geological Survey (2024) |
| CRU TS 4.10 temperature, precipitation, cloud cover | 0.5°; monthly | background climate; random forest predictors | Harris et al. (2020) |
| ERA5-Land 2 m temperature | 0.1°; monthly | finer climate | Muñoz-Sabater et al. (2021) |
| Daymet V4 minimum and maximum temperature, elevation | 1 km; daily | night and day temperature; elevation | Thornton et al. (2021) |
| LAGOS-US LOCUS v1.0 and DEPTH v1.0 | lake | lake matching, area, shoreline, maximum depth | Cheruvelil et al. (2021); Stachelek et al. (2021) |
| HydroLAKES v1.0 | lake | locating CLIC lakes without coordinates; lake matching | Messager et al. (2016) |
| Human Footprint, human modification, night light, GlobPOP population, GRIP road density, WRI power plants, HydroWASTE | 300 m to 5 arc-minutes; plant locations | hexagon variables (`hex_stats.csv`) | Mu et al. (2022, 2024); Theobald et al. (2020); Li et al. (2023); Liu et al. (2024); Meijer et al. (2018); Byers et al. (2018); Ehalt Macedo et al. (2022) |

The years used from each dataset are listed in Appendix S1: Table S1.

## Notes

- Files are read relative to the project root with `here::here()`.
- The `model/` files are derived results. Deleting them and setting the `eval: false` chunks to `eval: true` reruns the whole analysis (about an hour on 14 cores).

## References

- Byers, L., J. Friedrich, R. Hennig, A. Kressig, X. Li, L. Malaguzzi Valeri, and C. McCormick. 2018. A global database of power plants. World Resources Institute, Washington, D.C., USA.
- Cheruvelil, K. S., P. A. Soranno, I. M. McCullough, K. E. Webster, L. K. Rodriguez, and N. J. Smith. 2021. LAGOS-US LOCUS v1.0: Data module of location, identifiers, and physical characteristics of lakes and their watersheds in the conterminous U.S. Limnology and Oceanography Letters 6:270–292.
- Ehalt Macedo, H., B. Lehner, J. Nicell, G. Grill, J. Li, A. Limtong, and R. Shakya. 2022. Distribution and characteristics of wastewater treatment plants within the global river network. Earth System Science Data 14:559–577.
- Harris, I., T. J. Osborn, P. Jones, and D. Lister. 2020. Version 4 of the CRU TS monthly high-resolution gridded multivariate climate dataset. Scientific Data 7:109.
- Li, X., Y. Zhou, M. Zhao, and X. Zhao. 2023. Harmonization of DMSP and VIIRS nighttime light data from 1992–2021 at the global scale. Version 8. figshare. https://doi.org/10.6084/m9.figshare.9828827.v8
- Liu, L., X. Cao, S. Li, and N. Jie. 2024. A 31-year (1990–2020) global gridded population dataset generated by cluster analysis and statistical learning. Scientific Data 11:124.
- Meijer, J. R., M. A. J. Huijbregts, K. C. G. J. Schotten, and A. M. Schipper. 2018. Global patterns of current and future road infrastructure. Environmental Research Letters 13:064006.
- Messager, M. L., B. Lehner, G. Grill, I. Nedeva, and O. Schmitt. 2016. Estimating the volume and age of water stored in global lakes using a geo-statistical approach. Nature Communications 7:13603.
- Mu, H., X. Li, Y. Wen, J. Huang, P. Du, W. Su, S. Miao, and M. Geng. 2022. A global record of annual terrestrial Human Footprint dataset from 2000 to 2018. Scientific Data 9:176.
- Mu, H., X. Li, Y. Wen, J. Huang, P. Du, W. Su, S. Miao, and M. Geng. 2024. An annual global terrestrial Human Footprint dataset from 2000 to 2018. Version 7. figshare. https://doi.org/10.6084/m9.figshare.16571064.v7
- Muñoz-Sabater, J., E. Dutra, A. Agustí-Panareda, C. Albergel, G. Arduini, G. Balsamo, S. Boussetta, M. Choulga, S. Harrigan, H. Hersbach, B. Martens, D. G. Miralles, M. Piles, N. J. Rodríguez-Fernández, E. Zsoter, C. Buontempo, and J.-N. Thépaut. 2021. ERA5-Land: a state-of-the-art global reanalysis dataset for land applications. Earth System Science Data 13:4349–4383.
- Sharma, S., L. S. Lopez, A. Basu, K. Blagrave, D. Bazely, G. Bove, and K. Stewart. 2023. An introduction to the Community Lake Ice Collaboration: a long-term lake ice phenology community science project spanning 1000 lakes and over 30 years. Limnology and Oceanography Bulletin 32:74–77.
- Stachelek, J., L. K. Rodriguez, J. Díaz Vázquez, A. Hawkins, E. Phillips, A. Shoffner, I. M. McCullough, K. B. S. King, J. Namovich, L. A. Egedy, M. Haite, P. J. Hanly, K. E. Webster, K. S. Cheruvelil, and P. A. Soranno. 2021. LAGOS-US DEPTH v1.0: Data module of observed maximum and mean lake depths for a subset of lakes in the conterminous U.S. Environmental Data Initiative.
- Theobald, D. M., C. Kennedy, B. Chen, J. Oakleaf, S. Baruch-Mordo, and J. Kiesecker. 2020. Earth transformed: detailed mapping of global human modification from 1990 to 2017. Earth System Science Data 12:1953–1972.
- Thornton, P. E., R. Shrestha, M. Thornton, S.-C. Kao, Y. Wei, and B. E. Wilson. 2021. Gridded daily weather data for North America with comprehensive uncertainty quantification. Scientific Data 8:190.
- U.S. Geological Survey. 2024. Annual NLCD Collection 1 Science Products (ver. 1.1, June 2025). U.S. Geological Survey data release. https://doi.org/10.5066/P94UXNTS
- Walsh, J. R., C. I. Rounds, K. Vitense, H. K. Masui, K. A. Blumenfeld, P. J. Boulay, S. M. Thomas, A. E. Honsey, N. S. Blinick, C. L. Rude, J. A. Bacon, A. A. LaRoque, T. C. C. Leão, and G. J. A. Hansen. 2025. Variable phenology but consistent loss of ice cover on 1213 Minnesota lakes. Limnology and Oceanography Letters 10:506–515.
