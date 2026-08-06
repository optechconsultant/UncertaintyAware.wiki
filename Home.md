# ConformalGuard

> Middleware that sits between an application and its language model. It scores answers for risk and decides if they pass, need review, or should be flagged. It doesn't prove an answer is true. It just catches answers that look unusual compared to trusted data.

---

### 01 / START HERE
If you are new, read these in order:
1. [System Architecture](architecture/system-architecture)
2. [Scoring Design](design/scoring-design)
3. [Scorer Architecture](architecture/nonconformity-architecture)
4. [Calibration](design/calibration-design)
5. [Evaluation Plan](research/evaluation-plan)

<br>

### 02 / ARCHITECTURE & DESIGN
Details on the pipeline and modules.
- [System Architecture](architecture/system-architecture)
- [Nonconformity Scorer](architecture/nonconformity-architecture)
- [Scoring Design](design/scoring-design)
- [Calibration](design/calibration-design)

<br>

### 03 / LOGS & DECISIONS
Records of what we chose and why.
- [Open Decisions](OPEN_DECISIONS)
- [Design Log](DESIGN_LOG)
- [ADR 001: Scoring Strategy](adr/ADR-001-scoring-strategy)
- [ADR 002: Calibration Method](adr/ADR-002-calibration-method)

<br>

### 04 / DIAGRAMS & RESEARCH
Visuals and testing plans.
- [System Overview](diagrams/system-overview)
- [Nonconformity Scorer Flow](diagrams/nonconformity-scorer-flow)
- [Evaluation Plan](research/evaluation-plan)
