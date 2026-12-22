# Speech Translation Prediction — Exploratory Study (2026-12-22)

[← Prediction Engineering Lab](../README.md)

Public release of the prior research report and **aggregate result data only**. These are synthetic-audio, host-side measurements and assumption-based simulation results; not actual Android/GPT/TTS performance, not clinical or operational validation, and not a new scientific discovery. Counts in the simulations represent turn-policy evaluations, not unique people or real conversations.

- [Full final report (Korean)](report.md): assumptions, comparisons, limitations, design decisions and references.
- [Normal-case summary](data/normal_table.md)
- [Stress scenario summary (190 rows)](data/stress_summary.csv)
- [Pipeline summary (84 rows)](data/pipeline_summary.csv)
- [Pareto comparison](data/pareto.csv)
- [Queue capacity assumptions](data/capacity.csv)
- [Direction tests](data/direction_cases.csv)
- [Acoustic/template comparison](data/dtw_summary.csv)
- [Soft endpoint tests](data/soft_endpoint_summary.csv)
- [Adaptive endpoint tests](data/adaptive_summary.csv)
- [Synthetic echo/AEC tests](data/aec_summary.csv)

The report and result tables are the existing research outputs, not newly generated performance claims. The original research scripts, source code, APK, raw simulation runs, prior archives, and private data are not included. This release therefore does not permit complete independent reproduction of the entire experiment. Feedback on test design, metrics and interpretation is welcome.
