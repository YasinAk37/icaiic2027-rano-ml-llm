# Historical Feature Dictionary (14 Selected Features)

This document provides a high-level description of the 14 historical clinical, RANO, and radiomic features used as inputs to all machine learning models and LLMs in our ICAIIC 2027 study. Every feature is derived strictly from observations available at or before visit $t-1$; no imaging or radiomic data from the target visit $t$ are included.

Feature selection statistics (such as $p$-values, univariate AUC, correlations, and VIF values) are reported in the paper and are intentionally omitted from this repository.

## Feature Overview

| # | Feature | Source | Timepoint | High-Level Description | Transform |
| :---: | :--- | :--- | :---: | :--- | :--- |
| 1 | `True_RANO_t1_Severity` | Clinical / RANO | $t-1$ | RANO assessment severity at the most recent preceding visit | — |
| 2 | `n_prior_pd` | Clinical / RANO | $\le t-1$ | Cumulative count of prior progressive disease (PD) assessments | — |
| 3 | `DBT_CE_SurfaceVolumeRatio` | DeepBraTumIA | $t-1$ | Surface-to-volume ratio of the contrast-enhancing tumor region | — |
| 4 | `True_RANO_t2_Severity` | Clinical / RANO | $t-2$ | RANO assessment severity at the earlier preceding visit | — |
| 5 | `week_t_minus_1` | Clinical | $t-1$ | Follow-up week index of the most recent preceding visit | — |
| 6 | `HDG_CE_Vol_vs_Nadir_log` | HD-GLIO-AUTO | $t-1$ | Contrast-enhancing tumor volume relative to prior nadir volume | $\ln(1 + \|x\|)$ |
| 7 | `DBT_CE_glszm_ZoneEntropy` | DeepBraTumIA | $t-1$ | GLSZM texture zone entropy of the contrast-enhancing tumor region | — |
| 8 | `DBT_NEC_Sphericity` | DeepBraTumIA | $t-1$ | Three-dimensional sphericity of the necrotic tumor core | — |
| 9 | `prev_t2progr` | Clinical / RANO | $t-1$ | Indicator of prior T2/FLAIR progression noted before visit $t$ | — |
| 10 | `prev_new_lesion` | Clinical / RANO | $t-1$ | Indicator of prior new lesion noted before visit $t$ | — |
| 11 | `DBT_CE_to_Total_Ratio` | DeepBraTumIA | $t-1$ | Ratio of contrast-enhancing volume to total tumor volume | — |
| 12 | `is_pseudoprog_window_t1` | Clinical | $t-1$ | Indicator of whether visit $t-1$ falls within a pseudoprogression window | — |
| 13 | `HDG_CE_MeshVolume_log` | HD-GLIO-AUTO | $t-1$ | Three-dimensional mesh volume of the contrast-enhancing tumor region | $\ln(1 + \|x\|)$ |
| 14 | `prev_lesion_cm2` | Clinical / RANO | $t-1$ | Prior two-dimensional lesion area measurement (cm$^2$) | — |

## Source Legend

- **Clinical / RANO:** Longitudinal follow-up metadata and expert-assigned RANO assessments from the LUMIERE dataset ([Suter et al., 2022](https://doi.org/10.1038/s41597-022-01881-7)).
- **DeepBraTumIA (`DBT`):** Radiomic shape and texture features extracted from DeepBraTumIA segmentations provided in LUMIERE.
- **HD-GLIO-AUTO (`HDG`):** Volumetric features extracted from HD-GLIO-AUTO segmentations provided in LUMIERE.

## Preprocessing Notes

- **Log transformation:** Right-skewed volumetric variables (`HDG_CE_Vol_vs_Nadir_log` and `HDG_CE_MeshVolume_log`) were transformed using $\ln(1 + |x|)$.
- **Leakage prevention:** Feature screening and selection were performed exclusively on the training partition (Folds 1–4), with the held-out test set (Fold 0) excluded. Feature scaling and class-balancing weights were fitted strictly within each training split.
