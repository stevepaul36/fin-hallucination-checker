# Small, Fast Hallucination Detection for AI-Written Risk Reports

> Can a small on-prem yes/no classifier catch wrong figures in LLM-written risk commentary as well as an LLM judge, at a fraction of the cost?

**Live page:** https://fin-hallucination-checker.onrender.com
**Guidebook:** [docs/GUIDEBOOK.md](docs/GUIDEBOOK.md)
**Status:** architecture and plan done; implementation in progress.

## What this project is
Banks now let LLMs draft report commentary ('Exposure to sector X rose 12% to $4.1M'). One wrong number can mislead a decision. Checking every sentence by hand doesn't scale, and asking a second big LLM to check is slow, expensive and not always confident when it should be. This project builds a test set of claims checked against source tables, injects realistic errors on purpose, and trains a small, fast model that outputs a probability that each claim is supported. The model must be small enough to run on a laptop, because real bank data can't leave the building.

## How my version differs from the original
The original used 21 real internal risk reports and an open 'System 1' model. Mine uses public company financial statements (SEC XBRL data), template-generated commentary, and a standard small encoder (DeBERTa-v3-small), with calibration as a headline metric.

## Plan
B is the product, A is the sanity check, and C is the comparison. The headline is: as accurate as the LLM judge, better calibrated, 100× faster on CPU.

**First deliverable (MVP):** A benchmark of ~5k claims; F1 by error type, ECE/reliability plot and ms/claim for B vs C; a demo page where you paste a claim and table and get flagged sentences.

## Repository layout
```
docs/GUIDEBOOK.md   architecture, data, evaluation plan, milestones
site/index.html     project page served on Render (static)
src/                implementation (added milestone by milestone)
experiments/        configs and run scripts
results/            outputs, tables and figures
render.yaml         Render static-site blueprint
```

## Quick start
```bash
python -m venv .venv && . .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -e .
```

## Attribution
Independent project by Allwin Steve Paul J on different open data. Inspired by the public abstract of University of Toronto MScAC project 1407-2 (partner: RBC Capital Markets). Not affiliated with or endorsed by RBC Capital Markets or the original project team.
