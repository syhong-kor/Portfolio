# Prediction Engineering Lab

**Personal research and learning portfolio | AI-assisted engineering**

[← Research index](../README.md) · [Experiment protocol](experiment-protocol.md)

## Research question

How can historical and streaming observations be used to predict future events or values, and how can we measure the trade-off between prediction error, lead time, resource usage, and failure risk?

이 프로젝트는 음성·신호·시스템·산업장비의 예측 방법을 비교하는 개인 학습 및 연구 계획입니다. AI를 설계 검토, 구현 보조, 자료 정리 및 시험 자동화에 활용합니다. 기관 연구실 또는 검증된 상용 시스템을 의미하지 않습니다.

## Prior exploratory work

| ID | Study | Evidence status |
| --- | --- | --- |
| P01 | Acoustic spectrum-based word prediction | Exploratory synthetic-audio evaluation |
| P02 | Phoneme-based speech anticipation | Exploratory candidate study; integrated model not validated |
| P03 | Situation-conditioned sentence prediction | Assumption-based simulation |
| P04 | Conversation-context prediction | Assumption-based simulation |
| P05 | Speech endpoint estimation | Synthetic-audio evaluation |
| P06 | Speculative translation and result validation | Assumption-based simulation |
| P07 | Processing bottleneck and queue-delay estimation | Discrete-event simulation |

The previous exercises were conducted with synthetic data and/or explicit simulation assumptions. They do not establish real-device translation accuracy, proven speed improvements, or a validated general prediction engine. The supporting datasets, implementation, and experiment logs are not published here.

## Proposed research roadmap

The following subjects are proposals, not completed research.

| ID | Subject | Prediction target / evaluation |
| --- | --- | --- |
| P08 | Time-series forecasting | Next value; MAE/RMSE vs naive baseline |
| P09 | Periodic signal forecasting | Next cycle, phase, amplitude; error and lead time |
| P10 | Anomaly anticipation | Future abnormal event; precision, recall, false alarms and lead time |
| P11 | Network traffic forecasting | Future aggregate volume; forecast error on authorized data |
| P12 | System load forecasting | CPU, memory and queue load; error and overload warnings |
| P13 | Motor condition forecasting | Future vibration, temperature or current trends; false alarms and lead time |
| P14 | Laser output stability forecasting | Future power or beam-metric deviation; error against measurements |
| P15 | Automation bottleneck forecasting | Future process delay; lead time and predictive error |
| P16 | Process quality forecasting | Future defect risk; precision/recall and calibration |
| P17 | Multisensor forecasting | Compare single-sensor and fused estimates on the same holdout |
| P18 | Model selection across conditions | Compare simple and complex baselines under fixed constraints |

## Next milestone

Start with **one narrow experiment**, P08/P09: predict a value in a timestamped signal using a historical window, then compare naive persistence, seasonal persistence and one alternative algorithm on an unseen chronological test set. Publish reproducible code, input data provenance, actual measured results and limitations only after review.

See the [experiment protocol](experiment-protocol.md).

## Feedback sought

- Is the proposed baseline and chronological evaluation fair?
- Which error and lead-time metrics are appropriate for signal prediction?
- How should uncertainty and missed predictions be reported?

This page is a roadmap and an invitation to discuss methodology, not a claim of novelty, scientific publication, device-level validation, or operational reliability.
