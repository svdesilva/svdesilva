### Sandesh de Silva

AI product leader. I build B2B products and the tooling that makes AI agents safe to ship and worth keeping: what an agent may do, whether a change is good enough to release, and whether people keep using it afterwards.

[sandeshdesilva.com](https://sandeshdesilva.com) · [LinkedIn](https://www.linkedin.com/in/sandeshdesilva) · Oxford Executive MBA '27

---

### Open-source tools for shipping AI products

| | Project | The question it answers |
|---|---|---|
| **Before it acts** | [**agent-tool-policy**](https://github.com/svdesilva/agent-tool-policy) | Which tools may this agent call, with which arguments, how often, and when must a human approve? Policies as YAML, enforced at runtime, unit-tested and diffed in code review. |
| **Before it ships** | [**celesta**](https://github.com/svdesilva/celesta) | Is this change good enough to release? Turns agent traces and calibrated LLM-judge scores into a SHIP, HOLD or ROLLBACK decision with the statistics behind it. |
| **After it launches** | [**lapse**](https://github.com/svdesilva/lapse) | Are people still coming back? Watches stickiness and sends a Slack, email or text message when regular users go quiet, an account pulls back or new signups stop returning. |

#### [celesta](https://github.com/svdesilva/celesta) · Python

[![CI](https://github.com/svdesilva/celesta/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/svdesilva/celesta/actions/workflows/ci.yml)

- **Traces**: critical-path latency, retry and ping-pong loop detection, cost attribution; imports OpenTelemetry GenAI and Langfuse exports
- **Rubrics**: weighted criteria with hard vetoes, deterministic and LLM-judge scorers
- **Calibration**: does the LLM judge agree with humans? Cohen's κ, Spearman ρ, expected calibration error
- **Gates**: bootstrap comparison, sequential testing (SPRT) for canaries, Pareto frontier, and a decision memo

#### [agent-tool-policy](https://github.com/svdesilva/agent-tool-policy) · TypeScript

[![CI](https://github.com/svdesilva/agent-tool-policy/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/svdesilva/agent-tool-policy/actions/workflows/ci.yml)

- First-match `allow` / `deny` / `approve` rules with conditions on arguments and caller context
- Rate limits, session budgets, human approval hooks and redacted audit logs around any tool function
- `tool-policy test` and `tool-policy diff`: reviewers see which decisions a policy change flips, not just which YAML lines moved

#### [lapse](https://github.com/svdesilva/lapse) · TypeScript

[![CI](https://github.com/svdesilva/lapse/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/svdesilva/lapse/actions/workflows/ci.yml)

- Stickiness (DAU/MAU), cohort retention, regular users who went quiet, and accounts that pulled back, from one row per user per day
- Alerts only when a change is both large and unusual for the product, with the false-alarm rate measured on synthetic products
- Self-hosted, zero runtime dependencies (Node's built-in SQLite and HTTP), one-line browser snippet

---

### Product craft, in the open

| Repository | What it shows |
|------------|---------------|
| [**decisions**](https://github.com/svdesilva/decisions) | Architecture decision records: managed realtime, AI ship gates, API deprecation comms |
| [**launch-coordination**](https://github.com/svdesilva/launch-coordination) | Experiment briefs, customer-impact one-pagers, postmortems, RACI, exec comms |

<details>
<summary>Earlier prototypes, now part of celesta</summary>

| Repository | Became |
|------------|--------|
| [eval-rubric](https://github.com/svdesilva/eval-rubric) | `celesta.rubrics` |
| [agent-trace-review](https://github.com/svdesilva/agent-trace-review) | `celesta.traces` |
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
