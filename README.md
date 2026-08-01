# MLOps Toolkit — reusable eval-gating and drift-monitoring, not tied to one project

Two operational disciplines, one toolkit, because they're the same underlying problem viewed from two angles: **don't let a change ship if it makes things worse, and know when "worse" has already happened quietly in production.**

- **Eval-gate** — for LLM/agent systems. Runs a project's frozen eval set on every PR, compares against the last known-good baseline, blocks merge if it regresses.
- **Drift-monitor + retrain-trigger** — for trained ML models. Tracks feature and prediction-distribution drift over time, triggers retraining when drift crosses a threshold, and only promotes the retrained model if it beats the one currently serving.

> **Status: in development.**

---

## 1. Why one toolkit, not two

This didn't start as one thing. `governed-mcp-agent` needed CI-level eval regression checking; `meridian-risk-ml` needed drift detection and retraining automation. Building both bespoke, inside each of those repos, would have been two narrower, less reusable pieces of work.

The same discipline used to decide `meridian-backend` deserved its own repo applies here directly: **extract a shared service only when there are real, distinct consumers who need it.** There are two — `governed-mcp-agent` (eval-gate) and `meridian-risk-ml` (drift-monitor, retrain-trigger). That's what justifies this being a standalone toolkit instead of two one-off GitHub Actions living inside two different repos.

---

## 2. What it does

### Eval-gate

```
PR opened/updated
  → run the target project's frozen eval set (attack corpus + benign tasks,
    retrieval eval, whatever that project defines)
  → compare scores against the last known-good baseline (stored as a
    tagged artifact, not recomputed from scratch each time)
  → post a comment on the PR: score deltas, cost deltas, latency deltas
  → FAIL the check if any metric regresses past its configured threshold
```

A PR that makes an agent measurably worse — cheaper attacks succeeding, more benign tasks refused, latency spiking — doesn't merge silently. The regression is visible in the PR itself, not discovered after deploy.

### Drift-monitor + retrain-trigger

```
scheduled run (e.g. daily)
  → pull recent production predictions + their input features from the
    target model's logs
  → compare feature distributions and prediction-score distributions
    against the training-time baseline (statistical distance measures,
    via evidently — not reinvented)
  → if drift crosses threshold: call the model service's /train endpoint
  → evaluate the newly trained candidate against the same held-out set
    used originally
  → promote the new model ONLY if it beats the currently-serving one
    on the metrics that matter (precision/recall for a classifier,
    not just "did training complete")
```

A model is never replaced just because retraining ran — it's replaced because the retrained version is measurably better, checked the same way eval-gate checks a PR.

---

## 3. Architecture

Reusable **GitHub Actions**, not a hosted service — this keeps the toolkit at effectively zero cost, and means "adopting" it is adding a workflow file, not deploying and maintaining another always-on API.

```
mlops-toolkit/
  .github/actions/
    eval-gate/           ← composite action: run eval, compare, comment, fail/pass
    drift-monitor/       ← composite action: pull logs, compute drift, decide
  src/
    eval_gate/            ← comparison logic, threshold config, PR comment formatting
    drift_monitor/        ← evidently-based drift computation, retrain-trigger client
  configs/
    thresholds.example.yaml   ← per-project regression/drift thresholds
```

**Consuming repos reference this with a single line:**
```yaml
# in governed-mcp-agent's .github/workflows/eval.yml
- uses: KiRzEa/mlops-toolkit/.github/actions/eval-gate@main
  with:
    eval-command: "python -m eval.run_sweep"
    thresholds-file: "configs/eval-thresholds.yaml"
```

---

## 4. Consumers

| Repo | Uses |
|---|---|
| [`governed-mcp-agent`](https://github.com/KiRzEa/governed-mcp-agent) | `eval-gate` on every PR — the control-cost measurement sweep becomes a CI check, not just a README table updated by hand |
| [`meridian-risk-ml`](https://github.com/KiRzEa/meridian-risk-ml) | `drift-monitor` on a schedule against its production prediction logs, `retrain-trigger` calling that repo's `/train` endpoint, then `eval-gate`'s comparison logic to decide whether the new model actually gets promoted |

No domain data of its own — this toolkit consumes metrics and logs *from* other repos, it doesn't own a database.

---

## 5. Infrastructure

| Component | Service | Tier |
|---|---|---|
| Execution | GitHub Actions | Free tier |
| Historical eval/drift scores (trend over time) | Cosmos DB for MongoDB — vCore free tier | Free |

No LLM calls, no always-on compute. Target: **$0/month** in steady state — the only cost this toolkit could ever introduce is the eval runs it triggers inside a consumer's own repo, which that repo already accounts for in its own cost model.

---

## 6. Stack

Python · GitHub Actions (composite actions) · [evidently](https://github.com/evidentlyai/evidently) for drift computation · Cosmos vCore (Mongo API) for historical scores

---

## 7. Honest limitations

- Eval-gate is only as good as the eval set it's given — a weak or gameable eval produces a false sense of safety. Every consuming repo's eval set is expected to name its own known-weak question classes, per that repo's own README discipline.
- Drift detection flags statistical distribution shift, not necessarily *harmful* shift — a threshold that's too sensitive triggers unnecessary retraining, too loose misses real decay. Threshold tuning is per-project and stated as an open problem, not solved generically here.
- This toolkit doesn't roll back a bad *merge* automatically — eval-gate blocks the PR; it doesn't undo something already deployed. Rollback is out of scope here.

## 8. Roadmap

- [ ] `eval-gate` composite action — run, compare, comment, pass/fail
- [ ] Baseline storage/versioning for eval scores
- [ ] `drift-monitor` composite action using `evidently`
- [ ] `retrain-trigger` — calls a target model service's `/train`
- [ ] Model promotion logic (new vs. currently-serving, on held-out metrics)
- [ ] Wire into `governed-mcp-agent` (eval-gate)
- [ ] Wire into `meridian-risk-ml` (drift-monitor + retrain-trigger)
