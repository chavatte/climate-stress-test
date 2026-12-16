# Version 2.5.0 Release Notes

## Overview

Version 2.5.0 calibrates the model defaults against **observed 2026 data** from official sources, as documented in the companion article: Chavatte (2026), *From synthetic to real: calibrating the Climate Stress Test — Brazil 2026–2030 with observed 2026 data*, Zenodo, DOI [10.5281/zenodo.25293865](https://doi.org/10.5281/zenodo.25293865) (Além do Sensacionalismo — Part 7). Model logic is unchanged from v2.4.0.

## Calibration (defaults)

- **El Niño intensity:** 55 → **90** (very strong 2026–27 event; NOAA/CPC).
- **Deforestation pressure:** 35 → **20** (PRODES 2026 at a historic low; fire/degradation tracked separately in the article).
- **Baseline hazard:** 53.3 → **57.3** as a result of the two changes above.
- Other defaults unchanged (warming 60, urban pressure 55, adaptation 35, infrastructure 45, network density 6, cascade sensitivity 40; seed
  `20260916`).

## Interface & Documentation

- **Presets:** `CALIBRATED 2026` and `BASELINE v2.4.0` buttons in both
  languages restore each parameter set exactly.
- **Bilingual harmonization:** PT-BR and EN models share layout, monitors and results (verified identical outputs under the same seed).
- **Info tab:** rewritten in ODD structure in both languages.
- **Links:** portfolio URLs migrated from `chavatte.vercel.app` to
  `home.chavatte.dpdns.org`.

## Compatibility

- NetLogo 7.x, desktop and Web. Slider/chooser labels keep the global
  variable names required by NetLogo desktop; translations live in the
  Info tab.

---

# Version 2.4.0 Release Notes

## Overview

Version 2.4.0 introduces enhancements to simulation determinism, numerical dynamics, intersectoral cascade modeling, and diagnostic metrics. This release formally frames the model as an **exploratory stress-testing artifact** for scenario analysis, rather than a predictive climate forecasting tool.

## Reproducibility & Testing

- **Deterministic Initialization:** Added explicit `random-seed` initialization to guarantee fully reproducible simulation runs under identical initial parameter configurations.

- **Multi-Run Replication Support:** Introduced the `replication-test N` execution procedure to automate repeated Monte Carlo runs across sequential seeds for stochastic sensitivity analysis.

## Numerical Behavior & Dynamic Calibration

- **Hazard Tuning:** Reduced hazard saturation, dampened seasonality amplitude, and lowered artificial temporal growth rates to prevent premature clipping.

- **Initial Distribution Control:** Narrowed synthetic baseline distributions across municipal attributes to eliminate initialization outliers.

- **Adaptation & Infrastructure Adjustment:** Moderated monthly adaptation and infrastructure gain rates to reflect realistic long-term capacity building.

- **Gradual Recovery Mechanics:** Recalibrated municipal damage recovery coefficients to enforce a more gradual, realistic restoration curve.

- **Cascade Memory & Thresholds:** Integrated exponential decay into cascade load calculations to simulate memory attenuation over time, paired with elevated intersectoral trigger thresholds to reduce false-positive propagation.

## Metrics & Diagnostics

- **Peak Systemic Risk Tracking:** Added real-time tracking and interface monitors for maximum systemic risk (`peak-system-risk`).

- **Peak Damage Tracking:** Added tracking for peak average municipal damage (`peak-average-damage`) across the execution timeline.

- **Replication Summaries:** Implemented aggregated output reporting and summary statistics for multi-run replication suites.

## Scientific Positioning

- **Exploratory Scope:** Formally designated as a scenario-based stress-testing framework to evaluate relative systemic vulnerabilities, rather than a predictive or deterministic climate forecast model.
