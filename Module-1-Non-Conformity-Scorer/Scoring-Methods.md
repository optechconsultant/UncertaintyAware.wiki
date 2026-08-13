# Scoring Methods

## Non-Conformity Scoring

### Definition

For a question `x` and LLM `fθ`, the project defines the non-conformity score conceptually as:

$$
s(x,f_\theta) \in [0,1]
$$

The score represents how unusual or non-conforming the model's response is relative to the behaviour observed during calibration.

### Score semantics

```text
0 ─────────────────────────────── 1
│                                  │
Highly conforming          Highly non-conforming
Likely correct             Likely wrong
```

The project explicitly defines:

> `0` = highly conforming, likely correct
> `1` = highly non-conforming, likely wrong. 

### Why the score matters

The score is the central signal consumed by the rest of the system.

```mermaid
flowchart TD
    S[Scoring Function] --> N[Non-Conformity Score]
    N --> C[Calibration]
    C --> T[Threshold]
    T --> R[Runtime Decision]
```

Therefore, changing the scoring function changes the score distribution and requires the calibration state to be reconsidered.

### Important design constraint

There is **no predefined final scoring formula**.

The project explicitly treats the choice of `s(·)` as the research contribution of Student 1. 

---

## Candidate Scoring Methods

S1 must investigate multiple approaches rather than selecting a method based only on theoretical intuition.

The project requires at least three candidates to be implemented and empirically evaluated. 

### 1. Sampling-Based Consistency

#### Concept

Generate multiple responses to the same question and measure how strongly they agree.

```mermaid
flowchart TD
    Q[Question] --> S1[Sample 1]
    Q --> S2[Sample 2]
    Q --> S3[Sample 3]
    Q --> S4[...]
    
    S1 --> A[Agreement measurement]
    S2 --> A
    S3 --> A
    S4 --> A
    
    A --> N[Non-conformity score]
```

The proposal allows several possible agreement mechanisms:

* String overlap.
* Embedding similarity.
* Semantic equivalence.

The comparison mechanism itself is part of the research question. 

#### Research question

Does repeated agreement reliably distinguish correct answers from incorrect but consistently generated answers?

### 2. Token Log-Probability

#### Concept

Use the model's token-level probability information as a confidence-related signal.

#### Risk

The project specifically requires testing whether this signal is reliable for the selected model and target domain because models can exhibit systematic overconfidence. 

#### Research question

Can token-level probability information produce a useful **answer-level** non-conformity score?

### 3. Sampling Entropy

#### Concept

Generate repeated responses and measure the diversity of those outputs using entropy.

Higher diversity implies greater uncertainty/non-conformity.

#### Important limitation

The proposal specifically notes that this can collapse toward zero for deterministic instruction-tuned models.

Therefore, S1 must empirically determine whether this occurs with the selected local model. 

### 4. Embedding Distance from Calibration Centroid

#### Concept

Represent outputs as embeddings and measure their distance from the centroid of correct calibration answers.

```mermaid
flowchart TD
    C[Correct calibration answers] --> E[Embeddings]
    E --> CT[Centroid]
    
    N[New answer embedding] --> D[Distance from Centroid]
    CT --> D
    
    D --> NC[Non-conformity score]
```

The proposal states that outputs semantically distant from the known-good distribution should receive higher scores. 

### 5. Hybrid / Composite Scoring

#### Concept

Combine multiple signals:

```mermaid
flowchart TD
    C[Consistency] --> W[Weighted combination]
    L[Log probability] --> W
    E[Embedding distance] --> W
    
    W --> F[Final score]
```

The weighting must itself be justified experimentally.

The project specifically requires determining whether combining signals improves separation over individual methods.
