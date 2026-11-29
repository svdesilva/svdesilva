### Sandesh de Silva

AI product leader. I build B2B products and the reliability layer that makes AI agents safe to ship: evaluation, guardrails, staged rollout, and the decision to go or not go.

[sandeshdesilva.com](https://sandeshdesilva.com) · [LinkedIn](https://www.linkedin.com/in/sandeshdesilva) · Oxford Executive MBA '27

---

### Building now: [celesta](https://github.com/svdesilva/celesta)

[![CI](https://github.com/svdesilva/celesta/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/svdesilva/celesta/actions/workflows/ci.yml)

A Python library that turns agent traces and LLM-judge scores into a **calibrated, statistically defensible ship decision**: SHIP, HOLD or ROLLBACK, written up as a decision memo.

- **Traces**: critical-path latency, retry and ping-pong loop detection, cost attribution
- **Rubrics**: weighted criteria with hard vetoes, deterministic and LLM-judge scorers
- **Policies**: tool allow / deny / approval rules, secret-leak scanning, cost and token budgets
- **Calibration**: does the LLM judge agree with humans? Cohen's κ, Spearman ρ, expected calibration error
- **Gates**: bootstrap comparison, sequential testing (SPRT) for canaries, Pareto frontier, decision memo

Roadmap: a GitHub Action that posts the ship memo on every PR (v0.3), then a small web app for reviewing traces and calibrating judges (v0.4).

---

### Product craft, in the open

| Repository | What it shows |
|------------|---------------|
| [**decisions**](https://github.com/svdesilva/decisions) | Architecture decision records and templates: managed realtime, AI ship gates, API deprecation comms |
| [**launch-coordination**](https://github.com/svdesilva/launch-coordination) | Experiment briefs, customer-impact one-pagers, postmortems, RACI, exec comms |

<details>
<summary>Earlier prototypes, now consolidated into celesta</summary>

| Repository | Became |
|------------|--------|
| [eval-rubric](https://github.com/svdesilva/eval-rubric) | `celesta.rubrics` |
| [agent-trace-review](https://github.com/svdesilva/agent-trace-review) | `celesta.traces` |
| [agent-tool-policy](https://github.com/svdesilva/agent-tool-policy) | `celesta.policies` |
| [model-promotion-gate](https://github.com/svdesilva/model-promotion-gate) | `celesta.gates` |

</details>

---

### Music × math

Classically trained pianist; I also play guitar and bass and produce in Ableton Live ([Bandcamp](https://sdesilva.bandcamp.com)).

| Repository | What it is |
|------------|------------|
| [**tuning-math**](https://github.com/svdesilva/tuning-math) | Cents and ratios: equal temperament vs just intonation vs Pythagorean fifths |
| [**polyrhythm-lcm**](https://github.com/svdesilva/polyrhythm-lcm) | ASCII polyrhythm grids from least-common-multiple pulse math |
| [**mod12-melody**](https://github.com/svdesilva/mod12-melody) | Pitch-class sets: interval vectors and mod-12 inversions |
