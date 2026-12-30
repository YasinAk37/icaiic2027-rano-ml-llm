# Supplementary Materials — Machine Learning-Assisted LLM Approach for Predicting RANO-Based Progression in Glioblastoma

**Venue:** ICAIIC 2027 *(Accepted — to appear in IEEE Xplore)*  
**Authors:** Yasin Akcam, Sumeyra Aydin, and Serkan Saglam  
**Affiliation:** Department of Electrical and Electronics Engineering, Istanbul University-Cerrahpaşa, Istanbul, Türkiye  
**Contact:** `yasinakcam@ogr.iuc.edu.tr`, `sumeyranuraydin@ogr.iuc.edu.tr`, `serkan.saglam@iuc.edu.tr`

---

## Scope

This repository provides **supplementary materials for methodological transparency and reproducibility** accompanying our ICAIIC 2027 paper.

- **Included:** Prompt templates, structured JSON output schema, patient-level train/test/fold split assignments, complete specifications for the 20 machine learning classifiers and 12 locally deployed LLMs, a high-level dictionary of the 14 historical features, and the experimental protocol.
- **Intentionally excluded:** Source code, trained model weights, raw MRI or clinical patient records, experimental results, performance metrics, predictions, and reasoning logs.

---

## Repository Structure

```text
.
├── README.md
├── LICENSE                                  # CC BY 4.0
├── prompts/
│   ├── llm_based_prompt_template.txt        # Unified prompt (historical features only)
│   ├── ml_assisted_prompt_template.txt      # Unified prompt (+ ML output block)
│   └── output_schema.json                   # Required JSON response schema (Draft 2020-12)
├── splits/
│   ├── README.md                            # Split counts and leakage-prevention notes
│   └── patient_splits.csv                   # 78 patients (Fold 0 test; Folds 1–4 train)
├── models/
│   ├── ml_models.md                         # Specifications for 20 ML classifiers
│   ├── ml_models.csv                        # Machine-readable table of 20 ML classifiers
│   ├── llm_models.md                        # Specifications for 12 local LLMs & inference config
│   └── llm_models.csv                       # Machine-readable table of 12 local LLMs
└── docs/
    ├── feature_dictionary.md                # High-level dictionary of the 14 historical features
    └── experimental_protocol.md             # Protocol, cohort filtering, and tools/libraries
```

---

## Quick Reference

| Component | Details | Link |
| :--- | :--- | :--- |
| **Prompt Templates** | Shared prompt structure for LLM-based and ML-assisted settings | [`prompts/`](./prompts/) |
| **Output Schema** | Required JSON fields (`prediction`, `probability_pd`, `reasoning`) | [`prompts/output_schema.json`](./prompts/output_schema.json) |
| **Patient Splits** | 78 LUMIERE patients / 392 pairs (64 train, 14 held-out test, 0 overlap) | [`splits/patient_splits.csv`](./splits/patient_splits.csv) |
| **ML Classifiers** | 20 models across linear, kernel, instance, tree, ensemble, and MLP families | [`models/ml_models.md`](./models/ml_models.md) |
| **Local LLMs** | 12 models (7B–35B, dense & MoE) via Ollama, 4-bit quantized, 5 seeds | [`models/llm_models.md`](./models/llm_models.md) |
| **Historical Features** | 14 features from strictly prior visits ($\le t-1$) | [`docs/feature_dictionary.md`](./docs/feature_dictionary.md) |
| **Protocol & Tools** | Splitting, CV design, seeds (`299, 42, 101, 2026, 777`), library versions | [`docs/experimental_protocol.md`](./docs/experimental_protocol.md) |

---

## Dataset Attribution

This study uses longitudinal glioblastoma follow-up records from the publicly available **LUMIERE** dataset (91 patients total; 78 eligible patients and 392 consecutive follow-up pairs after eligibility and chronological filtering). No raw imaging or clinical records are redistributed here. Please cite the original dataset publication when using these split definitions:

```bibtex
@article{suter2022lumiere,
  title={The LUMIERE dataset: Longitudinal Glioblastoma MRI with expert RANO evaluation},
  author={Suter, Yannick and Knecht, Urspeter and Valenzuela, Waldo and Notter, Michelle and Hewer, Ekkehard and Schucht, Philippe and Wiest, Roland and Reyes, Mauricio},
  journal={Scientific Data},
  volume={9},
  number={1},
  pages={768},
  year={2022},
  doi={10.1038/s41597-022-01881-7},
  publisher={Nature Publishing Group}
}
```

---

## Publication Status

This paper has been accepted for presentation at ICAIIC 2027 (to appear in IEEE Xplore). Full citation details and BibTeX entry will be added upon publication.

---

## License

The documentation, templates, schema, and split metadata in this repository are released under the [Creative Commons Attribution 4.0 International (CC BY 4.0)](./LICENSE) license. Underlying patient data remain governed by the original LUMIERE dataset license.
