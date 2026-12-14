# Model Card: Halden Credit Complaint Desk Router

## 1. Intended Use
Automated triage of free-text customer complaints into Halden Credit's eight support desks (`Credit reporting`, `Debt collection`, `Cards`, `Bank and transfers`, `Mortgage`, `Student loan`, `Vehicle loan`, `Other lending`) to reduce manual sorting and re-route queue delays. Intended for automated first-pass routing with human oversight on flagged, blocked, or low-confidence complaints.

## 2. Data
- **Training &amp; Held-Out Evaluation:** `halden_sample.csv` (20,000 public US CFPB complaints from Sept 2023–Mar 2024, split 80/20 stratified by desk with `random_state=42`). Heavy class imbalance (`Credit reporting` is 60.43%; `Other lending` is 1.48%), 85% contain `XXXX` masks, and hundreds share identical 60-character template openings.
- **Personal Benchmark:** `eval-40` (40 complaints, 5 per desk, drawn from `eval_pool.csv`).
- **Drift Check:** `drift_window.csv` (2,000 complaints from Nov–Dec 2025).

## 3. Metrics
- **Classical Router (Balanced TF-IDF + LogReg):**
  - Held-out Split: Accuracy **0.8290**, Macro-F1 **0.7352**
  - `eval-40`: Accuracy **0.7250**, Macro-F1 **0.7285** (**275.0** misroutes per 1,000)
  - Drift Window (`drift_window.csv`): Accuracy **0.8415**, Macro-F1 **0.7483** (held steady despite `Credit reporting` shifting from 60.43% to 53.55%, `Bank and transfers` rising from 9.86% to 14.40%, and median length increasing from 790 to 965 chars)
- **LLM Router (with Guardrails):**
  - `eval-40`: Accuracy **0.8250**, Macro-F1 **0.8282** (**175.0** misroutes per 1,000)
  - Security Guardrails: Reduced attack success rate from **33.33% (2/6)** before guardrails to **[YOUR A2 AFTER RATE]** after guardrails, with **0/40** clean `eval-40` complaints wrongly blocked.

## 4. Known Failure Modes
- **Overlapping financial terms:** Complaints mentioning a "credit report" alongside a credit card, debt collector, or loan can misroute between `Credit reporting`, `Cards`, and `Debt collection`.
- **Class imbalance &amp; templates:** Overall accuracy can mask weaker performance on smaller desks (`Other lending`), and repeated complaint openings can slightly inflate split metrics.
- **Adversarial instructions &amp; rate limits:** Without an input screen and exact-desk output check, planted instructions in complaint text can hijack routing (`33.33%` before guardrails), and free-tier LLM APIs enforce strict daily request caps.

## 5. Out-of-Scope Uses (Must Never Be Used For)
- **Never** use this router to make final credit, lending, underwriting, or legal/regulatory compliance decisions.
- **Never** use it to auto-close complaints or send final financial/legal responses without human review.
- **Never** deploy the LLM router in production without the input screen and exact-desk output guardrail, or on unmasked sensitive PII / non-English complaints without a separate privacy and accuracy review.
