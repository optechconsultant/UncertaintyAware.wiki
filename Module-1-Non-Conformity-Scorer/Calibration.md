# Calibration

## What calibration means

Calibration establishes the relationship between:

```mermaid
flowchart TD
    S[Non-Conformity Score] --> C[Observed Correctness]
```

using a held-out calibration dataset.

It produces the threshold/state required for runtime operation.

The project explicitly describes the calibration process as:

```mermaid
flowchart LR
    A[LLM] --> B[Scoring Function]
    B --> C[Correctness Evaluation]
    C --> D[Score, Label Pairs]
    D --> E[Conformal Quantile Calibration]
    E --> F[Threshold]
```

with no user queries served during the calibration phase. 

---

## Calibration flow

```mermaid
flowchart TD
    A[Calibration Dataset] --> B[Generate LLM Answer]
    B --> C[Compute Non-Conformity Score]
    B --> D[Evaluate Correctness]
    C --> E[(Score, Label)]
    D --> E
    E --> F[Conformal Calibration]
    F --> G[q̂]
    F --> H[θ_low / θ_high]
    F --> I[Calibration Results]
```

---

## Calibration records

For each calibration example:

```mermaid
flowchart TD
    Q[Question] --> G[Generated Answer]
    R[Reference Answer] --> G
    G --> S[Score]
    G --> L[Correctness Label]
    S --> P[(Score, is_correct)]
    L --> P
```

S1 collects these pairs across the calibration dataset. 

---

## Threshold `q̂`

The proposal specifies computing the conformal threshold from the sorted scores of correct examples using the finite-sample conformal position:

$$
\hat q =
\text{score at }
\left\lceil(n+1)(1-\alpha)\right\rceil
$$

where:

* `n` is the relevant calibration-set size.
* `α` is the target miscoverage level.

This formulation should be treated as the **current project specification**. 

### Important open question

The exact implementation of this formulation should be verified before coding because the choice of calibration-score population is mathematically significant.

Document this as an open design decision rather than silently changing the proposal.

---

## Three-zone thresholds

The proposal additionally requires:

```text
θ_low
θ_high
```

derived from percentiles of the correct and wrong score distributions. 

Conceptually:

```text
0                 θ_low              θ_high                1
│────────────────────│──────────────────│──────────────────│
       Lower                Middle              Higher
       zone                 zone                 zone
```

The proposal does **not specify the exact percentile values**, so these remain an implementation/research decision.
