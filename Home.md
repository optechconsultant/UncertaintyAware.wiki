# 🛡️ ConformalGuard 

> **ConformalGuard** is an uncertainty-aware middleware that sits between an application and its language model. 

It takes the model's answer, calculates a risk score, and decides whether the answer can `PASS`, requires `REVIEW`, or should be `FLAG`ged. It does not try to prove that an answer is definitively "true"—instead, it acts as a safety net to catch answers that deviate from the distribution of answers we normally trust.

---

## 🧭 Quick Start

If you are new to the project, here is the recommended reading order to get up to speed:

1.  **[System Architecture](system-architecture)** — Understand the big picture and how a request flows through the system.
2.  **[Scoring Design](scoring-design)** — Learn about the research behind the risk score.
3.  **[Scorer Architecture](nonconformity-architecture)** — Dive into the mechanics of the Non-Conformity Scorer module.
4. ⚖️ **[Calibration](calibration-design)** — See how we set the thresholds for routing.
5. 🔬 **[Evaluation Plan](evaluation-plan)** — Discover how we test and validate our scoring methods.

---

## 📚 Documentation Directory

Explore the full documentation structure below:

### Architecture & Design
- **[System Architecture](system-architecture)**: High-level pipeline overview.
- **[Nonconformity Scorer](nonconformity-architecture)**: Student 1's scoring module.
- **[Scoring Design](scoring-design)**: Methods and metrics for risk scoring.
- **[Calibration](calibration-design)**: Setting the `PASS` / `REVIEW` / `FLAG` thresholds.

### Logs & Decisions
- **[Open Decisions](OPEN_DECISIONS)**: Active research questions we are currently solving.
- **[Design Log](DESIGN_LOG)**: Historical record of major project decisions.
- **[ADR 001: Scoring Strategy](ADR-001-scoring-strategy)**
- **[ADR 002: Calibration Method](ADR-002-calibration-method)**
