# Operational Modes

S1 operates in two primary modes.

```mermaid
flowchart TD
    S1[S1] --> CAL[CALIBRATION]
    S1 --> INF[INFERENCE]
    
    CAL --> GT[Ground truth available]
    INF --> NGT[No ground truth required]
    
    GT --> SL[score + label]
    NGT --> S[score]
    
    SL --> TS[threshold/state]
    S --> DD[downstream decision]
```

---

## Calibration Mode

### Purpose

Calibration establishes the statistical reference required to interpret future non-conformity scores.

It does **not** train or fine-tune the LLM.

### Input

* Calibration questions.
* Reference/ground-truth answers.
* LLM/model configuration.
* Scoring configuration.
* `α`.

### Process

```mermaid
flowchart TD
    Q[Question] --> L[LLM]
    L --> G[Generated Answer]
    G --> N[Non-Conformity Scoring]
    N --> C[Correctness Evaluation]
    C --> S[(score, is_correct)]
    S --> CC[Conformal Calibration]
    CC --> T[q̂ + additional thresholds]
```

### Output

* Generated answers.
* Non-conformity scores.
* Correctness labels.
* Calibration score/label pairs.
* `q̂`.
* `θ_low`.
* `θ_high`.
* Calibration statistics.
* Calibration results.

The project requires all `(non_conformity_score, is_correct_label)` pairs to be collected during calibration. 

---

## Inference Mode

### Purpose

Inference applies the selected and calibrated scorer to new user questions.

### Input

* New user question.
* LLM/model configuration.
* Selected scoring function.
* Active calibration state.

### Process

```mermaid
flowchart TD
    U[User Question] --> L[LLM]
    L --> G[Generated Answer]
    G --> S[Selected S1 Scorer]
    S --> N[Non-Conformity Score]
    N --> S2[S2 Decision Layer]
```

### Output

* Generated answer.
* Non-conformity score.
* Binary prediction where exposed by the S1 interface.

No reference answer is available or required during normal inference. 
