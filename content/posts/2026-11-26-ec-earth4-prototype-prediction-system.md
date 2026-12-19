---
title: "Prototype prediction system with EC-Earth4"
date: 2026-11-26T10:00:00+01:00
draft: false
type: "posts"
event: "EC-Earth TWG/GA meeting"
year: 2026
summary: "Replacing fragile operational forecast relays with the SaveIC restart contract, a three-tier GCM-to-ESM roadmap, and an end-to-end coupled smoke test (EC-Earth TWG/GA, November 2026)."
tags: ["EC-Earth4", "Forecast Systems", "HPC"]
---

**EC-Earth General Assembly & Technical Working Group** · November 2026 · [EC-Earth4](https://ec-earth.org/ec-earth/ec-earth4/) · [prediction-data-workflow](https://github.com/vlap/prediction-data-workflow) · [ece4-exp](https://github.com/vlap/ece4-exp)

> Upgrading the model core to EC-Earth4 does not cure operational fragility by itself. If workflows carry over manual cross-host data relays, shared-directory race conditions, hardcoded annual forcing symlinks, and late CMIP vocabulary patches, we only build a shinier fragile system. Interfaces and data contracts must be locked down before scaling ensemble runs.

## 1. Tiered GCM-to-ESM Roadmap

To avoid blocking seasonal and decadal forecast automation on full Earth-system restart readiness (such as non-January-1 dynamic vegetation initialization), we separated delivery into three progressive tiers:

1. **Tier 1 — Coupled GCM Baseline:** Reanalysis initial conditions and climatological vegetation, which unblocks May and November start dates immediately.
2. **Tier 2 — Automated Data & CMOR:** Reproducible upstream input pipelines (`prediction-data-workflow`) and standardized CMOR7 post-processing.
3. **Tier 3 — Unified ESM:** Interactive ocean biogeochemistry (`PISCES` carbon fixer and spin-up acceleration) and dynamic vegetation once non-January-1 restarts mature.

Everything validated in Tier 1—restart contracts, ensemble workspace isolation, and output metadata—transfers directly to the full Earth system model without rework.

## 2. The SaveIC & `initial_state` Data Contract

Operational forecasts previously coupled checkpoint extraction to simulation end and relied on ad-hoc per-team directory conventions. The `SaveIC` contract decouples scheduled mid-leg and run-end checkpointing across atmosphere (`OpenIFS`/`WAM`/`CO2`), ocean/sea-ice/biogeochemistry (`NEMO`/`SI3`/`PISCES`), land, and coupler (`OASIS3-MCT`), and pairs it with a uniform `initial_state` source interface:

```yaml
# Uniform checkpoint layout: saveic/<component>/<grid>/<yyyymmdd>/
initial_state:
  oifs:
    source: saveic   # inidata | saveic | custom
  nemo:
    source: saveic
```

Any reconstruction can now feed any forecast start date through one explicit contract, accompanied by a rendered experiment configuration snapshot for auditability.

## 3. OMIP-to-Coupled Smoke Test & Production Decisions

Running an end-to-end smoke test—from an ocean-nudged reconstruction into a coupled forecast—exposed four boundary issues early: member-to-seed/start-date propagation in workflow setup, legacy chunk-numbered cleanup paths vs. the new date layout, freshwater/ice-shelf restart flag drift between reconstruction and forecast, and January-1 assumptions in standard monitoring tools.

Closing the transition to routine production comes down to three consortium decisions:
1. **Regridding Strategy:** Keep native reduced-Gaussian atmospheric output with offline conservative remapping in `pycmor`, or switch to online `XIOS` regular-grid output.
2. **CMIP7 Vocabularies:** Assign ownership for early `EC-Earth4` grid and `source_id` registration to prevent post-hoc metadata rework.
3. **Non-January-1 Vegetation:** Confirm Tier-1 climatological vegetation for May and November start dates while dynamic vegetation restart support develops on its own track.
