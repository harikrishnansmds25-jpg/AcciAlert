# AcciAlert: Traffic Hotspot Analysis and Web GIS

AcciAlert is a demonstration project for exploring synthetic traffic accident hotspots along the Mangalapuram–DUK corridor. It includes a Python GIS analysis pipeline and a browser application with an interactive map, vehicle simulation, device GPS tracking, and speed-aware text and voice alerts.

**Live deployment:** [Open AcciAlert on GitHub Pages](https://harikrishnansmds25-jpg.github.io/AcciAlert/)

> **Demonstration only:** every accident record is synthetic. Hotspot classes and the speed recommendations below are project demo values, not real accident risk assessments, official speed limits, or driving advice. Road lines are OpenStreetMap (OSM) mapped data, not surveyed or authoritative centrelines.

## What the project does

- Validates accident CSV records and road GeoJSON inputs, then projects spatial data into metres for analysis.
- Runs planar kernel density estimation (KDE), an along-road KDE profile, DBSCAN clustering, hotspot scoring and classification, and GIS exports.
- Generates reports, a GeoTIFF density raster, maps, charts, and an HTML dashboard.
- Displays bundled accident points, three classified hotspot areas and centres, mapped roads, and a separate GPS test marker in the web app.
- Provides a demo vehicle with speed controls, plus live browser GPS tracking with a speedometer, position/accuracy display, and hotspot alerts.
- Publishes the static browser app through GitHub Pages from the `docs/` directory on `main`.

## Deployed application

The deployed site is:

**[https://harikrishnansmds25-jpg.github.io/AcciAlert/](https://harikrishnansmds25-jpg.github.io/AcciAlert/)**

GitHub Pages serves the static files in `docs/`. The deployment uses bundled JavaScript data under `docs/js/`, so its map and hotspot alerts do not need a GeoServer service. The Leaflet map tiles and some web assets load from external services, so those parts need an internet connection. GPS tracking requires browser location permission and HTTPS; the published GitHub Pages address uses HTTPS.

## Features and alert behavior

### Map and project data

- Interactive Leaflet map for the Mangalapuram–DUK study corridor.
- Bundled display data: 50 synthetic accident points, three DBSCAN hotspot polygons, three classified hotspot centres, road corridor geometry, and an additional GPS test marker (HS04). HS04 is a test point, not one of the three classified analysis hotspots.
- Layer controls and risk styling for the demonstration hotspots and roads.
- Intro logo animation with a skip control.

### Simulation, GPS, and speedometer

- Demo vehicle simulation with start, pause, reset, repositioning, and keyboard controls.
- Demo speed slider from 10 to 80 km/h in 5 km/h steps; `+` and `−` keys also adjust speed in 5 km/h steps.
- Shared speedometer that displays the active mode and current demo or GPS speed.
- Live GPS uses the browser geolocation API and shows the device marker, accuracy, coordinates, and last fix. The map follows the device initially; dragging pauses follow, and “Recenter on me” resumes it.
- GPS hotspot alerts are paused whenever reported position accuracy is worse than 30 m. A screen wake lock is requested where supported.
- GPS and demo modes cannot run at the same time.

### Speed thresholds and voice alerts

The web app assigns these **demonstration recommendations** to the three classified hotspots:

| Hotspot | Demo risk class | Recommended demo speed |
| --- | --- | ---: |
| HS01 | High | 40 km/h |
| HS02 | Medium | 50 km/h |
| HS03 | Low | 60 km/h |

For HS01–HS03, the speedometer’s rounded speed is compared with the hotspot value. At or above that value, an alert can be spoken. Below it, the alert is shown as text without voice. If the vehicle enters a hotspot below its threshold and then reaches or exceeds the threshold while still inside, the app speaks one follow-up alert. The separate HS04 GPS test marker has no recommendation configured, so it follows the app’s fail-safe behavior and does not use an HS01–HS03 threshold.

GPS speed is used only when the position accuracy is 30 m or better and the browser reports a plausible speed. If speed is unavailable, the voice policy fails safe and allows the alert to be spoken; weak GPS position accuracy pauses hotspot alerting altogether. A shared Voice On/Off control is available in the GPS and demo panels, and the choice is remembered in that browser. Turning voice off leaves on-screen alert text available. Voice alerts are queued through the browser speech engine.

Hotspot proximity alerts use two stages: one approach event within 10 m of a hotspot polygon boundary, followed by a risk alert on polygon entry. A 5 m exit hysteresis helps prevent repeated alerts around polygon edges. The alert geometry uses straight-line distances to the bundled hotspot polygons.

## Repository layout

| Path | Contents |
| --- | --- |
| `main.py`, `config.py` | Python analysis entry point and configurable paths, CRS, KDE, DBSCAN, validation, and scoring parameters. |
| `src/` | Input preparation and validation, KDE, DBSCAN, hotspot classification, GIS export, and analysis maps. |
| `visualization/` | Dashboard, charts, OSM map, and visualization report generation. |
| `create_road_aligned_analysis.py` | Creates and analyzes a separate road-aligned synthetic input set. |
| `create_visualizations.py` | Generates dashboards and visualizations from existing analysis outputs. |
| `generate_diagrams.py`, `generate_extra_diagrams.py`, `generate_full_academic_report.py`, `report_base.py` | Diagram and academic report generation scripts. |
| `data/` | Synthetic accident CSV inputs and road GeoJSON/OSM reference data. |
| `web/` | Local development copy of the web app, its local server, and web-specific instructions. |
| `docs/` | GitHub Pages site source, including static HTML, styles, scripts, bundled map data, and assets. |
| `outputs/` | Generated and historical reports, maps, raster, GIS layers, and dashboards. |
| `requirements.txt` | Python dependencies for GIS analysis and visualization. |
| `PROJECT_STATUS_REPORT.md`, `environment_setup.md` | Detailed data, implementation, environment, output, and limitation notes. |

There is no trained model or model weights in this repository. KDE and DBSCAN are analysis algorithms executed by the Python pipeline. The static web app consumes bundled outputs; it is not backed by a live accident feed or a production API.

## Sample datasets and coordinate systems

The default analysis uses:

- `data/nh66_road_aligned_synthetic_accidents.csv`: 50 synthetic records, comprising 40 NH 66 and 10 DUK Access Road events; severity totals are 30 Minor, 15 Major, and 5 Fatal.
- `data/nh66_road_aligned_corridor.geojson`: the road geometry paired with the default synthetic sample.

Other inputs preserve a separate reference-line run: `data/nh66_reference_based_synthetic_accidents.csv` and `data/nh66_reference_corridor.geojson`. `data/nh66_osm_mapped_reference.geojson` and `data/duk_osm_mapped_reference.geojson` document mapped road references. Do not combine outputs from the reference-line and road-aligned runs because the input coordinates differ.

The project uses EPSG:32643 (UTM zone 43N, metres) for spatial distance and analysis, and EPSG:4326 (WGS 84) for GeoJSON/web output. The documented road-alignment report records all 50 synthetic points within 5 m of their paired OSM geometry. This is a check against mapped lines, not an independent survey of the roads. Preserve OSM attribution when reusing mapped data.

## Install the Python analysis dependencies

`requirements.txt` states Python 3.10–3.12 as the tested range and specifies minimum package versions. `environment_setup.md` also records one local run using Python 3.14.2 and newer packages; this is not a guarantee of compatibility across all Python and dependency versions.

On Windows PowerShell, from the repository root:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

If PowerShell blocks activation, run `Set-ExecutionPolicy -Scope Process Bypass` in that terminal, then activate the environment.

## Run the analysis and visualizations

Run the default analysis:

```powershell
python main.py
```

Default results are written to `outputs/road_aligned_analysis/analysis/`. They include validation and method reports, GeoJSON layers, `kde_density.tif`, PNG maps, an interactive map, and a road KDE profile. To regenerate the alternate road-aligned synthetic data and analysis, run:

```powershell
python create_road_aligned_analysis.py
```

To build visualizations from existing output data, run:

```powershell
python create_visualizations.py
```

Open `outputs/road_aligned_analysis/visualization/traffic_hotspot_dashboard.html` in a browser. Online tiles and some chart libraries require an internet connection.

## Run the web app locally

From the repository root:

```powershell
python web/dev_server.py
```

Open `http://localhost:8000/`. The local app uses the bundled data under `web/js/`; GeoServer is not required for the normal bundled-data flow. The local server also provides an HTTPS option for device GPS testing; see its startup instructions and [`web/README.md`](web/README.md).

## Configuration

Analysis settings are in `config.py`. Current defaults include a KDE bandwidth of 20 m, a 5 m raster cell size, an 80th-percentile high-density threshold, DBSCAN `eps=30 m` and `min_samples=5`, and a 60 m cluster polygon buffer. The web demo's per-hotspot speed recommendations are in `docs/js/config.js` and `web/js/config.js`; these values are separate from the GIS analysis parameters and are not official speed limits.

## Recorded checks and results

The repository includes reports from prior project runs. These are documented results; they are not a claim that a new test suite was run while editing this README.

- `outputs/road_aligned_analysis/analysis/data_validation_report.txt` records validation of the default synthetic inputs.
- `outputs/road_aligned_analysis/analysis/dbscan_analysis_report.txt` records 50 input records, three DBSCAN clusters, and 20 noise points for the default `eps=30 m`, `min_samples=5` run. Its sensitivity table shows results vary with those parameters.
- `outputs/road_aligned_analysis/analysis/kde_analysis_report.txt` and `hotspot_analysis_report.txt` record the KDE and candidate hotspot outputs.
- `outputs/road_aligned_analysis/road_alignment_report.txt` records the synthetic point-to-OSM geometry distance check.
- `outputs/road_aligned_analysis/visualization/visualization_test_report.txt` records PASS for CRS initialization, six GIS layers, raster reprojection, expected HTML layers/summary, and the visualization checks in that report.

To reproduce the analysis reports, run `python main.py`; to regenerate visualization products and their checks, run `python create_visualizations.py`. No dedicated automated unit-test framework or command is documented. GPS, device location accuracy, and speech behavior should be checked on target phones and browsers; a desktop browser check does not verify physical-device behavior.

## Limitations

- All accident data is synthetic. Scores, risk classes, and alert messages are demonstration outputs and must not be used to make real road-safety or driving decisions.
- The HS01/HS02/HS03 speeds (40/50/60 km/h) are configurable demo thresholds, not official speed limits. The code compares rounded speed with each threshold; speed measurement and threshold choices have not been safety validated.
- OSM road geometries are mapped data, not surveyed or authoritative centrelines. The road-offset checks do not validate the road geometry or synthetic records against real conditions.
- KDE bandwidth, cell size, DBSCAN parameters, and hotspot scoring are modeling choices and have not been calibrated against observed crash records. DBSCAN uses projected straight-line distance rather than distance along a road network.
- The deployed app is a static GitHub Pages demonstration. It has bundled data and client-side GPS alerts, but no live crash feed, production API, server-side processing, or configured GeoServer service.
- Browser GPS needs permission and a secure context, and location quality varies by device. Alerts are paused when GPS accuracy is worse than 30 m. Browser pages cannot guarantee background tracking when closed or the device is locked; screen wake lock support varies.
- Voice depends on browser/device speech support and user settings. If speed is unavailable, the app allows voice alerts under its fail-safe rule; text alerts remain available when voice is switched off.
- Basemap tiles and external web libraries may not load offline. `outputs/` also contains historical runs; use each output set with its matching inputs and parameters.

## License and attribution

No repository license is specified. Add a license before granting reuse or redistribution permissions. Retain applicable OpenStreetMap attribution and follow the OSM data terms when reusing the road data.
