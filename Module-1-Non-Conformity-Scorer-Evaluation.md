# Evaluation & Validation

S1 is a research module, so correctness of the implementation is not sufficient.

The scoring function must be empirically evaluated.

## 1. Candidate separation

Each candidate scorer must be evaluated on the calibration dataset.

The key question is:

> Does the scoring function assign systematically lower scores to correct answers and higher scores to incorrect answers?

The proposal requires separation results for each candidate and requires the selected function to achieve separation of at least `0.20` on at least one domain. 

---

## 2. Coverage

The calibrated system must be tested at:

```text
α = 0.10
```

The required unit test is that the coverage guarantee holds at this level. 

---

## 3. Fault penalisation

A simulated model crash must result in:

```text
score = 1.0
```

and must not be silently removed.

---

## 4. Candidate comparison

The final evaluation should document:

| Candidate            | Separation | Computational Cost | Failure Modes | Decision |
| -------------------- | ---------: | ------------------ | ------------- | -------- |
| Sampling consistency |        TBD | TBD                | TBD           | TBD      |
| Log probability      |        TBD | TBD                | TBD           | TBD      |
| Sampling entropy     |        TBD | TBD                | TBD           | TBD      |
| Embedding distance   |        TBD | TBD                | TBD           | TBD      |
| Hybrid               |        TBD | TBD                | TBD           | TBD      |

No candidate should be marked as the winner until experiments have been completed.
