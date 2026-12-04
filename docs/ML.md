# Machine Learning

Three sources shape modelling:

- **Task skills** define the modelling options and valid evaluation.
- **Domain skills** suggest features.
- **Data Cards** constrain what data exists.

## Experiment flow

```mermaid
flowchart LR
    G["Gold"] --> S["Chronological split plan"]
    S --> B1["Seasonal-naive"]
    S --> B2["ETS / AutoARIMA"]
    S --> B3["Lag-based LightGBM"]
    B1 & B2 & B3 --> V["Common forecast origins<br/>MAE, WMAPE, bias, per-horizon"]
    V --> F["Feature-led follow-up"]
    F --> V
    V -- "configuration frozen" --> T["Final test (evaluated once)"]
```

## P0 forecasting task

- **Data:** a public or synthetic panel with enough history, for example entity × location × week with a four-week horizon. The exact dataset and horizon are confirmed at kickoff.
- **Approaches:**
  - a seasonal-naive baseline
  - one CPU-friendly statistical model (ETS or AutoARIMA)
  - lag-based LightGBM through MLForecast or trusted direct code
- **Iteration:** at least one dataset-specific feature hypothesis and one follow-up experiment.
- **Metrics:** MAE, WMAPE (when the denominator is non-zero), signed bias, per-horizon results and runtime.
- **Baselines:** a conventional fixed pipeline, plus an optional AutoGluon baseline under the same split and compute limits. We don't promise the agent will win.

After each experiment, Litmus:

- compares results on the same validation folds and metrics
- diagnoses overfitting, bias, temporal drift and per-horizon performance
- proposes the next feature or model change

Unsuccessful hypotheses are recorded, not hidden.

## P1 transfer and tuning

If the core workflow is stable, Litmus will try a second task: predictive-maintenance classification or remaining-useful-life (RUL) regression on another dataset. That task uses its own split, aligned with how the model would be deployed, and suitable metrics: PR-AUC and recall/precision for imbalanced classification, or regression error. Bounded feature selection and Optuna or AutoML trials happen only if time remains.

## Dynamic features

Litmus limits which operations features can use. It does not limit the agent's ability to propose new combinations of them.

```yaml
feature: F_NEW_01
expression: divide(rolling_mean(F_QTY, 4), rolling_mean(F_QTY, 12))
group_by: [F_ENTITY, F_SITE]
time: F_WEEK
relative_to: prediction_cutoff
availability: reported_history
zero_denominator: null
rationale: recent vs longer-term demand
```

The feature language rules:

- Expressions are nested and structured, with allowlisted functions and typed arguments.
- Depth and window sizes are bounded.
- Each feature carries explicit temporal rules.
- Expressions compile to approved native operators, reusing Feature-engine, MLForecast and basic expressions. Featuretools is optional for relational features.
- P0 executes no arbitrary generated Python.

## Leakage controls

| Risk | Control |
|---|---|
| Temporal join | Use available-at timestamps and the historical version as of the origin. Event time alone is not enough |
| Label horizon | Label at *t+h*; for every *h*, features use only information available at *t* |
| Known future | Calendar data and confirmed plans are allowed. Realized stock, shipments and promotions are prohibited |
| Fold fit | Imputation, encoding, scaling, selection and tuning are fit on training folds only |
| Split selection | Chronological split with label availability and an optional gap; group-aware holdout for unseen entities where needed |
| Final test | Sealed from EDA and workers; configuration frozen before a single evaluation. Later tuning needs a fresh holdout |
| Perturbation | Change observations after the cutoff and confirm that features at the cutoff are unchanged |
| Lineage | Record source aliases, operator tree, group keys, availability, cutoff, fitted state and input version |

These checks run at Gold construction, feature computation, validation and model selection. A final leakage scan on its own is not enough.

Statistical checks cannot confirm business availability when timestamps or historical versions are missing. In that case the agent flags the uncertainty.

Litmus is described as **leakage-aware with tested controls**, not leakage-proof.
