---
title: "Mapping the Streams Where Landslides Begin: Korea's Digital Forest Stream Network Map"
date: 2026-12-21
summary: "We optimized the WRF-Hydro model for Korean forest watersheds and gave every small mountain stream in the Chungcheong region a water balance, a travel time and landslide attributes."
period: "2024–2025"
areas: ["Extreme Rainfall & Forest Hazards"]
models: ["WRF-Hydro"]
regions: ["Gyeongsang", "Chungcheong"]
clients: ["Korea Forest Service", "Korea Forest Conservation Association"]
tags: ["landslide", "debris flow", "forest hydrology"]
showHero: false
---

{{< lead >}}
Most landslides start in small mountain channels that Korea's national stream maps never recorded. In this project we mapped those channels and modeled the water in every one of them.
{{< /lead >}}

## Why we did it

Extreme rainfall is becoming more frequent and more intense, and with it the risk of landslides and debris flows across Korea. National stream data focus on rivers. They do not cover the small upland channels in the forest headwaters, which is exactly where landslides begin. Hydrological information at the forest-watershed scale was missing too.

The Forest Disaster Prevention Act, which takes effect in 2026, requires risk mapping and surveys of landslide-prone areas. That needs a map of the small channels and the forest watersheds around them.

The Korea Forest Service set out to build that map, the **Digital Forest Stream Network Map**. HydroCore was responsible for the hydrological modeling of the forest watersheds and for the hydrological information attached to the map.

## What we did

### Year 1 (2024): a model fitted to Korean forests

Working in the Gyeongsang region (Gyeongbuk, Daegu, Ulsan and Busan), we compared how Korean and international watershed models treat canopy interception, evapotranspiration, infiltration and groundwater. These included MIKE SHE, SWAT, HSPF and our own STREAM and CAMEL.

We chose **WRF-Hydro** (based on Noah-MP). It takes gridded rainfall and handles interception by leaf and stem area. It also uses Penman-Monteith evapotranspiration, Richards-equation infiltration and multiple runoff paths. We then fitted it to forest conditions:

- soil porosity and saturated hydraulic conductivity, leaf area index and canopy interception from forest data;
- calibration against forest streamflow and mountain weather observations;
- water balance and soil moisture by year, season and storm event.

From the simulated surface, subsurface and base flow, we classified every valley as **perennial, intermittent or ephemeral**, calculated its contribution to streamflow and its travel time, and built a database with standard field definitions.

### Year 2 (2025): every mountain stream in Chungcheong

In Daejeon, Sejong and the Chungcheong region, the project built a hierarchy of forest streams and watersheds, from hillslopes up to village-scale streams:

![Number of spatial units in the Digital Forest Stream Network Map for Daejeon, Sejong and Chungcheong: 117,764 hillslope units, 55,662 small channels, 37,826 mountain streams and 4,118 village streams](units.png "Spatial units of the map in Daejeon, Sejong and Chungcheong, with average size")

Each stream and watershed has a standard code, its administrative area, watershed area, and the number and length of its channels.

We split the region into **16 simulation domains** and ran WRF-Hydro for the reference year 2021. Calibrating the soil, surface-runoff and groundwater parameters against the observation networks improved model accuracy (NSE) substantially. For each mountain-stream watershed, the map now carries:

- a water balance (precipitation, evapotranspiration, runoff);
- soil-moisture time series, streamflow and peak flow;
- travel time;
- flow permanence and contribution to streamflow.

## Key results

- **2,489 landslides** in the Chungcheong region (2022–2024) were linked to the map. Hillslope units are small, yet their landslide density was similar to that of small channels and mountain streams. In mountain-stream watersheds, debris flows travelled downstream along the channel.
- **35 landslide attributes** were attached to each watershed and hillslope unit: 7 on watershed shape, 6 on soil, 8 on terrain, 9 on vegetation and 5 others.
- Terrain factors (slope, topographic wetness index, Melton ruggedness) mattered most. For small channels and hillslopes, so did human factors such as distance to roads and building density.
- Scenario runs with **TRIGRS and RAMMS** at damage sites in Nonsan, Chungju and Seocheon showed that check dams can cut debris-flow inflow by **up to 100%**. A 1 m DEM allowed detailed simulation of how far debris travels.

## Why it matters

- The stream network now reaches into the forest headwaters that river-focused national data left out, and it carries hydrological and landslide information.
- WRF-Hydro, a coupled atmosphere–hydrology model, has been fitted to Korean forests and calibrated with forest streamflow and mountain weather networks.
- Flow permanence, flow contribution and travel time for small forest watersheds did not exist before. Now they are attributes on a national map.
- The work supports landslide risk mapping, surveys of landslide-prone areas and decisions on where check dams work best, under the new Forest Disaster Prevention Act.

## Project reports

- *Building hydrological spatial information for forest watersheds (Year 1)*, Korea Forest Conservation Association, 2025
- *Building the digital forest stream network map (Year 2)*, Korea Forest Service, 2025
