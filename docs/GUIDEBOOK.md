# Guidebook — Small, Fast Hallucination Detection for AI-Written Risk Reports

_Living design doc. Update it as each milestone lands._

## 1. The project in plain words
Banks now let LLMs draft report commentary ('Exposure to sector X rose 12% to $4.1M'). One wrong number can mislead a decision. Checking every sentence by hand doesn't scale, and asking a second big LLM to check is slow, expensive and not always confident when it should be. This project builds a test set of claims checked against source tables, injects realistic errors on purpose, and trains a small, fast model that outputs a probability that each claim is supported. The model must be small enough to run on a laptop, because real bank data can't leave the building.

## 2. What I'm building
Build a benchmark of claims generated from public company financial statements, each verified against its source table, with controlled injected errors (wrong number, entity, sign, period, unit). Fine-tune a small encoder that outputs P(supported), and compare it with an LLM judge on accuracy, calibration and speed.

## 3. How my version differs from the original
The original used 21 real internal risk reports and an open 'System 1' model. Mine uses public company financial statements (SEC XBRL data), template-generated commentary, and a standard small encoder (DeBERTa-v3-small), with calibration as a headline metric.

The original project (University of Toronto MScAC, partner RBC Capital Markets) is the inspiration only. **Datasets, domain and implementation here are my own choices**, and no results from the original are reused or claimed.

## 4. Approach options
| Option | What it is |
|---|---|
| **A. Rule/regex checker** | Parse the numbers from the claim and recompute them from the table. Perfect on templates, brittle on paraphrase. Useful as an upper-bound sanity check. |
| **B. Small encoder classifier (recommended)** | DeBERTa-v3-small or ModernBERT-base fine-tuned on (linearised table rows + claim) → supported / not supported. Calibrate with temperature scaling, quantize to INT8 for CPU. |
| **C. LLM judge baseline** | A local Qwen3-4B or Gemini free tier on a few hundred claims, to compare accuracy, calibration and latency. |
| **Generalisation test** | Hold out one error type and one paraphrase style during training. |

**Recommended path:** B is the product, A is the sanity check, and C is the comparison. The headline is: as accurate as the LLM judge, better calibrated, 100× faster on CPU.

## 5. Architecture
```mermaid
flowchart LR
  T[(SEC XBRL financial<br/>statement tables)] --> W[Template claim writer]
  W --> V[Verifier vs tables<br/>gold labels]
  V --> I[Error injector<br/>number · entity · sign · period · unit]
  I --> B[(Benchmark)]
  B --> S[Small classifier<br/>DeBERTa-v3-small / ModernBERT]
  B --> L[LLM judge baseline<br/>local Qwen3-4B]
  S --> M[F1 by error type ·<br/>ECE calibration · ms/claim]
  L --> M
```

| Component | Responsibility |
|---|---|
| Data loader | Pull a few hundred companies' statements from the SEC Financial Statement Data Sets. |
| Claim writer | Templates for change, ratio, ranking, direction and period claims linked to table cells. |
| Error injection | Controlled perturbations with a known type, for per-type analysis. |
| Small detector | Encoder classifier on (table rows + claim); temperature-scaled; INT8 for CPU. |
| Evaluation | F1 by error type, calibration (ECE, reliability plot), latency, held-out error types. |

## 6. Open data
- SEC 'Financial Statement Data Sets' (quarterly XBRL extracts, public domain): real balance-sheet and income figures for thousands of companies.
- Claims generated from those tables by templates (no LLM cost): change, ratio, ranking, direction and period statements. Errors are injected by type: wrong number, wrong entity, wrong sign, wrong period, wrong unit.

Check each dataset's licence before redistributing anything. Keep raw data out of git (`data/raw/` is ignored) and commit only download scripts.

## 7. Zero-cost plan
Free: data is public; templates need no API; DeBERTa-small fine-tunes on the RTX 3060 (6 GB) in under an hour; the LLM judge runs locally.

Shared rules across my projects:
- **Local first.** Ollama with Qwen3-4B / Llama-3.2-3B (Q4) fits the 6 GB RTX 3060. Install the CUDA build of torch for GPU work.
- **Free tiers second.** Gemini API free tier or OpenRouter `:free` models, with a hard cap on calls in code. Check current free-tier limits before a run.
- **Cache every LLM call** (hash of model + prompt → response on disk), so reruns cost nothing.
- **Pilot first**: 20 questions end to end before any full run.

## 8. How it's measured
- Precision/recall/F1 per error type
- Expected calibration error; selective accuracy at fixed coverage
- Latency and memory on CPU
- Generalisation to unseen error types

Conventions:
- Repeat runs (≥3 seeds or bootstrap resamples) and report 95% confidence intervals.
- Log tokens and latency for every model call.
- Any LLM judge gets a human-checked sample and an agreement score.
- One command reproduces every table: `python -m experiments.run --config experiments/<name>.yaml`.

## 9. Scope and timeline (about 5 working days)
**MVP, the version I show companies:** A benchmark of ~5k claims; F1 by error type, ECE/reliability plot and ms/claim for B vs C; a demo page where you paste a claim and table and get flagged sentences.

**Stretch, only if time remains:** LLM-paraphrased claims to test robustness beyond templates.

Full milestone list:
1. **M1** – SEC data loader + claim templates
2. **M2** – Gold verification and error injection
3. **M3** – Benchmark release (~5k claims)
4. **M4** – Small model fine-tune, calibration, INT8
5. **M5** – LLM-judge comparison
6. **M6** – Demo page: paste a claim and table, get flags

## 10. Tech stack
Python, pandas, PyTorch, Hugging Face Transformers, scikit-learn, ONNX Runtime (INT8), Ollama for the judge baseline

## 11. Risks and mitigations
| Risk | Mitigation |
|---|---|
| Open data is easier than a real enterprise setting | Say so plainly; one loader interface so other data swaps in |
| Free-tier limits or rate limits | Cache, pilot small, local model as fallback |
| Unfair baselines | Change one component at a time; give baselines the same reranker/budget |
| Running out of time | Ship the MVP first; stretch goals are optional |

## 12. How this connects to my background
Builds on my quantized reward-model work (INT8/INT4 on HelpSteer3) and my uncertainty-aware routing research: a calibrated small model decides when to escalate to an LLM or a human.

## 13. Interview talking points
- What the bottleneck was and how I measured it, not just which model I used.
- The fairest baseline I could build, and what changed when I made it fair.
- Cost, latency and reliability alongside accuracy.
- What I'd do with the company's real data, and why my open-data result is still informative.

## 14. Attribution
Inspired by the public abstract of University of Toronto MScAC project 1407-2 (partner: RBC Capital Markets). This is an independent implementation on different open data; it is not affiliated with or endorsed by RBC Capital Markets.
