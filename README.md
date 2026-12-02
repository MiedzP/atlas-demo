# ATLAS demo

Plain-English siting goal in, ranked places out, over 28M land hexagons (about 5 km² each) covering the globe.
The source code is private. This repo shows what it does.

## How it works
1. A language model turns the goal into a JSON spec: hard constraints and weighted preferences.
2. The spec is checked against a fixed catalog of features. Unknown columns are rejected.
3. DuckDB scores and ranks the cells. The model never sees the data or picks a place.

## Example: grid-connected utility solar, US
Spec: [example-spec.json](example-spec.json)

![Top five sites](top-site-map.png)

Top-ranked cell: 34.74, -118.16 (score 0.865, 5.24 kWh/m²/day, 2.1 km from an existing plant).

**It does not pencil out.** In the follow-on financial model, at an assumed $45/MWh power price and no tax credit, the project's IRR is about -4.1%. Break-even is about $124/MWh (about $93 with a 30% tax credit). Ranking well on physical suitability is not the same as being a good investment.

## Data
ETOPO 2022 and IBTrACS (NOAA), WorldClim 2.1, GHSL population, Natural Earth, OurAirports, EIA-860 (US power plants).

## Limits
- No land ownership, land cover, roads, soil, water rights, regulation or market prices.
- Distance to a power plant stands in for distance to a transmission line.
- Grid features cover the US only.
- Sources are coarser than the grid in places (cyclone data is about 25 km).
