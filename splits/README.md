# Patient-Grouped Data Splits

This directory provides the patient-level partition used for training, cross-validation, and held-out evaluation in our ICAIIC 2027 study.

No raw MRI scans, clinical records, feature values, or target labels are redistributed in this repository. All `Patient_ID` values correspond directly to the publicly available **LUMIERE** glioblastoma dataset ([Suter et al., 2022](https://doi.org/10.1038/s41597-022-01881-7)).

## File Description

- [`patient_splits.csv`](./patient_splits.csv): One row per eligible patient (`N = 78`), with the following columns:
  - `Patient_ID`: Patient identifier from the LUMIERE dataset.
  - `Split`: Partition assignment (`train` or `test`).
  - `Fold`: Fold assignment (`0` = held-out test set; `1`–`4` = training folds).
  - `Num_Pairs`: Number of eligible consecutive longitudinal follow-up pairs contributed by that patient.

## Split Summary

All longitudinal follow-up pairs belonging to the same patient were assigned to the same partition and fold to prevent patient-level data leakage between training, validation, and testing.

| Split | Fold | Patients | Follow-Up Pairs | Role |
| :--- | :---: | :---: | :---: | :--- |
| `test` | `0` | 14 | 73 | Held-out evaluation set |
| `train` | `1` | 17 | 75 | Training / CV fold |
| `train` | `2` | 16 | 85 | Training / CV fold |
| `train` | `3` | 14 | 77 | Training / CV fold |
| `train` | `4` | 17 | 82 | Training / CV fold |
| **Total (`train`)** | **1–4** | **64** | **319** | **~80% Training partition** |
| **Total (`test`)** | **0** | **14** | **73** | **~20% Held-out test partition** |
| **Grand Total** | **0–4** | **78** | **392** | **0 overlapping patients** |

## Data Access

To obtain the underlying longitudinal MRI examinations, segmentation outputs, and expert RANO assessments, please refer to the original LUMIERE dataset publication:

> Y. Suter et al., "The LUMIERE dataset: Longitudinal Glioblastoma MRI with expert RANO evaluation," *Scientific Data*, vol. 9, no. 1, p. 768, 2022. DOI: [10.1038/s41597-022-01881-7](https://doi.org/10.1038/s41597-022-01881-7).
