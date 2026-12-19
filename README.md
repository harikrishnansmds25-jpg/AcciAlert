# AcciAlert: Traffic Accident Hotspot Analysis and Web GIS

AcciAlert is a demonstration project that combines a Python GIS analysis pipeline with a browser-based map for exploring traffic accident hotspots and location-based alerts. The repository includes source code, configuration, synthetic sample data, generated analysis products, and a static web app. It does not provide a production road-safety service.

> **Data and safety notice:** all accident records are synthetic. Hotspot scores, classes, and alerts describe this demonstration data only; they are not real-world risk assessments. Road geometries are OpenStreetMap (OSM) mapped data, not surveyed or authoritative centrelines.

## Features

- Validates accident CSV records and road GeoJSON inputs.
- Runs planar kernel density estimation (KDE), along-road KDE, DBSCAN clustering, hotspot scoring, and GIS export.
- Generates maps, charts, reports, a GeoTIFF density raster, and a dashboard.
- Includes a static browser map with bundled data, a vehicle simulation, browser GPS tracking, and text/voice alerts.
- Keeps the original reference-line dataset and a separate OSM-aligned synthetic dataset for comparison.

## Repository contents

| Path | Purpose |
| --- | --- |
| `main.py`, `config.py` | Entry point and analysis settings, input paths, coordinate systems, and thresholds. |
| `src/` | Data preparation, validation, KDE, DBSCAN, hotspot classification, geometry export, and maps. |
| `visualization/` | Dashboard, charts, OSM map, and visualization validation/reporting. |
| `create_road_aligned_analysis.py` | Regenerates the separate road-aligned synthetic input and analysis. |
| `create_visualizations.py` | Builds visualizations from existing analysis outputs. |
| `generate_diagrams.py`, `generate_extra_diagrams.py`, `generate_full_academic_report.py`, `report_base.py` | Report and diagram generation scripts. |
| `data/` | Synthetic accident CSVs, road GeoJSON inputs, and OSM road reference data. |
| `web/` | Local development copy of the browser application and its README. |
| `docs/` | Static website source intended for GitHub Pages. |
| `outputs/` | Generated and historical analysis products, validation reports, maps, and dashboards. |
| `requirements.txt` | Python dependencies for analysis and visualization. |
| `PROJECT_STATUS_REPORT.md`, `environment_setup.md` | Detailed implementation status, data notes, environment notes, and limitations. |

No trained machine-learning model or model weights are included. KDE and DBSCAN are analysis methods run from the supplied scripts and configuration.

## Architecture and workflow

```text
Synthetic CSV + road GeoJSON
             |
             v
       main.py + config.py
             |
             v
  Prepare and validate inputs (src/data_preparation.py, src/validation.py)
             |
             +--> KDE and road KDE (src/kde_analysis.py)
             +--> DBSCAN (src/dbscan_analysis.py)
                         |
                         v
      Hotspot scoring and classification
       (src/hotspot_classification.py)
                         |
                         v
 GIS exports, reports, raster, and maps (src/geometry_export.py, src/visualization.py)
                         |
                         v
          outputs/road_aligned_analysis/analysis/

Bundled GeoJSON in web/js/ and docs/js/ --> browser map, GPS demo, and alerts
```

The default pipeline uses `data/nh66_road_aligned_synthetic_accidents.csv` with `data/nh66_road_aligned_corridor.geojson`. Distances are calculated in UTM zone 43N (EPSG:32643); exported GeoJSON uses WGS 84 (EPSG:4326). The web app uses bundled JavaScript GeoJSON data and does not require GeoServer for its core map.

## Sample datasets

- `data/nh66_road_aligned_synthetic_accidents.csv`: default 50-record synthetic sample. It contains 40 NH 66 and 10 DUK Access Road events; severity totals are 30 Minor, 15 Major, and 5 Fatal.
- `data/nh66_road_aligned_corridor.geojson`: clipped mapped road geometry used by the default pipeline.
- `data/nh66_reference_based_synthetic_accidents.csv` and `data/nh66_reference_corridor.geojson`: separate reference-line example inputs; do not combine their outputs with the road-aligned run.
- `data/nh66_osm_mapped_reference.geojson` and `data/duk_osm_mapped_reference.geojson`: mapped road reference features and provenance.

The road-aligned records are synthetic coordinates placed near OSM geometry. The project status report records their offsets as within 5 m of the corresponding mapped lines. This does not verify the mapped lines against surveyed roads or validate the records as observed accidents. Preserve OSM attribution when reusing mapped data.

## Installation

Python 3.10–3.12 is the version range stated in `requirements.txt`. A local environment report also records testing on Python 3.14.2; that does not guarantee compatibility on every Python or dependency version.

On Windows PowerShell, from the repository root:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

If PowerShell blocks environment activation, run `Set-ExecutionPolicy -Scope Process Bypass` in that terminal and activate again. Alternatively, run the Python entry point with the virtual environment's interpreter directly.

## Run the analysis

From the repository root with the environment active:

```powershell
python main.py
```

The default outputs are written to `outputs/road_aligned_analysis/analysis/`. They include validation and method reports, GeoJSON layers, `kde_density.tif`, PNG maps, and an interactive Folium map. To regenerate the separate road-aligned input and its analysis, run:

```powershell
python create_road_aligned_analysis.py
```

To build visualizations from existing analysis outputs, run:

```powershell
python create_visualizations.py
```

Open `outputs/road_aligned_analysis/visualization/traffic_hotspot_dashboard.html` in a browser. OSM map tiles and some dashboard charts load from online services/CDNs and may be unavailable without internet access.

## Run the web app

For local development, start the static server from the repository root:

```powershell
python web/dev_server.py
```

Then open `http://localhost:8000/`. The app's core layers are bundled under `web/js/`; the GitHub Pages version is under `docs/`. Browser GPS requires location permission and a secure context (localhost or HTTPS). GPS accuracy, background behavior, and speech synthesis depend on the device and browser. A page cannot guarantee tracking when closed or when the phone is locked. See [`web/README.md`](web/README.md) for the detailed GPS and voice-alert behavior and a physical-phone check procedure.

## Configuration

Edit `config.py` to change the input and output paths, CRS, road tolerance, KDE bandwidth and cell size, DBSCAN parameters, hotspot rules, and scoring weights. Current defaults include a 20 m KDE bandwidth, 5 m cells, an 80th-percentile high-density threshold, DBSCAN `eps=30 m` and `min_samples=5`, and a 60 m cluster polygon buffer. Distances are Euclidean in projected coordinates; DBSCAN is not road-network distance.

## Testing and recorded results

The repository contains validation and visualization reports generated by project scripts. These are recorded run results, not a claim that a separate automated test suite was run while preparing this README.

- `outputs/road_aligned_analysis/analysis/data_validation_report.txt` records input validation for the default dataset, including road-distance checks.
- `outputs/road_aligned_analysis/analysis/dbscan_analysis_report.txt` records the current DBSCAN run and parameter sensitivity results. The documented default run produced three NH 66 clusters.
- `outputs/road_aligned_analysis/analysis/kde_analysis_report.txt` and `hotspot_analysis_report.txt` record KDE and hotspot outputs.
- `outputs/road_aligned_analysis/visualization/visualization_test_report.txt` records visualization checks, including coordinate reference system initialization and raster reprojection in the documented environment.
- `outputs/road_aligned_analysis/road_alignment_report.txt` records alignment checks for the synthetic points against the mapped road lines.

To reproduce the analysis reports, run `python main.py`. To regenerate the visualization checks and products, run `python create_visualizations.py`. No dedicated unit-test command or automated test framework is currently documented. Browser GPS and voice behavior still need testing on physical devices; desktop checks do not establish mobile behavior.

## Limitations

- Accident inputs are synthetic and cannot support real-world risk conclusions.
- OSM lines are mapped geometry, not survey-grade or authoritative road centrelines. Road alignment checks measure distance to those mapped features only.
- KDE bandwidth, raster cell size, DBSCAN parameters, and score thresholds are modelling choices; they have not been independently calibrated against observed accidents.
- DBSCAN uses straight-line distance in projected coordinates, so points on nearby roads may cluster even if they are far apart along the road network.
- The web app is a demonstration. This repository does not establish a production API, live accident feed, GeoServer deployment, operational data refresh, or validated mobile application.
- OSM tiles, basemaps, and some dashboard libraries require internet access. GPS and speech support vary by browser and device.
- `outputs/` contains historical results from different input runs. Use the outputs under one analysis directory together with that run's matching input data and parameters.

## License and data attribution

No repository license is specified in the files reviewed. Add a license before granting permissions to reuse or redistribute the project. Retain OpenStreetMap attribution and follow the applicable OSM data terms when reusing the road data.
