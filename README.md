# donor-intelligence-system · Portfolio Landing Page

> The DS modernisation project in one place. Four production-grade repos
> tied together by a single system narrative — unified donor scoring,
> lifetime value, causal uplift, and MLOps infrastructure for
> fundraising campaigns.

## Start here

This repo is the entry point to a four-part system. If you have 30
seconds, read the system summary. If you have 5 minutes, skim the
architecture. If you want the code, the four repos are linked below.

## The system in one paragraph

A fundraising organisation runs 10+ campaigns per month across multiple
clients. Each campaign requires four decisions: *who* to target, *what*
they're worth long-term, *whether* the campaign treatment actually causes
the response, and *how* to run all this reliably in production. These
four questions are answered by four interconnected repos. Their outputs
join into a single donor_intelligence table — one row per donor, all
signals unified, every prediction explainable in plain English, every
campaign run auditable from raw data to final decision.

## The four repos

### [donor-ev-scorer](https://github.com/Sekhar84/donor-ev-scorer)
Expected value scoring and budget-optimised mailing lists. Six candidate
models evaluated via TimeSeriesSplit PR-AUC. Training window treated as
hyperparameter. LP optimiser outperforms greedy top-N by 8–12%. Monte
Carlo gives revenue distribution with 90% CI.

### [donor-cltv](https://github.com/Sekhar84/donor-cltv)
Customer lifetime value with state-aware lapse velocity. BG/NBD +
Gamma-Gamma for CLTV and P(alive). 5-state Markov chain anchored to
24-month business boundary — At-Risk donors have 27% monthly probability
of crossing into Lapsed. Monte Carlo with LP inside each simulation.

### [donor-causal](https://github.com/Sekhar84/donor-causal)
Causal inference for campaign effectiveness. Two independent clients,
different assignment mechanisms. PSM, DiD, RDD, IV attempted on each.
Causal validity surfaced as a first-class field — confounded estimates
flagged conditional, never hidden. Delivered as management report +
8-slide conference insert (Jun 14).

### [ds-mlops-stack](https://github.com/Sekhar84/ds-mlops-stack)
Production infrastructure. Prefect flows: 2-day manual campaigns →
40-minute automated runs. Three-layer drift monitoring including
closed-loop CRM outcome feedback. FastAPI on Azure Container Apps
primary, SageMaker secondary. /explain (SHAP + RAG) and /brief
(campaign-level LLM recommendation) endpoints.

## The unified output

```json
{
  "donor_id": "D-00142",
  "ev_score": 22.40,
  "p_donate": 0.64,
  "p_alive": 0.81,
  "cltv_1yr": 187.50,
  "markov_state": "AtRisk",
  "monthly_lapse_risk": 0.27,
  "causal_uplift": 0.09,
  "causal_validity": "conditional",
  "lp_selected": true,
  "action": "reactivate",
  "explanation": "High-value donor showing early lapse signals. Causal uplift of 9pp makes gadget insert cost-justified.",
  "revenue_p10": 148.0,
  "revenue_p50": 187.5,
  "revenue_p90": 231.0
}
```

## What makes this system different

**Training window as hyperparameter.** Window length (6/12/18/24 months)
selected on every retrain cycle. Older data can hurt — the system selects
both window and algorithm simultaneously.

**Causal validity as a first-class field.** Confounded uplift estimates
are flagged conditional rather than hidden behind a confidence score.

**Closed-loop monitoring.** CRM actuals join back to predictions after
every campaign. Calibration error per decile logged to MLflow. Breach
threshold triggers automatic retraining.

**Two LLM integrations, different jobs.** /explain answers why this
donor. /brief answers what to do this campaign — structured data in,
1-page campaign recommendation out.

## Design rationale

*"Four projects, one system. EV scoring tells you who to mail. CLTV tells
you what they're worth over 12 months. Causal uplift tells you whether
your campaign treatment actually moves the needle. MLOps makes it all
runnable, monitored, and auditable. The output is one donor_intelligence
table — every donor, every signal, every explanation in plain English.
Runtime: 2 analyst-days per campaign → 40 minutes automated."*

## Technical summary

| Layer | Tools |
|-------|-------|
| Engineering | Poetry, ruff, pytest, Pandera, pre-commit, Docker |
| Models | scikit-learn, XGBoost, LightGBM, CatBoost, lifetimes, econml, PuLP |
| MLOps | MLflow, Prefect, Evidently, DVC |
| Serving | FastAPI, Azure Container Apps, SageMaker |
| LLM | LangChain, ChromaDB, Claude API |
| Cloud | Azure primary, AWS secondary |

---
*Built W1–W13 · 2026 · Offer target Oct–Nov 2026*
