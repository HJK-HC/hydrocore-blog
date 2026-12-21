---
title: "WRF-HydroQual: The Water-Quality Engine of Korea's Water Digital Twin"
date: 2026-12-21
summary: "We turned NCAR's WRF-Hydro into WRF-HydroQual, a distributed water-quality model for Korean watersheds, and have refined it every year for the national water environment digital twin."
period: "2022–2026"
areas: ["Digital Twin & Model Development"]
models: ["WRF-HydroQual", "WRF-Hydro", "EFDC-NIER"]
regions: ["Nakdong River"]
clients: ["National Institute of Environmental Research"]
tags: ["digital twin", "distributed model", "water quality", "weather forecast coupling"]
showHero: false
---

{{< lead >}}
A digital twin of Korea's water needs a model that follows water and pollutants cell by cell, from the weather forecast to the river. We built that model.
{{< /lead >}}

## Why we did it

From 2022 to 2026 the Korean government is developing **Digital Twin Korea-Water (DTK-W)**, a decision support system that links the water cycle, water use, water quality and aquatic ecosystems. To get ahead of algal blooms, pollution accidents and climate change, it needs weather, land-surface and river models connected in real time.

HydroCore developed the distributed watershed water-quality model at its core for the National Institute of Environmental Research. We started from **WRF-Hydro**, the open-source hydrological model from the US National Center for Atmospheric Research (NCAR) that can be coupled with weather models. We then added what Korean watersheds need: paddies, reservoirs, sediment and organic matter. The result is **WRF-HydroQual (WHQ)**.

## What we did

![The digital twin's prediction chain: weather forecasts (LDAPS, GDAPS) feed WRF-HydroQual for watershed flow and water quality, which feeds the EFDC-NIER river model, which supports the digital twin's monitoring, diagnosis, prediction and scenarios](feature.png "Where WRF-HydroQual sits in the digital twin")

### 2022: building WRF-HydroQual

- Reviewed recent distributed models and chose WRF-Hydro, whose Noah-MP land model handles vertical water movement in each cell while routing models move water across the landscape.
- Found that, for Korea, the land-surface and routing grids should share the same high resolution.
- Added a paddy module, reservoir gates, sediment transport, and the transformation of carbon, nitrogen and phosphorus.
- Tested it for a year, hourly, on NCAR's Croton (New York) data, then set it up for the Geumho River on a 100 m grid. A model built with Korean data beat one built with global data and reproduced peak flow and baseflow well.

### 2023: the first digital-twin pilot

With the Korean Society on Water Environment and partners, we piloted monitoring, diagnosis, prediction and scenario modules for the Geumho River and the Nakdong main stem. WHQ simulated the Geumho and passed its results to the EFDC-NIER river model, running from 10 days in the past to 10 days ahead with Korean weather forecasts. HydroCore converted GDAPS forecasts into model inputs and improved point sources, initial conditions, water temperature, sediment and organic matter. The project also built a 3D GIS interface on CesiumJS.

### 2024: toward the whole Nakdong basin

- Separate modules for point sources and water allocation, with withdrawals treated as negative flow.
- New reservoir gate types (vertical-lift, radial and tilting).
- A tool that shows how much of the load at any point comes from each upstream source and pathway.
- Automatic conversion of Korea Meteorological Administration forecasts; averaging LDAPS and GDAPS improved accuracy.
- A 500 m model of the Nakdong basin from a 5 m soil map, with automatic calibration using PEST.

### 2025: refining the physics

- Fixed radiation inputs, restoring realistic soil temperature and snow.
- Improved three phytoplankton groups and one zooplankton group for stability and mass balance.
- Designed an urban sewer module for combined and separate sewer overflows and pollutant wash-off.
- Ran a Morris sensitivity analysis of 32 water-quality parameters (660 runs) to find the ones that matter most for TOC, TN and TP.

## Key results

- WHQ, the water-quality model of the national digital twin, combining an open international model with HydroCore's Korean watershed know-how.
- A prediction chain from weather forecasts through WHQ to the river model, ready for algal bloom and pollution-accident scenarios.
- Tools for policy and operation: source and pathway contributions, automatic calibration and sensitivity analysis.
- HydroCore built the first version alone in 2022 and has led its refinement for four years in a row.

## Why it matters

WHQ gives the digital twin its ability to monitor, diagnose, predict and test scenarios: algal blooms, pollution spills, vulnerable areas and climate change. Next steps include national-scale expansion, urban sewer overflows and links with global models.

## Project reports

- *Developing a distributed watershed water-cycle and water-quality model (I)*, National Institute of Environmental Research, 2023
- *Digital Twin Core Technologies for Integrated Water Resources Management (II–IV)*, National Institute of Environmental Research, 2023–2026
