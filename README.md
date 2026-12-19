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

- **Unavailability of authoritative accident datasets:** The analysis uses synthetic accident records because sufficiently detailed, reliable, geo-referenced real-world accident datasets for this corridor were unavailable. Consequently, the records do not establish actual crash locations or frequencies.
- **Limited availability of verified accident reports:** Authentic historical reports, precise coordinates, consistent severity classifications, and supporting field information were not sufficiently accessible for the study area. Identified hotspots therefore cannot be confirmed against official accident records.
- **Lack of real-world validation:** The generated hotspots, relative risk scores, risk categories, and alerts have not been validated against observed accident occurrences or assessed through a real-world road-safety evaluation.
- **Analytical calibration:** KDE bandwidth and grid resolution, DBSCAN parameters, and risk-scoring weights are demonstration configurations. They require calibration and sensitivity assessment using authoritative accident data and other suitable real-world evidence. DBSCAN uses projected straight-line distance rather than distance along a road network.
- **Road network accuracy:** The project uses OpenStreetMap road geometries that have not been independently surveyed or verified against authoritative road-centreline data. The recorded point-to-road offsets show proximity to the supplied geometries only; they do not establish the accuracy of those geometries or the synthetic records in the field.
- **Speed thresholds:** HS01/HS02/HS03 recommendations (40/50/60 km/h) are configurable demonstration values, not officially prescribed speed limits. The application compares rounded speed with these values, and neither the thresholds nor the alert policy has been validated for operational driving.
- **Live data and infrastructure:** The GitHub Pages deployment is a static prototype that uses bundled data and browser-based GPS functionality. It does not integrate live accident feeds, a production backend or API, server-side processing, or a configured GeoServer service.
- **Device and browser dependencies:** GPS requires browser permission and a secure context. Position accuracy, availability of a usable speed reading, browser lifecycle behavior, wake-lock support, and speech synthesis vary by device and browser. Hotspot alerts pause when reported GPS accuracy is worse than 30 m; tracking cannot be guaranteed when the page is closed or suspended in the background.
- **External service dependencies:** Basemap tiles and some web libraries load from external services and may be unavailable without an internet connection. Browser voice alerts also depend on device and browser speech support and user settings.
- **Output provenance:** `outputs/` contains historical runs made with different input sets. Each output set should be interpreted with its matching dataset and parameters; reference-line and road-aligned outputs should not be combined.
- **Hazard-monitoring scope:** The current prototype focuses on synthetic accident hotspot analysis. It is not a comprehensive or continuously updated system for monitoring road damage, weather impacts, construction, closures, emergencies, or other changing road hazards.

These limitations primarily reflect the unavailability of authoritative datasets, supporting information, verified road geometry, and validation evidence for the selected corridor. They describe the scope and evidence available to the project and should not be interpreted as failures of the implemented software workflow.

## Prototype Declaration

AcciAlert is an experimental academic proof-of-concept and demonstration prototype developed to demonstrate spatial accident hotspot analysis, Web GIS visualization, GPS-based proximity detection, and speed-aware visual and voice alerts. Its analysis pipeline, bundled map data, GPS functions, and alert behavior are intended for academic demonstration and evaluation.

The current accident records are synthetic. Hotspot locations, scores, classifications, and speed recommendations are demonstration results; the system has not been validated as an operational road-safety warning service using authoritative real-world accident and road-condition data. The configured speeds are not official speed limits. AcciAlert is not a replacement for official traffic information, road authorities, or actual driving judgement.

## Future Scope

The following items are proposed enhancements and are not implemented in the current prototype.

### A. Comprehensive Multi-Hazard Road Safety Monitoring

Expand AcciAlert beyond accident hotspots to identify and communicate conditions that may cause accidents or make roads unsafe. Possible categories include potholes, damaged surfaces, cracks, and road subsidence; dangerous road edges and damaged or unexpected speed humps; fallen trees, branches, rocks, soil, and landslide debris; road construction, maintenance, excavation, lane closures, and diversions; flooding, waterlogging, and other severe weather impacts; storms, strong winds, and other hazardous environmental conditions; accidents, vehicle breakdowns, traffic obstructions, and other road emergencies. These examples are not exhaustive. The system should support additional categories as new requirements and hazards are identified.

### B. Authority and Community-Based Hazard Reporting Dashboard

Develop a reporting dashboard for authorized police personnel, Motor Vehicles Department (MVD) officials, local authorities, disaster-management personnel, and verified community contributors. A proposed reporting workflow would let a contributor:

1. Select a hazard category.
2. Automatically capture the contributor's current GPS location.
3. Adjust the captured location if necessary.
4. Select a severity level: Low, Medium, High, or Critical.
5. Have the system automatically generate a geographical warning buffer using predefined settings for the selected hazard category and severity.
6. Submit and publish the hazard report.

The contributor would select the severity; the system would determine the buffer distance from the configured hazard-category and severity combination. No manual buffer drawing is part of this proposed workflow. Published hazards could be stored as spatial features and managed through appropriate authority or moderation processes to verify reports, update hazard information, mark hazards resolved, and remove resolved or expired reports.

### C. GPS-Based Hazard Proximity Alerts and User Preferences

When a user approaches or enters a reported hazard's corresponding buffer zone, the existing GPS proximity-detection mechanism could trigger relevant visual and voice warnings, following the general approach used for the current accident-hotspot alerts. Allow users to receive alerts for all available hazard categories or choose individual categories; notifications would follow those preferences and the proximity rules for active hazards.

### D. Intelligent Safe-Route Recommendation

Develop a route recommendation feature that considers active accident hotspots, reported road hazards, construction zones, road closures, and disaster-affected areas. Using available road-network information and hazard locations, AcciAlert could compare routes to a user's destination and recommend the safest available option by prioritizing avoidance of known hazardous areas while also considering road accessibility and travel distance. Route recommendations should update as hazards are reported or resolved. This would estimate relative exposure to known hazards; it could not guarantee a completely safe route.

### E. Integration of Authoritative Datasets and Analytical Improvements

Replace or supplement the synthetic accident records with reliable, authoritative, geographically referenced datasets from relevant government departments, road authorities, and other verified sources. Future integration may update accident records and road geometries; incorporate additional road-hazard datasets; adjust analytical parameters and hotspot scoring to suit new data; and recalibrate and validate hotspot detection and classification against verified accident information. Data schemas and the analysis workflow may need adaptation to support additional hazard categories. The project should build on its existing separation of inputs, configuration, analysis, and web visualization so these additions can be made without rebuilding the entire application and analytical workflow from scratch.

## License and attribution

No repository-level license is specified; this README does not grant a license to the project's code, assets, or synthetic datasets. The road data is derived from OpenStreetMap, whose data is available under the Open Data Commons Open Database License (ODbL). When using or redistributing OSM data, provide attribution to OpenStreetMap and its contributors and follow the applicable ODbL terms. See the [OpenStreetMap Copyright and License page](https://www.openstreetmap.org/copyright) and the [ODbL 1.0 legal text](https://opendatacommons.org/licenses/odbl/1-0/) for attribution and licensing requirements.
