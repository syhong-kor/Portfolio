# Experiment protocol / 실험 계획

[← Prediction Engineering Lab](README.md)

**Status: planned. No experiment result is presented in this document.**

## First experiment: P08/P09

Forecast a single future signal using only past observations, starting with a controlled synthetic signal and then a licensed or authorized measured dataset if available.

### Hypothesis

A model exploiting periodic structure may improve forecast error over persistence when periodicity is stable. Under drift, missing data or noise, it may not. This is a hypothesis, not a result.

### Baselines and test conditions

| Method | Purpose |
| --- | --- |
| Last measured value | Simple persistence baseline |
| Previous cycle | Seasonal persistence baseline |
| Linear regression or a simple autoregressive model | First alternative |

1. Fix a sampling interval, forecast horizon and permitted input window before testing.
2. Generate reproducible synthetic signals and record generator parameters; mark them as synthetic.
3. Split chronologically into development, validation and untouched test periods. Do not fit transforms or tune hyperparameters on test data.
4. Include noise, phase/frequency drift, and aperiodic cases; keep the test conditions separate from tuning.
5. Compare all methods on identical inputs and targets.
6. Record MAE, RMSE, lead time, compute time, memory, and failure cases. Report seeds, test counts and uncertainty where feasible.
7. Evaluate a measured dataset before making real-world performance claims.

### Result record (not yet measured)

| Model | Dataset | Horizon | MAE | RMSE | Runtime | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| Persistence | Not run | TBD | — | — | — | — |
| Seasonal persistence | Not run | TBD | — | — | — | — |
| Alternative | Not run | TBD | — | — | — | — |

### Reproducibility checklist

- Exact test data source, license and provenance
- Code/version and dependency versions
- Reproduction command, configuration, seeds and hardware
- Chronological split dates or indices
- Raw results, failure cases and limitations
- Document AI assistance and distinguish model-generated suggestions from verified observations

## Scope

These are exploratory prediction studies. Operational safety, cybersecurity assurances and equipment fault prediction would require separate validated datasets and appropriate real-world testing.
