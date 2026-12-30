# Experimental Protocol & Technologies Used

This document summarizes the dataset attribution, validation design, ML-assisted input specification, and tools and technologies used in our ICAIIC 2027 study. Source code and experimental results are intentionally omitted.

## 1. Dataset & Prediction Task

- **Dataset:** Publicly available **LUMIERE** glioblastoma dataset ([Suter et al., 2022](https://doi.org/10.1038/s41597-022-01881-7)), containing longitudinal MRI examinations and expert-assigned RANO assessments from **91 patients**.
- **Cohort Filtering:** Eligibility and chronological filtering yielded **392 consecutive follow-up pairs** from **78 patients**.
- **Prediction Target:** Binary RANO progression label $y_t \in \{0, 1\}$ at the next recorded follow-up visit $t$:
  - `PD` (`1`): Progressive disease.
  - `Non-PD` (`0`): Grouping of complete response (CR), partial response (PR), and stable disease (SD).
- **Temporal Constraint:** All input features derive strictly from visits at or before $t-1$ (with $t-2$ providing earlier context). Raw MRI images and radiomic measurements from the target visit $t$ are excluded from all model inputs.
- **Follow-Up Interval:** The median interval between $t-1$ and $t$ was 13 weeks; accordingly, the task predicts progression at the next recorded follow-up visit rather than a fixed time horizon.

## 2. Patient-Grouped Splitting & Cross-Validation

- **No Patient Leakage:** The dataset was split at the patient level prior to feature selection and model development so that all follow-up pairs from a given patient belong to the same partition.
- **Held-Out Test Set (Fold 0):** 14 patients (73 follow-up pairs, ~20%).
- **Training Partition (Folds 1–4):** 64 patients (319 follow-up pairs, ~80%).
- **Cross-Validation:** Five-fold stratified, patient-grouped cross-validation (`StratifiedGroupKFold`).
- **Random Seeds (5 runs):** `299`, `42`, `101`, `2026`, and `777`.
- Exact per-patient assignments are provided in [`../splits/patient_splits.csv`](../splits/patient_splits.csv).

## 3. Feature Selection Summary

Candidate longitudinal features were screened exclusively on the training partition (with Fold 0 held out) using a three-stage procedure:

1. Two-sided Mann–Whitney $U$ tests with Benjamini–Hochberg false discovery rate (FDR) correction ($q < 0.05$).
2. Spearman rank-correlation analysis and centered variance inflation factor (VIF) screening ($\mathrm{VIF} < 5.0$) to reduce redundancy and multicollinearity.
3. Clinical relevance to RANO assessment.

Right-skewed volumetric variables were transformed using $\ln(1 + |x|)$. The final compact representation consists of the 14 historical features documented in [`feature_dictionary.md`](./feature_dictionary.md).

## 4. Prediction Paradigms

Three prediction approaches were evaluated on the shared held-out split (Fold 0):

1. **Conventional Machine Learning:** 20 classifiers (see [`../models/ml_models.md`](../models/ml_models.md)) compared against a persistence baseline ($\hat{y}_t = y_{t-1}$).
2. **LLM-Based Prediction:** 12 locally deployed LLMs (see [`../models/llm_models.md`](../models/llm_models.md)) prompted with the 14 historical features only (see [`../prompts/llm_based_prompt_template.txt`](../prompts/llm_based_prompt_template.txt)).
3. **ML-Assisted LLM Prediction:** The same 12 LLMs prompted with the 14 historical features supplemented with outputs from the selected machine learning model (**AdaBoost**):
   - Predicted class (`PD` or `Non-PD`).
   - Predicted PD and Non-PD probabilities.
   - 2.5th–97.5th percentile PD probability variability interval across the 5 runs.
   (See [`../prompts/ml_assisted_prompt_template.txt`](../prompts/ml_assisted_prompt_template.txt).)

All LLMs were executed locally via Ollama with `temperature=0.2`, `top_p=0.9`, thinking mode disabled, 4-bit quantization (`MXFP4` for `gpt-oss:20b`; `Q4_K_M` for the remaining models), and structured JSON output conforming to [`../prompts/output_schema.json`](../prompts/output_schema.json).

## 5. Tools & Technologies

| Component | Version / Detail |
| :--- | :--- |
| **Python** | `3.11.9` |
| **scikit-learn** | `1.9.1` |
| **XGBoost** | `2.0.1` |
| **LightGBM** | `4.7.0` |
| **NumPy** | `1.26.4` |
| **pandas** | `2.1.1` |
| **LLM Runtime** | Ollama (local inference, 4-bit quantized models) |
