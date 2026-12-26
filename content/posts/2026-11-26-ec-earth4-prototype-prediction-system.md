---
title: "Prototype prediction system with EC-Earth4"
date: 2026-11-26T10:00:00+01:00
draft: false
type: "posts"
event: "EC-Earth TWG/GA meeting"
year: 2026
summary: "How we designed a forecast system for EC-Earth4: one contract for initial states, three delivery tiers, and a smoke test that found four faults at the interfaces."
tags: ["EC-Earth4", "Forecast Systems", "HPC"]
---

**EC-Earth General Assembly & Technical Working Group** · November 2026 · [EC-Earth4](https://ec-earth.org/ec-earth/ec-earth4/) · [prediction-data-workflow](https://github.com/vlap/prediction-data-workflow) · [ece4-exp](https://github.com/vlap/ece4-exp)

I presented this work to the EC-Earth Technical Working Group in November 2026. I designed the architecture of the prototype and led its delivery with a team of four. It runs end to end as a smoke test. It is a prototype, not a production system.

**The problem.** A seasonal, decadal or carbon forecast starts from a past state of the ocean, sea ice, land and atmosphere. In our runs, people moved these states between machines by hand, restart folders had no common layout, and CMIP metadata was corrected late. A new model core does not repair any of this. So we fixed the interfaces and data contracts first, and left larger ensembles for later.

## 1. Three tiers, so that forecasts do not wait for the full Earth system

A coupled GCM simulates the physics of the atmosphere, ocean, ice and land. An Earth system model (ESM) adds interactive carbon and vegetation. To avoid blocking seasonal and decadal forecast automation on full Earth-system restart readiness (such as non-January-1 dynamic vegetation initialization), we separated delivery into three progressive tiers:

1. **Tier 1 — Coupled GCM Baseline:** Reanalysis initial conditions and climatological vegetation, which unblocks May and November start dates immediately.
2. **Tier 2 — Automated Data & CMOR:** Reproducible upstream input pipelines (`prediction-data-workflow`) and standardized CMOR7 post-processing.
3. **Tier 3 — Unified ESM:** Interactive ocean biogeochemistry (`PISCES` carbon fixer and spin-up acceleration) and dynamic vegetation once non-January-1 restarts mature.

The parts that we validate in Tier 1 (restart contracts, ensemble workspace isolation and output metadata) are designed to carry over to the full Earth system model.

## 2. One contract for initial states: SaveIC

Before, initial states were extracted only at the end of a simulation, and each team had its own directory convention. The `SaveIC` contract decouples scheduled mid-leg and run-end checkpointing across atmosphere (`OpenIFS`/`WAM`/`CO2`), ocean/sea-ice/biogeochemistry (`NEMO`/`SI3`/`PISCES`), land, and coupler (`OASIS3-MCT`), and pairs it with a uniform `initial_state` source interface:

```yaml
# Uniform checkpoint layout: saveic/<component>/<grid>/<yyyymmdd>/
initial_state:
  oifs:
    source: saveic   # inidata | saveic | custom
  nemo:
    source: saveic
```

Any reconstruction can now feed any forecast start date through one explicit contract, accompanied by a rendered experiment configuration snapshot for auditability.

## 3. What the smoke test found

We ran one test case through the whole chain, from an ocean-nudged reconstruction into a coupled forecast. It exposed four faults early:

- The workflow setup did not pass the member number correctly to the random seed and the start date.
- The cleanup still used the old chunk-numbered paths, not the new date layout.
- The restart flags for freshwater and ice shelves differed between the reconstruction and the forecast.
- The standard monitoring tools assumed that every run starts on 1 January.

All four sat at the interfaces between components.

## 4. What production still needs

Routine production depends on three decisions by the consortium:

1. **Regridding Strategy:** Keep native reduced-Gaussian atmospheric output with offline conservative remapping in `pycmor`, or switch to online `XIOS` regular-grid output.
2. **CMIP7 Vocabularies:** Assign ownership for early `EC-Earth4` grid and `source_id` registration to prevent post-hoc metadata rework.
3. **Non-January-1 Vegetation:** Confirm Tier-1 climatological vegetation for May and November start dates while dynamic vegetation restart support develops on its own track.

## What I would tell another team

Agree on the contract first. Then run one small case through the complete chain before you add ensemble members. If you have built something similar, I would like to know which interface broke first: [email me](mailto:vladimir.lapin@bsc.es).
