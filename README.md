# Halden Credit — Complaint Desk Triage

Automated complaint routing comparing a Classical Router (TF-IDF + Logistic Regression) and an LLM Router across Halden Credit's eight support desks.

## Repository Contents
- `halden_routing.ipynb` — Main notebook (Tasks C1–C5: data audit, classical router, eval-40 LLM router, comparison table, and gate check)
- `make_eval40.py` — Script to generate the learner's personal `eval-40` test set from `eval_pool.csv`
- `mlruns/` — Logged MLflow experiment runs (classical router and LLM router)
- `gate_evidence.md` — LLM Task Gate evidence (original prompt/response, critique, corrected prompt/response)
- `memo.md` — One-page case-study memo

## Setup &amp; How to Run

1. **Install dependencies:**
   ```bash
   pip install pandas scikit-learn matplotlib mlflow openai google-genai\n