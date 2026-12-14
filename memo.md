# Halden Credit: Complaint Desk Triage

## Situation
Halden Credit receives free-text customer complaints and must route each one to the right one of eight support desks. When a complaint goes to the wrong desk, it sits waiting for a human to re-route it while the customer's response clock keeps running. I compared a classical TF-IDF + Logistic Regression router against a prompted LLM router on CFPB complaint data.

## What I built
1. **Data Audit &amp; Split (C1):** Audited 20,000 complaints in `halden_sample.csv` and created a stratified 80/20 split (`random_state=42`). Always predicting `Credit reporting` gives **0.604** accuracy without reading any text, so models must beat 0.604 and be judged on **macro-F1**.
2. **Classical Router &amp; Tuning (C2, B1):** Trained TF-IDF + Logistic Regression on the 80% training split and logged 4 single-change runs in MLflow (baseline `C=1.0`, `class_weight="balanced"`, unigrams `(1,1)`, and `C=5.0`). I selected **b1_C_5** by **macro-F1** (**0.7352**) because overall accuracy hides errors on smaller desks like `Other lending` (1.5%).
3. **LLM Router, Gate &amp; Reply Chain (C3, C5, B3):** Built a Role-Task-Context-Format prompt with a documented mapping rule and ran it on my `eval-40` set. For the task gate, I fixed a misrouted `Cards` complaint (Index 20) by adding boundary rules so the model prioritizes the underlying product over how the customer discovered it. I also added a JSON holding-reply step (`desk`, `reply`, `needs_human`), producing **[YOUR B3 VALID COUNT]/40** valid JSON outputs.

## Results
| Router | Accuracy (eval-40) | Macro-F1 (eval-40) | Misroutes per 1,000 |
| :--- | :---: | :---: | :---: |
| Classical (TF-IDF + LogReg) | 0.7250 | 0.7285 | 275.0 |
| LLM Router | 0.8250 | 0.8282 | 175.0 |

**Business observation:** On `eval-40`, the LLM router cuts misroutes from **275.0** to **175.0** per 1,000 complaints—saving **100 customers per 1,000** from waiting in Halden's re-route queue while their response clock runs.

**Error Analysis &amp; Re-split (B2):**
- **Top 3 confused pairs:** (1) `Credit reporting` → `Debt collection` (190 errors): debt-law citations and phrases like "discharge of debt" pull TF-IDF toward Debt collection even when disputing a credit report.
(2) `Credit reportin`→ `cards`(88 errors): complaints repeatedly mention "credit card" / "credit cards," card balances, and returned payments while describing unauthorized cards or delinquent reporting on a credit report, pulling TF-IDF toward Cards. (3) `Debt collection` → `Credit reporting` (60 errors): debt-collection complaints frequently mention "credit report," "Equifax," "false credit info," and removing "fraudulent accounts and inquiries," which pull TF-IDF toward the larger Credit reporting desk.
- **Grouped re-split (first 60 chars):** Keeping repeated openings on the same side changed accuracy from **0.8290** to **0.8537** and macro-F1 from **0.7352** to **0.7345**, showing the balanced model's macro-F1 held steady when template leakage was removed.

## What I would deploy
I recommend deploying the **LLM Router** because it achieves higher accuracy (**0.8250**) and macro-F1 (**0.8282**), reducing wrong-desk handoffs by 100 per 1,000 complaints. **What would change my mind:** I would switch to the **Classical Router** if the LLM router's macro-F1 fell below **0.73** (or misroutes approached **275 per 1,000**), or if daily complaint volume exceeded our API provider's daily request limit.

## Risks
- **Who is hurt when the router fails:** Customers wait longer in the re-route queue while their response clock keeps running on urgent financial issues, and Halden coordinators waste time manually re-triaging misrouted tickets.
- **Class imbalance &amp; templates:** High overall accuracy can mask poor performance on smaller desks (`Other lending`), and repeated complaint templates can inflate split scores.
- **Formatting &amp; prompt manipulation:** Free-text LLM outputs can break downstream JSON parsing without strict checks, and adversarial text inside complaints could manipulate routing.

## What I would monitor
- Weekly **macro-F1** and **per-desk accuracy** (to catch drops on smaller desks).
- **Re-route queue volume** and **JSON valid-output rate** for holding replies.
- **API rate-limit errors** and **input drift** in desk mix and complaint length.
