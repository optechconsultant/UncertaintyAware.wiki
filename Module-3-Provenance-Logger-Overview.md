# Module 3 — Provenance Logger

## Module Overview

### Purpose

The **Provenance Logger (S3)** is the observability core of ConformalGuard.

Its purpose is to convert every raw inference event into a **durable, queryable provenance record**, and to continuously test that record for statistically anomalous failure patterns, so that:

* Nothing the system decides is ever lost or unaccounted for.
* Topic-level degradation is surfaced automatically, not discovered by chance.

The resulting alerts are what the downstream layers use to decide whether the dashboard should raise a warning or whether the system should recalibrate.

The project does **not** prescribe a single fixed statistical test or storage engine. Bonferroni correction is the specified baseline, but empirically justifying trend detection, alert thresholds, and any extension beyond that baseline is the primary research responsibility of S3.

### Position in the system

```mermaid
flowchart LR
    A[PASS / REVIEW / FLAG<br/>Decision] --> B[S3<br/>Provenance Logger]
    B --> C[SQLite Store]
    C --> D[Failure Analyser]
    D --> E[Dashboard / Recalibration Trigger]
```

During analysis, S3 additionally runs a statistical test over each topic's recent history and uses the resulting alert state to decide whether the dashboard should be warned or the recalibrator should be signalled.

```mermaid
flowchart LR
    A[Logged Events] --> B[SQLite Store]
    B --> C[Per-Topic<br/>Sample]
    C --> D[Bonferroni-Corrected<br/>Significance Test]
    D --> E[Alert / No Alert]
    E --> F[Dashboard]
    E --> G[Recalibration Trigger]
```

The project architecture defines logging as recording every inference atomically the moment a decision is made by S2, and defines analysis as periodically re-testing each topic's recent flag rate against its expected rate, correcting for the fact that many topics are tested simultaneously. Logging never blocks on analysis, and analysis never blocks on logging.

---

## Module 3 at a Glance

This should be the final short reference on the Wiki.

```mermaid
flowchart TD
    M3[MODULE 3<br/>PROVENANCE LOGGER] --> LOG[LOGGING]
    M3 --> ANA[ANALYSIS]

    LOG --> D1[Decision from S2]
    D1 --> LR[log_result]
    LR --> AW[Atomic Write<br/>INPROGRESS to DONE]
    AW --> ST[SQLite Store]

    ANA --> ST
    ST --> Q[query / trend]
    Q --> FA[Failure Analyser]
    FA --> BT[Bonferroni Test]
    BT --> AL[Alert]
    AL --> DB[Dashboard]
    AL --> RC[Recalibration Trigger]
```

### Core principle

> **S3 determines what happened. The failure analyser determines whether what happened is statistically anomalous. The dashboard and recalibrator determine what to do about it.**

*(Note: We deliberately do **not** document a single final alerting implementation here — such as claiming a fixed rolling-window size or a specific significance threshold — as the analyser's exact statistical design is an open research deliverable for S3 to justify empirically.)*