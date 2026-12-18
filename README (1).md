# AgroFusion Challenge — Crop-Type Classification

This project investigates the reproducibility of crop-type classification using the AgroFusion dataset. We use Random Forest for seasonal wheat detection and compare STUMPY (matrix profile), Random Forest and LightGBM for monthly four-crop classification.

We evaluate model performance within the training countries, in unseen countries and across survey years. The original authors' models could not be reproduced in our environment because of dependency issues with `eumap`.

## Data

We use LUCAS observations, Sentinel-2 NDVI, 2 m air temperature and total precipitation for 2018 and 2022.

The LUCAS label files are included in [data/](data/). The larger satellite and weather files are not included; download them, along with the validity masks, from [AgroFusion on Zenodo](https://doi.org/10.5281/zenodo.21641411) (version 1.1; confirm the release used). No new data were collected.

Keep the included LUCAS files in place and organise the other downloaded files locally as follows:

```text
Agrofusion-challenge/
├── Notebooks/
├── Figures_maps/
├── data/
│   ├── LUCAS_2018_LULC.csv
│   ├── LUCAS_2022_LULC.csv
│   ├── Sentinel_2/
│   │   ├── S2_2018.npz
│   │   └── S2_2022.npz
│   ├── Validity_Mask/
│   │   ├── validity_mask_2018.csv
│   │   └── validity_mask_2022.csv
│   └── ERA5_Weather/
│       ├── ERA5_2018.npz
│       └── ERA5_2022.npz
├── results/          # Generated prepared data
├── results_stumpy/   # Generated model results
├── LICENSE
└── README.md
```

## Getting started

Clone the repository and install the required Python packages in a separate environment.

```bash
git clone https://github.com/Dion848/Agrofusion-challenge.git
cd Agrofusion-challenge
python -m venv .venv
```

Activate the environment (`.\.venv\Scripts\Activate.ps1` on Windows PowerShell, or `source .venv/bin/activate` on Linux/macOS). For an initial run:

```bash
python -m pip install numpy pandas matplotlib scikit-learn stumpy lightgbm numba scipy llvmlite jupyterlab ipykernel
python -m jupyterlab
```

For an exact rerun, use the Python version in the completed run's `run_config.json` and the package versions in its `requirements_run.txt`, if available.

## Reproducing the monthly classification

Run the following notebooks in order, from fresh kernels.

| Step | Notebook | Purpose |
|---|---|---|
| 1 | [01_prepare_crop_weather_dataset.ipynb](Notebooks/01_prepare_crop_weather_dataset.ipynb) | Extract and prepare NDVI, temperature and precipitation |
| 2 | [02_classify_crop_weather.ipynb](Notebooks/02_classify_crop_weather.ipynb) | Train and evaluate STUMPY, Random Forest and LightGBM |
| 3 | [03_report_crop_weather.ipynb](Notebooks/03_report_crop_weather.ipynb) | Recalculate metrics and generate tables and figures |

Before running, update the paths to your local project directory. Keep the output and input paths consistent across all notebooks; Jupyter's working directory may differ from the project root.

- **Preparation:** Set `DATA_DIR` to the project root and `OUT_DIR` to its `results/` folder. If the notebook expects a `Lucas_Points/` subfolder, change `LUCAS_DIR = DATA_DIR / "data"` so it reads the two LUCAS files directly from the repository's data folder. Confirm the ERA5 precipitation units before conversion. The output is `results/crop_weather_dataset.csv`.
- **Classification:** Set `DATA_PATH` to the prepared CSV and `RESULTS_DIR` to the project's `results_stumpy/` folder. Use the settings below.
- **Reporting:** Use the same `RESULTS_DIR`, set `FEATURE_SET = "NDVI+TEMP+PRECIP"` and match `RUN_MODE` to the classification run.

```python
# Classification settings used in the report
VARIABLES = ["NDVI", "TEMP", "PRECIP"]
RUN_MODE = "quick"
```

The quick mode uses seed **42**. The full mode uses five seeds (42–46), but the reported results are based on quick mode only.

## Seasonal wheat classification

The separate wheat experiment uses the following notebooks, grouped by year and task:

| Task | 2018 | 2022 |
|---|---|---|
| NDVI calculation | [2018](Notebooks/europe_NDVI_calculation_2018_V1.ipynb) | [2022](Notebooks/europe_NDVI_calculation_2022_V1.ipynb) |
| Wheat NDVI analysis | [2018](Notebooks/europe_wheat_NDVI_2018_V1.ipynb) | [2022](Notebooks/europe_wheat_NDVI_2022_V1.ipynb) |
| Random Forest | [2018](Notebooks/randomforest_wheat_2018_V1.ipynb) | [2022](Notebooks/randomforest_wheat_2022_V1.ipynb), [2022 with weather](Notebooks/randomforest_wheat_2022_ERA5version.ipynb) |

Follow the input-path and data instructions in each notebook.

## Experimental design

The monthly experiment identifies common wheat, barley, maize and rape using 36 monthly predictors. France, Germany and Poland are the training countries.

| Evaluation | Test data |
|---|---|
| Same-country | Separate samples from the training countries |
| Spatial transfer | Unseen countries |
| Temporal transfer | 2022 observations after training on 2018 data, excluding overlapping point IDs |

Models use identical test memberships within each group. Performance is assessed using accuracy, balanced accuracy and macro-F1, alongside a majority-class baseline.

## Results and reproducibility

The main outputs are generated in `results_stumpy/NDVI+TEMP+PRECIP/quick/`. These include model settings, software versions, data partitions, reference samples, individual predictions and performance tables. The reporting notebook reconstructs the metrics from saved predictions and checks data leakage and test membership.

Random Forest and LightGBM outperformed STUMPY in macro-F1 across all eight test groups in the reported run. Detailed results and limitations are provided in the final reproduction report. Additional figures and maps are available in [Figures_maps/](Figures_maps/). The seasonal wheat and monthly four-crop results should not be directly compared because their classification targets differ.

## Acknowledgements

We acknowledge the AgroFusion dataset authors and data providers. Please cite the [original dataset](https://doi.org/10.5281/zenodo.21641411) and retain its attribution as required by the CC BY 4.0 data licence. For code reuse, see the repository's [LICENSE](LICENSE).
