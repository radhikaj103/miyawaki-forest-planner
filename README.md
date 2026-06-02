# Calgary Miyawaki Forest Planner

A data science pipeline for identifying and ranking candidate sites for Miyawaki-method urban forest planting in Calgary, Alberta. Built as a portfolio project exploring the intersection of remote sensing, geospatial ML, and ecological conservation.

---

## What is the Miyawaki Method?

The Miyawaki method is a forest restoration technique developed by Japanese botanist Akira Miyawaki. It produces dense, multi-layered native forests (canopy, sub-canopy, shrub, ground cover) at high planting density with no maintenance after establishment. Results grow 10x faster and support 100x more biodiversity than conventional urban planting.

Calgary's adaptation challenge is significant — the method was developed for Japan's humid temperate climate. This project adapts it for Alberta's semi-arid prairies, accounting for chinook wind stress, alkaline soils, a compressed 120-day growing season, and Northern Prairies ecoregion native species.

---

## Project Architecture

```
Data sources (Calgary profile)
    ↓
Traditional ML + GIS layer      ← precise, reproducible, auditable
    ↓
Agentic layer                   ← judgment + language, only where needed
    ↓
Governance agent                ← audit before output
    ↓
Calgary dashboard
```

### Data Sources
- **NASA Earthdata (MODIS)** — land cover classification + peak growing season NDVI
- **Alberta Detailed Soil Survey + SoilGrids** — soil pH and texture (hybrid layer)
- **OpenStreetMap** — urban land use suitability tiers
- **Climate AB / Environment Canada** — chinook frequency + frost dates
- **GBIF** — Alberta native species list, Northern Prairies ecoregion *(pending)*

### ML + GIS Layer
- Site suitability scoring — spatial feature engineering + weighted scoring with uncertainty bands
- Species matching — rules-based lookup against native species DB filtered by soil pH and chinook resilience
- Biomass projection — prairie-specific allometric equations + growth curves
- Carbon calculation — IPCC equations with uncertainty propagation

### Governance Agent
- Nativity check — AB-native species only, no invasives
- Overclaim check — carbon claims validated against biomass curve uncertainty
- Equity audit — underserved communities (Forest Lawn, Falconridge) proportionally represented
- Escalation — conflicting signals flagged for human review rather than forced to a confident output

---

## Project Status

| Stage | Status |
|-------|--------|
| Data extraction pipeline | Complete |
| Spatial join + feature store | In progress |
| Site suitability model | Pending |
| Climate layer (chinook) | Complete |
| Species matching | Pending |
| Governance agent | Pending |
| Dashboard | Pending |

---

## Data

See [`docs/data_sources.md`](docs/data_sources.md) for full documentation of all data sources, processing steps, coverage statistics, and feature roles.

**Feature store:** `data/feature_store/calgary_sites.parquet`
- 33,825 candidate sites at ~250m resolution
- 7 feature layers
- 78.6% complete coverage across all features
- Calgary bbox: `(-114.32, 50.84, -113.86, 51.21)` EPSG:4326

---

## Setup

### Requirements
- Miniforge (conda-forge) — required for geospatial dependencies
- Python 3.11

### Environment

```bash
conda create -n calgary-forest python=3.11
conda activate calgary-forest
conda install -c conda-forge \
    rasterio geopandas earthaccess pyhdf \
    osmnx scikit-learn pandas numpy \
    matplotlib gdal pyproj ipykernel contextily
```

### Project structure

```
miyawaki-forest-planner/
├── data/
│   ├── output/          # MODIS land cover + NDVI GeoTIFFs
│   ├── soil/            # Soil pH + texture hybrid GeoTIFFs
│   ├── osm/             # OpenStreetMap suitability raster
│   ├── climate/         # Chinook + frost data
│   ├── gbif/            # Native species list (pending)
│   └── feature_store/   # Final site-level feature table
├── notebooks/
│   └── spatial_join_01.ipynb
|   ├── climate_chinook.ipynb
├── src/
│   ├── spatial_join.py  # Site grid + raster extraction
│   ├── suitability.py   # Site scoring model (pending)
│   ├── species.py       # Species matching (pending)
│   └── governance.py    # Governance agent (pending)
├── docs/
│   └── data_sources.md
└── README.md
```

### Run the spatial join

```bash
# Test on NW Calgary subset
python src/spatial_join.py --test

# Full Calgary grid
python src/spatial_join.py
```

---

## Key Calgary Adaptations

**Chinook factor** — Calgary experiences dramatic mid-winter temperature swings (+10°C or more in under 12 hours). Standard Miyawaki literature assumes stable winter conditions. This project derives a chinook frequency metric from Environment Canada hourly station data and flags high-exposure sites, recommending chinook-resilient species (trembling aspen, bur oak, saskatoon).

**Alkaline soils** — Calgary's Dark Brown Chernozem soils average pH 6.6–7.8. Species selection is constrained accordingly — species requiring acidic soils are excluded.

**Prairie growth curves** — biomass projections use prairie-specific allometric equations rather than generic Miyawaki curves derived from Japanese temperate forests. Prairie growth is slower and planting density is adjusted for semi-arid conditions.

**Northern Prairies ecoregion provenance** — GBIF species filtering enforces Northern Prairies ecoregion provenance, not just "Alberta native." Species native to BC coastal forests or Ontario mixed forest are excluded even if they could theoretically survive in Calgary.

---

## Data Notes

- MODIS land cover resolution (500m) is coarser than ideal for intra-urban site selection. Used as a coarse first filter — OSM land use provides plot-level precision.
- Soil data is a hybrid of Alberta Detailed Soil Survey (priority, 67.5% coverage) and SoilGrids v2.0 (gap fill, +11.7%). Missing pixels (20.8%) are concentrated in the urban core and are also excluded by OSM tier 3.
- NDVI peak is computed from 11 growing season composites (May–September). Full-year NDVI would underestimate vegetation potential due to snow-covered months.

---

## Governance Philosophy

This project treats governance as a first-class pipeline component, not an afterthought. The governance agent audits outputs before they reach users and escalates rather than forces confidence when signals conflict. Every site in the feature store carries data provenance flags — which soil source was used, whether interpolation was applied, and which features are missing — so downstream decisions are made with full visibility into data quality.

---

## Licence

MIT

---

## Author

Built as a portfolio project exploring geospatial ML for ecological conservation.  
Data sources are publicly available under open government and open data licences.  
See [`docs/DATA_SOURCES.md`](docs/data_sources.md) for full attribution.