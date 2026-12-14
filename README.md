# Downscaling WaPOR Evapotranspiration to 30 m with Random Forest

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25190734.svg)](https://doi.org/10.5281/zenodo.25190734)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

This repository downscales monthly actual evapotranspiration (ETa) from **FAO WaPOR v3 Level 1 (300 m)** to **30 m** using a Random Forest regression model trained on Landsat 8/9 spectral indices and land surface temperature. The 30 m prediction is then checked against the independent **WaPOR v3 Level 3 (20 m)** product.

The worked example is the **Mwea Irrigation Scheme, Kenya**, for **October 2018**.

---

## Method overview

```
Landsat 8+9 (30 m)  ──►  6 predictors: NDVI, EVI, SAVI, NDWI, NDMI, LST
        │
        ├── aggregated (mean) to 300 m ──┐
        │                                ├──► training pairs ──► Random Forest
WaPOR v3 L1 ETa (300 m) ─────────────────┘                          │
                                                                    ▼
Landsat predictors at 30 m ──────────────────────────────► 30 m ETa prediction
                                                                    │
WaPOR v3 L3 ETa (20 m, resampled to 30 m) ──────────────► cross-validation
```

1. **Data download**
   - Landsat 8 and 9 Collection 2 Level-2 scenes are merged for the target month through Google Earth Engine, cloud-masked with `QA_PIXEL` (dilated cloud, cloud, cloud shadow, snow), scaled to physical units and reduced to a median composite.
   - WaPOR v3 L1 (300 m) and L3 (20 m) monthly AETI rasters are streamed from FAO, clipped to the study area and scaled by 0.1 to mm/month.
2. **Training data.** The 30 m index stack is averaged onto the WaPOR L1 300 m grid. Pixels where ETa and all six predictors are valid (and ETa > 0) become training samples, with their x/y coordinates kept for spatial splitting.
3. **Spatial block splitting.** The study area is divided into a 10 × 10 grid of blocks. Whole blocks are assigned to each set so that training and test pixels are spatially separate:
   - 80% of blocks form the training pool (split again into 75% sub-training and 25% validation)
   - 20% of blocks are held out as the final test set
4. **Hyperparameter tuning** on the validation blocks, repeated over 100 random seeds:
   - `mtry` (`max_features`) tested from 1 to 6
   - `n_estimators` tested from 50 to 1000 in steps of 50
5. **Permutation importance** (mean decrease in R²) on the validation blocks, over 100 iterations.
6. **Final test.** The model is retrained on the full 80% pool and evaluated on the unseen 20% test blocks, over 100 seeds to check stability.
7. **Downscaling.** The trained model is applied to the 30 m Landsat predictors and the output is clipped to the scheme boundary.
8. **Cross-validation.** WaPOR L3 (20 m) is bilinearly resampled to the 30 m prediction grid and compared pixel by pixel (R², RMSE, MAE, bias).

---

## Results (Mwea, October 2018)

| Step | Result |
|---|---|
| Training pixel pairs at 300 m | 1,062 (578 sub-train / 250 validation / 234 test) |
| Best `mtry` (mean of 100 runs) | 1 (validation RMSE 7.92 mm/month) |
| `n_estimators` | Error flattens with more trees; 400 used for the final model |
| Test blocks, 100 runs | R² = 0.699 ± 0.003, RMSE = 8.63 ± 0.05 mm/month |
| 30 m prediction vs WaPOR L3 | R² = 0.662, RMSE = 16.84, MAE = 10.14, bias = +8.88 mm/month |

**Permutation importance (decrease in R², mean of 100 runs):** NDVI 0.164, LST 0.129, EVI 0.021, SAVI 0.014, NDWI 0.006, NDMI −0.013.

NDVI and LST carry most of the predictive information. The positive bias against WaPOR L3 shows that the 30 m prediction tends to be higher than the L3 product for this month.

---

## Repository structure

The Python modules are imported as a `helpers` package by the notebook, so they should sit in a `helpers/` folder:

```
.
├── README.md
├── LICENSE                      # MIT
├── CITATION.cff                 # Citation metadata
├── codemeta.json                # Software metadata
├── .zenodo.json                 # Zenodo DOI metadata
├── .gitignore
├── Random_Forest.ipynb          # Full workflow: training, tuning, importance, testing, downscaling, validation
├── environment.yml              # Conda environment
├── helpers/
│   ├── __init__.py
│   ├── gee_auth.py              # Google Earth Engine authentication
│   ├── Landsat_download.py      # Landsat 8/9 cloud masking, indices (NDVI, EVI, SAVI, NDWI, NDMI, LST), export
│   ├── ETa_wapor_v3_download.py # WaPOR v3 L1 (300 m) and L3 (20 m) monthly ETa download and clipping
│   ├── training_samples.py      # 30 m → 300 m aggregation and training-pair extraction
│   └── models.py                # Preprocessing, spatial block split, RF training and plotting helpers
├── input_data/                  # Downloaded rasters (not tracked)
├── study_area/                  # AOI GeoJSON, e.g. Mwea_Scheme.geojson
└── RF_hyperparameters_output/   # Figures, CSVs and GeoTIFF outputs (not tracked)
```

---

## Installation

```bash
git clone https://github.com/danushkumar1827/evapotranspiration_downscaling.git
cd evapotranspiration_downscaling
conda env create -f environment.yml
conda activate condaml
pip install contextily   # used in the notebook, not yet in environment.yml
```

GDAL, rasterio and geopandas are installed from conda-forge to avoid GDAL linking problems.

### Google Earth Engine

You need a Google Earth Engine account and a Cloud project.

- **Interactive (local use):** if no service-account key is found, `ee_authenticate()` opens a browser for sign-in.
- **Service account (automated runs):** place your key at `helpers/waterinfor-service-account.json`.

> ⚠️ Never commit the service-account JSON. It is listed in `.gitignore`.

---

## Usage

### 1. Download the input data

```python
import json
import geopandas as gpd
from helpers.Landsat_download import download_landsat_indices_30m
from helpers.ETa_wapor_v3_download import (
    download_wapor_v3_L1_eta_data,
    download_wapor_v3_L3_eta_data,
)

YEAR, MONTH = 2018, 10
aoi = gpd.read_file("study_area/Mwea_Scheme.geojson").to_crs("EPSG:4326")
aoi_geojson = json.loads(aoi.to_json())

# Landsat 8+9 index stack at 30 m
download_landsat_indices_30m(
    aoi, YEAR, MONTH, max_cloud=30,
    output_file=f"input_data/landsat_indices_30m_{YEAR}-{MONTH:02d}.tif",
)

# WaPOR v3 L1 (300 m) – training target
download_wapor_v3_L1_eta_data(YEAR, MONTH, "input_data", aoi_geojson)

# WaPOR v3 L3 (20 m) – independent validation
download_wapor_v3_L3_eta_data(YEAR, MONTH, "input_data", aoi_geojson, region_id="KMW")
```

`region_id` is the WaPOR L3 region code (`KMW` = Mwea, Kenya). L3 data only exist for the WaPOR Level 3 pilot areas.

### 2. Run the model

Open `Random_Forest.ipynb`, set the paths in the first cell (`root`, `YEAR`, `MONTH`, `AOI_FILE`) and run the cells in order.

---

## Outputs

| File | Description |
|---|---|
| `correlation_matrix.png` | Pearson correlation between predictors and ETa at 300 m |
| `spatial_split_map.png` | Spatial block split into train, validation and test |
| `RF_mtry_Optimization_Plot.png` | Validation RMSE vs `mtry` (100 runs, ±1 SD) |
| `RF_Ntree_Sensitivity_100_iters.png` | Validation RMSE vs number of trees |
| `FINAL_Consolidated_Importance.png`, `Feature_Importance_Stats.csv` | Permutation importance |
| `RF_Stability_Metrics_100_Iterations.png` | Distribution of test R² and RMSE |
| `RF_Spatial_30m_ETa_Prediction.tif` | Downscaled 30 m ETa (mm/month), clipped to the AOI |
| `WaPOR_L3_Resampled_30m.tif` | WaPOR L3 resampled to the prediction grid |
| `Cross_Validation_30m_vs_WaPOR_L3.png` | Predicted 30 m ETa vs WaPOR L3 scatter plot |

---

## Limitations

- The model is trained at 300 m and applied at 30 m, so it assumes the relationship between the indices and ETa holds across scales.
- WaPOR L3 is itself a modelled product, so the cross-validation measures agreement with WaPOR L3 rather than accuracy against ground measurements.
- Results are for a single month (October 2018) and one irrigation scheme.

---

## Data sources

- **FAO WaPOR v3**: actual evapotranspiration and interception (AETI), monthly, L1 and L3. <https://data.apps.fao.org/wapor>
- **Landsat 8 and 9 Collection 2 Level-2** (USGS), accessed through Google Earth Engine: `LANDSAT/LC08/C02/T1_L2`, `LANDSAT/LC09/C02/T1_L2`

WaPOR data are © FAO and reused under the [FAO Statistical Database Terms of Use](https://www.fao.org/contact-us/terms/db-terms-of-use) (CC BY 4.0 with additional terms). Landsat data are courtesy of the U.S. Geological Survey. This repository contains no downloaded data. The scripts fetch the data directly from the providers.

---

## How to cite

Please cite this software using the metadata in [`CITATION.cff`](CITATION.cff). GitHub also shows a **"Cite this repository"** button in the sidebar.

> Raghu, D. (2026). *Evapotranspiration downscaling: Random Forest downscaling of WaPOR v3 ETa from 300 m to 30 m using Landsat 8/9* (Version 1.0.0) [Software]. Zenodo. https://doi.org/10.5281/zenodo.25190734

Source code: https://github.com/danushkumar1827/evapotranspiration_downscaling  
Archived version (v1.0.0): [10.5281/zenodo.25190734](https://doi.org/10.5281/zenodo.25190734)

---

## FAIR metadata

| File | Purpose |
|---|---|
| `LICENSE` | MIT licence for the code |
| `CITATION.cff` | Citation metadata (read by GitHub and Zenodo) |
| `codemeta.json` | Machine-readable software metadata (CodeMeta 3.0) |
| `.zenodo.json` | Metadata used by Zenodo to mint a DOI for each GitHub release |

Persistent identifier: DOI [10.5281/zenodo.25190734](https://doi.org/10.5281/zenodo.25190734) (archived on Zenodo)

---

## License

The code is released under the [MIT License](LICENSE).

## Author

**Danush Raghu**, Faculty of Geo-Information Science and Earth Observation (ITC), University of Twente
ORCID: [0009-0004-4891-7165](https://orcid.org/0009-0004-4891-7165) · danushkumar1827@gmail.com

Developed as an MSc course assignment at ITC, University of Twente.
