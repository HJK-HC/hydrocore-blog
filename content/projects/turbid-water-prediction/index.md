---
title: "Predicting Muddy Water Before It Reaches the Dam"
date: 2026-12-21
summary: "In a national project that links rainfall forecasts, watershed runoff and reservoir turbidity, HydroCore builds the watershed model in the middle of the chain."
period: "2021–2027"
areas: ["Extreme Rainfall & Turbid Water"]
regions: ["Gangwon", "Han River"]
clients: ["Ministry of Environment", "Korea Environmental Industry & Technology Institute"]
tags: ["turbidity", "sediment transport", "reservoir", "physics-guided deep learning"]
showHero: false
---

{{< lead >}}
After a big storm, muddy water can linger in a reservoir for months. Our part is to tell the reservoir model how much water and sediment are on their way from the watershed.
{{< /lead >}}

## Why we did it

As heavy rain becomes more frequent, turbid water that stays in dam reservoirs for long periods has become a recurring problem. It affects water treatment plants, the quality of drinking-water sources and the ecosystems downstream. Responding in advance is hard when rainfall forecasts, watershed runoff and turbidity in the reservoir are handled separately.

This Ministry of Environment project, led by Chungbuk National University, joins them up. It combines physical models with machine learning to predict turbid water from short-term runoff forecasts, so that dams and water plants can adjust their operation before the muddy water arrives. HydroCore develops the watershed runoff model.

## What we did

![The prediction chain: a rainfall forecast feeds HydroCore's watershed runoff and sediment model, which feeds a reservoir turbidity model combining physics and AI, which informs dam and intake operation](feature.png "Where HydroCore's watershed model sits in the prediction chain")

### Stage 1 (2021–2023): building the model

We designed and built a **physically based ensemble watershed model**: rainfall-runoff in the first year, sediment transport in the second. In the third year we set it up, calibrated it and validated it for the watershed upstream of Soyang River Dam.

### Stage 2 (2024–2025): the North Han River and extreme rainfall

- Extended the model to the North Han River system, down to Paldang Dam and its water intake, and calibrated it against new observations.
- Estimated topsoil erosion with the Ministry of Environment's official method and compared it with the model.
- Produced inflow and sediment boundary conditions for the partners' physical turbidity model and for training their physics-guided deep learning (PGDL) model and AI reservoir model.
- Improved the model's rainfall and runoff functions and ran extreme rainfall scenarios.
- Developed ways to simulate the turbidity-related pollutants SS and TP and analyzed reduction scenarios.

In the integrated system, Sejong University's rainfall forecast flows into our watershed model, and our flow and sediment results flow into Chungbuk National University's turbidity model, all on Magpie Soft's platform.

### Stage 3 (2026–2027)

The system will be applied in the Imha Dam watershed of the Nakdong basin, where turbid water is a serious problem, together with turbidity management policies and guidelines.

## Key results

- A working link from rainfall prediction to watershed runoff to reservoir turbidity, with HydroCore's model as the middle link.
- Physically based model results used as training data for AI reservoir models, combining physics and statistics.
- Sediment, TP and topsoil erosion quantified at the watershed scale, so reduction measures can be compared.

## Why it matters

Knowing in advance how much sediment a storm will deliver lets operators plan dam releases and selective withdrawal, protect water intakes and treatment plants, target sources such as highland fields, and reduce stress on aquatic ecosystems.

## Project reports

- *Intelligent prediction of turbid water and aquatic ecosystem management under extreme rainfall*, annual and stage reports 2021–2025, Ministry of Environment / Korea Environmental Industry & Technology Institute (led by Chungbuk National University)
