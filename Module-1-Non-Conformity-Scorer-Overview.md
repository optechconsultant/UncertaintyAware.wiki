# Module 1 — Non-Conformity Scorer

## Module Overview

### Purpose

The **Non-Conformity Scorer (S1)** is the mathematical core of ConformalGuard.

Its purpose is to convert an LLM-generated answer into a **non-conformity score in the range `[0, 1]`**, where:

* `0` represents highly conforming model behaviour.
* `1` represents highly non-conforming model behaviour.

The score is subsequently used by the downstream decision layer to determine whether an answer should pass, be reviewed, or be flagged.

The project does **not** prescribe a final scoring function. Designing and empirically validating that function is the primary research responsibility of S1. 

### Position in the system

```mermaid
flowchart LR
    A[User / Calibration Question] --> B[LLM]
    B --> C[S1<br/>Non-Conformity Scorer]
    C --> D[Non-Conformity Score]
    D --> E[S2<br/>Adaptive Flagging]
    E --> F[PASS / REVIEW / FLAG]
```

During calibration, S1 additionally evaluates the generated answer against a reference answer and uses the resulting score/label pairs to establish the calibration state.

```mermaid
flowchart LR
    A[Calibration Dataset] --> B[LLM]
    B --> C[S1 Scorer]
    C --> D[Score]
    B --> E[Correctness Evaluation]
    E --> F[Correct / Wrong]
    D --> G[Conformal Calibration]
    F --> G
    G --> H[q̂ / Thresholds]
```

The project architecture defines calibration as running the LLM on calibration questions, applying S1's scoring function, evaluating correctness against ground truth, collecting `(score, label)` pairs, and performing conformal calibration. Runtime inference uses the same scoring function without ground truth. 

---

## Module 1 at a Glance

This should be the final short reference on the Wiki.

```mermaid
flowchart TD
    M1[MODULE 1<br/>NON-CONFORMITY SCORER] --> CAL[CALIBRATION]
    M1 --> INF[INFERENCE]
    
    CAL --> Q1[Question + Reference]
    Q1 --> L1[LLM]
    L1 --> S1_1[S1 Scorer]
    S1_1 --> SL[Score + Label]
    SL --> CC[Conformal Calibration]
    CC --> T[q̂ / thresholds]
    
    INF --> Q2[User Question]
    Q2 --> L2[LLM]
    L2 --> S1_2[S1 Scorer]
    S1_2 --> S[Score]
    S --> S2[S2]
    S2 --> D[Decision]
```

### Core principle

> **S1 determines how non-conforming an LLM response is. Calibration determines how that score should be interpreted. S2 determines what operational action should be taken from it.**

*(Note: We deliberately do **not** document a final implementation here such as `score = 0.7 * entropy + 0.3 * embedding_distance` or claim that embedding distance is the selected approach, as the scorer is an open research deliverable.)*
