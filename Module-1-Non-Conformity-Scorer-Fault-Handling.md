# Fault Handling

Fault handling is part of the S1 specification.

## Model crash

If the local model crashes:

```text
non_conformity = 1.0
is_correct = false
```

## Empty output

If the local model returns an empty output:

```text
non_conformity = 1.0
is_correct = false
```

The example must **not be removed from calibration**.

The proposal explicitly states that skipping these failures would remove worst-case errors from the calibration set and violate the intended exchangeability assumption. 

### Required behaviour

```mermaid
flowchart TD
    M[Model Failure] --> S[Score = 1.0]
    S --> W[Wrong]
    W --> R[Retain calibration example]
```
