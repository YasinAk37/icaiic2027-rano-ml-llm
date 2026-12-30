# Local Large Language Model Specifications (12 LLMs)

This document lists all 12 locally deployed large language models (LLMs) evaluated under both the LLM-based and ML-assisted prediction settings. A structured tabular version is available in [`llm_models.csv`](./llm_models.csv).

No model outputs, predictions, reasoning logs, or evaluation metrics are included in this repository.

## Shared Inference Configuration

The following settings were applied consistently across all 12 models and both prediction settings:

| Parameter | Setting |
| :--- | :--- |
| **Runtime** | Ollama (local deployment) |
| **Temperature** | `0.2` |
| **Top-$p$** | `0.9` |
| **Thinking Mode** | Disabled |
| **Quantization** | 4-bit (`MXFP4` for `gpt-oss:20b`; `Q4_K_M` for all remaining models) |
| **Output Format** | Structured JSON (see [`../prompts/output_schema.json`](../prompts/output_schema.json)) |
| **Random Seeds (5 runs)** | `299`, `42`, `101`, `2026`, `777` |

## Model Inventory

Models are grouped into three ranges by nominal parameter size, matching Table III of the paper. Two models (`gpt-oss:20b` and `qwen3.6:35b`) use mixture-of-experts (MoE) architectures; the remaining ten models use dense architectures.

| Parameter Range | Model | Ollama Tag | Nominal Size | Active Params | Architecture | Quantization |
| :---: | :--- | :--- | :---: | :---: | :---: | :---: |
| 7–9B | Mistral | `mistral:latest` | 7B | 7B | Dense | `Q4_K_M` |
| 7–9B | Llama3.1 | `llama3.1:8b` | 8B | 8B | Dense | `Q4_K_M` |
| 7–9B | DeepSeek-R1 | `deepseek-r1:8b` | 8B | 8B | Dense | `Q4_K_M` |
| 7–9B | Qwen3.5 | `qwen3.5:9b` | 9B | 9B | Dense | `Q4_K_M` |
| 14–22B | Qwen2.5 | `qwen2.5:14b` | 14B | 14B | Dense | `Q4_K_M` |
| 14–22B | DeepSeek-R1 | `deepseek-r1:14b` | 14B | 14B | Dense | `Q4_K_M` |
| 14–22B | GPT-OSS | `gpt-oss:20b` | 20B | ~3.6B | MoE | `MXFP4` |
| 14–22B | Mistral-Small | `mistral-small:22b` | 22B | 22B | Dense | `Q4_K_M` |
| 27–35B | Qwen3.6 | `qwen3.6:27b` | 27B | 27B | Dense | `Q4_K_M` |
| 27–35B | Qwen3.8 | `qwen3.8:27b` | 27B | 27B | Dense | `Q4_K_M` |
| 27–35B | DeepSeek-R1 | `deepseek-r1:32b` | 32B | 32B | Dense | `Q4_K_M` |
| 27–35B | Qwen3.6 | `qwen3.6:35b` | 35B | ~3B | MoE | `Q4_K_M` |
