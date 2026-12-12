# Guidebook — Small, Fast Hallucination Detection for AI-Written Risk Reports

_Living design doc. Update it as each milestone lands._

## 1. Problem
Banks now draft risk commentary with LLMs. One misattributed number can mislead a desk. Manual checking doesn't scale to daily reports, LLM judges are slow, costly and poorly calibrated, and sensitive data can't leave the bank — so the checker must be small and run locally.

## 2. Goal and success criteria
Build a benchmark of factual claims extracted from synthetic risk reports, verified against source tables, with controlled injected errors (wrong number, wrong entity, wrong direction, wrong period). Train/fine-tune a small single-step classifier that outputs P(supported) and compare it to an LLM judge on accuracy, calibration and speed.

**Done means:** every milestone below is merged, results in `results/` are reproducible from one command, and the project page shows real numbers with confidence intervals.

## 3. Architecture
```mermaid
flowchart LR
  T[(Synthetic risk tables<br/>VaR, exposures, P&L)] --> W[LLM report writer]
  W --> X[Claim extractor]
  X --> V[Verifier vs tables<br/>gold labels]
  V --> I[Error injector<br/>number · entity · sign · period]
  I --> B[(Benchmark)]
  B --> S[Small classifier<br/>DeBERTa / ModernBERT / Laya-style]
  B --> L[LLM judge baseline]
  S --> M[Metrics: F1 by error type,<br/>ECE calibration, ms/claim]
  L --> M
```

## 4. Components
| Component | Responsibility |
|---|---|
| Data generator | Realistic synthetic risk tables + LLM-written commentary, so nothing confidential is needed. |
| Claim extraction | Split reports into atomic, checkable claims linked to table cells. |
| Error injection | Controlled perturbations with known type for per-type analysis. |
| Small detector | Encoder classifier with table+claim input; fine-tune, quantize (INT8) for CPU. |
| Evaluation | F1 by error type, calibration (ECE, reliability plots), latency, held-out error types. |

## 5. Data (public only)
- Synthetic portfolios and market-risk tables generated from public market data (yfinance, FRED).
- Public financial NLI sets for pre-training/transfer: TAT-QA, FinQA, FEVEROUS (table claims).

## 6. Evaluation
- Precision/recall/F1 per error type
- Expected calibration error; selective accuracy at fixed coverage
- Latency and memory on CPU
- Generalisation to unseen error types

Conventions shared across all my projects:
- Repeat each run (≥3 seeds or resamples) and report 95% confidence intervals.
- Log tokens, dollars and latency for every LLM call.
- Any LLM judge gets a human-labelled calibration sample and an agreement score.
- One command reproduces every table: `python -m experiments.run --config experiments/<name>.yaml`.

## 7. Milestones
1. **M1** – Synthetic table + report generator
2. **M2** – Claim extraction and gold verification
3. **M3** – Error injection and benchmark release
4. **M4** – Small model fine-tune + quantization
5. **M5** – LLM-judge comparison and calibration study
6. **M6** – Demo: paste a report, see flagged claims with probabilities

## 8. Tech stack
Python, PyTorch, Hugging Face Transformers, pandas, ONNX Runtime / INT8 quantization, vLLM for the judge baseline

## 9. Risks and mitigations
| Risk | Mitigation |
|---|---|
| Public data is easier than the real enterprise setting | Say so plainly; design the pipeline so data swaps in through one loader |
| LLM API cost grows with sweeps | Cache every call by hash; small pilot before full runs; local models where possible |
| Unfair baselines | Change one component at a time; give the baseline the same reranker/budget |

## 10. How this connects to my background
Builds on my quantized reward-model work (INT8/INT4 on HelpSteer3) and my uncertainty-aware routing research: a calibrated small model decides when to escalate to an LLM or a human.

## 11. Interview talking points
- What the bottleneck is and how I measured it, not just which model I used.
- The fairest baseline I could build, and what changed when I made it fair.
- Cost, latency and reliability numbers alongside accuracy.

## 12. Attribution
Inspired by the public abstract of University of Toronto MScAC project 1407-2 (partner: RBC Capital Markets). This is an independent re-implementation on public data; it is not affiliated with or endorsed by RBC Capital Markets.
