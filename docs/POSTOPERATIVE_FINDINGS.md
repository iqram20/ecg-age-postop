# Postoperative findings — manuscript-aligned summary (December 2026)

This document summarizes **aggregate findings** from the under-review manuscript *Morphology-aware deep learning for ECG-derived age estimation and its association with postoperative outcomes*. Results are **not recalculated** by this public, inference-source-only repository. No patient-level data, trained model weights, outcome models, or cohort extraction code are distributed.

## Primary and historical surgical cohorts

The **primary surgical analysis** includes **42,945** participants: **37,075** with an ECG on an earlier calendar date than the major-surgery index and **5,870** with an ECG before noon on the index date. Surgery start times were unavailable. Thus, the relative timing of same-day ECGs and surgery cannot be established, and some recordings could have been obtained after surgery. There was no maximum ECG-to-surgery lookback interval.

The larger **historical surgery-linked cohort** contained **58,447** participants (37,075 earlier-date, 19,873 same-date, 1,499 later-date ECGs). It is retained only as a historical linkage/timing sensitivity sample, **not** the denominator for the primary postoperative results below. These populations must not be conflated.

## Primary adjusted associations (n = 42,945)

Greater raw ECG age gap (**AgeGap**, predicted ECG-derived age minus chronological age) was associated with the following **recorded** outcomes in multivariable observational models, per +10 years of AgeGap:

| Recorded endpoint | Adjusted OR (95% CI) |
| --- | ---: |
| 30-day mortality | 1.183 (1.105–1.267) |
| 1-year mortality | 1.141 (1.098–1.185) |
| Postoperative acute kidney injury (AKI) | 1.144 (1.104–1.185) |
| Postoperative ICU indicator | 1.058 (1.026–1.091) |
| 30-day readmission | 1.032 (1.001–1.063) |
| 1-year major adverse cardiovascular events (MACE) | 1.099 (1.032–1.171) |

Primary adjustment included chronological age and its quadratic term, sex, ischemic heart disease, heart failure, cerebrovascular disease, high-risk surgery, diabetes, renal dysfunction, and non-elective surgical urgency. These are associations rather than causal effects or validated preoperative predictions. ICU outcome indicators did not distinguish planned and unplanned stays; follow-up outside the contributing clinical data source may be incomplete.

## Incremental prediction (n = 42,945)

Five-fold out-of-fold (OOF) clinical-only logistic models were compared with the same clinical model plus frozen raw AgeGap. Across six recorded outcomes, **ΔAUROC ranged from −0.0005 to +0.0018**. For 30-day mortality, AUROC rose from **0.8199 to 0.8213** (reported ΔAUROC **+0.0013**, 95% CI **−0.0002 to +0.0030**, with a slight difference between rounded endpoints and the underlying difference). The manuscript reports **+0.0010** for 1-year mortality. Paired class-stratified bootstrap intervals were calculated on fixed OOF predictions, so they do not account for refitting variability. Incremental discrimination is small and has not been externally validated.

Separately, the age-adjusted **ΔECG-age** used in the main association analyses was fitted *only in the development cohort*, then applied unchanged to the surgical cohort. This is **not** interchangeable with fold-wise age correction in exploratory predictive comparisons.

## Important interpretation limitations

- The model predicts chronological age from an ECG; its age gap is **not** a validated measurement of biological age.
- Same-day ECG timing relative to surgery cannot be established without surgery timestamps.
- Clinical diagnoses and recorded postoperative endpoints are subject to source-data timing and ascertainment limitations.
- A retrospective association and a small increment in OOF AUROC do not establish patient-level clinical decision utility.
- Historical 58,447-person analyses reported during earlier revisions should not be substituted for the **42,945-person primary** manuscript estimates.

## Release boundary

This repository supplies the frozen inference architecture, input preprocessing, synthetic validation, and a single-record WFDB prediction CLI. It **does not** release model weights, cohort membership, patient ECGs, predictions, outcomes, model training code, clinical risk model scripts, or statistical/figure pipelines. See [availability](AVAILABILITY.md), [model card](MODEL_CARD.md), and the repository [README](../README.md).

**Publication status:** manuscript under review; no journal acceptance or published DOI is claimed.
