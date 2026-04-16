# Wilcoxon + FDR superposed-epoch demo

Interactive companion to:

> Romero, R.M., Tacza, J.C., Odzimek, A., Szpigel, S., Raulin, J.-P. (2026).
> *Constraints on the interpretation of atmospheric potential gradient anomalies
> associated with earthquakes: Evidence from Peru and Argentina.*

**Live demo:** https://rudimirz.com/demo/wilcoxon/

## What it does

The simulator reproduces the statistical framework described in Section 4.3 of
the paper. It generates a synthetic earthquake-centered PG' matrix (n events x
106 relative days, from -90 to +15) using parameters matched to the observed
CAS / Argentina background (sigma ≈ 14 V/m of the daily fair-weather PG'
distribution), injects a controllable anomaly (amplitude, central lag, duration,
fraction of events affected), and then applies the same Wilcoxon signed-rank
test with Benjamini–Hochberg FDR correction used in the published analysis.

The output panels show:

1. **Heatmap** of event-level daily PG' medians (red/blue diverging).
2. **Composite day-level median** with FDR-significant lags marked.
3. **−log10(p_raw)** per relative day with the uncorrected significance threshold.

A live summary reports the day-0 median, raw and FDR-corrected p-values, and
the count of FDR-significant lags compared with the chance expectation.

## Why it exists

The paper reports a robust null result: across twenty stratified seismic subset
configurations, no day-0 PG' anomaly survives FDR correction, with a Monte
Carlo minimum detectable effect of approximately 4 V/m at CAS and 1.5 V/m at
ICA. This demo allows readers and reviewers to verify directly that the
framework is capable of detecting realistic pre-seismic signals when they
exist, and to develop intuition about what amplitude, duration, and event
fraction are required for detection at typical sample sizes.

## Suggested exercises

1. Start with the **Null** preset (no anomaly): confirm that FDR-significant
   lags occur at most by chance.
2. Switch to **Weak pre-seismic** (-5 V/m, 3 days): observe how an amplitude
   close to the MDE is at the boundary of detection and may or may not
   survive FDR correction depending on duration and seed.
3. Switch to **Strong pre-seismic** (-15 V/m, 3 days): detection is robust
   even after FDR correction.
4. Switch to **Day-0 single-day shift**: a brief 1-day signal at day 0 still
   stands out if its amplitude is sufficient.

## Technical notes

- One-sample Wilcoxon signed-rank test with two-sided alternative; ties handled
  by average ranks; normal-approximation p-value (suitable for n >= 20).
- BH-FDR correction enforces monotonicity of adjusted q-values across the 106
  relative days.
- Background sampling uses a deterministic Mulberry32 pseudo-random generator
  seeded by the user, so any observed result can be reproduced exactly.

## Citing the demo

```bibtex
@software{romero_wilcoxon_demo_2026,
  author       = {Romero, Rubén M.},
  title        = {{Wilcoxon + FDR superposed-epoch demo}},
  year         = 2026,
  publisher    = {Zenodo},
  doi          = {10.5281/zenodo.XXXXXXX}
}
```

## License

MIT (see repository root).
