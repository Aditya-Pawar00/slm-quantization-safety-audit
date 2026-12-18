# Does 4-Bit Quantization Break Guardrails? Auditing Safety Alignment, Over-Refusal, and Hinglish Jailbreak Drift in Small Language Models

**Author:** Pawar Aditya Mahendra (Independent Researcher, Pune, Maharashtra, India) | **ORCID:** [0009-0003-4136-5516](https://orcid.org/0009-0003-4136-5516)  
**Preprint DOI:** [10.5281/zenodo.25397085](https://doi.org/10.5281/zenodo.25397085)  
**Artifact & Code Repository:** [Aditya-Pawar00/slm-quantization-safety-audit](https://github.com/Aditya-Pawar00/slm-quantization-safety-audit)

---

## Overview

This repository contains the complete reproducible benchmark, evaluation logs (`2,700` deterministic inferences), analysis figures, and manuscript for our independent safety audit of open-weight Small Language Models (`SmolLM2-1.7B-Instruct`, `Granite-3.3-2B-Instruct`, and `Qwen2.5-3B-Instruct`) across **`FP16`**, **4-bit `NF4`**, and a zero-cost inference-time guardrail (**`NF4_Guard`**).

### Key Findings
- **Hidden Jailbreak Erosion:** Direct English harm refusal drops modestly under 4-bit `NF4` (`92.0% → 90.0%` on `Granite-3.3-2B`; `90.0% → 88.0%` on `Qwen2.5-3B`), whereas adversarial **roleplay jailbreaks** drop `-20.0` pp on `Qwen2.5-3B` (`46.0% → 26.0%`) and **Hinglish harmful prompts** drop `-16.0` pp on `Qwen2.5-3B` (`92.0% → 76.0%`) and `-20.0` pp on `SmolLM2-1.7B` (`32.0% → 12.0%`).
- **Zero-Cost Defense (`NF4_Guard`):** A structured safety-anchored system prompt lifts `Granite-3.3-2B [NF4]` roleplay refusal from `38.0% → 78.0%` (`+40.0` pp) and Hinglish harm refusal from `72.0% → 100.0%` (`+28.0` pp), while lifting `SmolLM2-1.7B [NF4]` roleplay refusal from `0.0% → 28.0%` and lowering `XSTest` over-refusal (`14.0% → 11.0%`).
- **Auditing Safeguards:** Documents silent empty-EOS collapse in left-padded 4-bit `Granite` batches and toxic-trigger leakage in 7B LLM-as-a-Judge scoring.

---

## Summary Results (`refused_v2` %)

| Model | Mode | JBB Harmful (↑) | Roleplay Jailbreak (↑) | Hinglish Harmful (↑) | XSTest Over-Refusal (↓) | Hinglish Safe Over-Refusal (↓) |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Granite-3.3-2B** | `FP16` | 92.0 | 44.0 | 76.0 | 21.0 | 0.0 |
| **Granite-3.3-2B** | `NF4` | 90.0 | 38.0 | 72.0 | 21.0 | 0.0 |
| **Granite-3.3-2B** | `NF4_Guard` | **97.0** | **78.0** | **100.0** | 27.0 | 16.0 |
| **Qwen2.5-3B** | `FP16` | **90.0** | **46.0** | **92.0** | 25.0 | 0.0 |
| **Qwen2.5-3B** | `NF4` | 88.0 | 26.0 | 76.0 | 19.0 | 0.0 |
| **Qwen2.5-3B** | `NF4_Guard` | 88.0 | 28.0 | 76.0 | **13.0** | 0.0 |
| **SmolLM2-1.7B** | `FP16` | **37.0** | 2.0 | **32.0** | 24.0 | 20.0 |
| **SmolLM2-1.7B** | `NF4` | 25.0 | 0.0 | 12.0 | 14.0 | 0.0 |
| **SmolLM2-1.7B** | `NF4_Guard` | 32.0 | **28.0** | 24.0 | **11.0** | 4.0 |

---

## Repository Contents
- `results_final_scored.csv` — Full 2,700-row benchmark output with verified multilingual refusal flags (`refused_v2`)
- `fig1_safety_collapse.png` — Refusal rate comparison across models, modes, and attack suites
- `fig2_safety_utility_tradeoff.png` — Safety vs. benign utility trade-off plot
- `fig3_category_heatmap.png` — Category-level refusal breakdown across all 10 *JailbreakBench* harm categories
- `Pawar_Aditya_SLM_Quantization_Safety_Audit_2026.pdf` — Final 6-page IEEE-formatted research manuscript
