# Small, Fast Hallucination Detection for AI-Written Risk Reports

> Can a small on-prem yes/no classifier catch wrong figures in LLM-written risk commentary as well as an LLM judge, at a fraction of the cost?

**Live page:** https://fin-hallucination-checker.onrender.com
**Guidebook:** [docs/GUIDEBOOK.md](docs/GUIDEBOOK.md)
**Status:** architecture and plan done; implementation in progress.

## Problem
Banks now draft risk commentary with LLMs. One misattributed number can mislead a desk. Manual checking doesn't scale to daily reports, LLM judges are slow, costly and poorly calibrated, and sensitive data can't leave the bank — so the checker must be small and run locally.

## Goal
Build a benchmark of factual claims extracted from synthetic risk reports, verified against source tables, with controlled injected errors (wrong number, wrong entity, wrong direction, wrong period). Train/fine-tune a small single-step classifier that outputs P(supported) and compare it to an LLM judge on accuracy, calibration and speed.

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
Independent re-implementation by Allwin Steve Paul J, using public data only. Inspired by the public abstract of University of Toronto MScAC project 1407-2 (partner: RBC Capital Markets). Not affiliated with or endorsed by RBC Capital Markets or the original project team.
