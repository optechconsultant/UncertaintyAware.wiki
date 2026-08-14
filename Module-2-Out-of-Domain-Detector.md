# Module 2 — Out-of-Domain Detector

## Overview

The **Out-of-Domain (OOD) Detector** determines whether an incoming query belongs to the known domain.

It uses the **domain centroid** and **OOD threshold** provided by Module 1. The incoming query is converted into embeddings, represented as a single query vector, and compared with the domain centroid using **cosine distance**.

A **lower cosine distance** means the query is closer to the known domain, while a **higher cosine distance** indicates that the query is farther from the known domain.

---

## Inputs

The OOD Detector receives three inputs:

| Input           | Source         | Description                                                         |
| --------------- | -------------- | ------------------------------------------------------------------- |
| `Query`         | Runtime / User | The incoming query                                                  |
| `Centroid`      | Module 1       | Represents the center of the known domain                           |
| `OOD Threshold` | Module 1       | Threshold used to determine whether the query is outside the domain |

---

## How It Works

The detection process is straightforward:

```mermaid
flowchart TD

    M1[Module 1] --> C[Domain Centroid]
    M1 --> T[OOD Threshold]

    Q[Incoming Query] --> CH[Query Chunking]
    CH --> E[Generate Embeddings]
    E --> R[Query Representation]

    R --> D[Calculate Cosine Distance]
    C --> D

    D --> DEC{Distance > OOD Threshold?}

    T --> DEC

    DEC -->|Yes| OOD[OUT OF DOMAIN]
    DEC -->|No| ID[IN DOMAIN]
```

---

## Query Representation

The incoming query is divided into smaller chunks.

Each chunk is converted into an embedding using the configured embedding model.

The chunk embeddings are then aggregated to obtain a single **query representation**.

```text
Query
  ↓
Query Chunks
  ↓
Chunk Embeddings
  ↓
Query Representation
```

The current design represents the query using the mean of the chunk embeddings.

---

## Cosine Distance

The detector compares the query representation with the domain centroid.

The calculation consists of:

1. Dot product between the centroid and query representation.
2. Magnitude of the query representation.
3. Magnitude of the centroid.
4. Cosine similarity.
5. Cosine distance.

The cosine similarity is:

[
\text{CosineSimilarity}
=======================

\frac{C \cdot Q}
{|C| \times |Q|}
]

where:

* `C` = Domain Centroid
* `Q` = Query Representation

The cosine distance is:

[
\text{CosineDistance}
=====================

1-\text{CosineSimilarity}
]

---

## Decision

The calculated cosine distance is compared with the **OOD Threshold**.

```mermaid
flowchart LR

    D[Cosine Distance] --> C{Compare with<br/>OOD Threshold}

    C -->|Distance > Threshold| OOD[OUT OF DOMAIN]
    C -->|Distance ≤ Threshold| ID[IN DOMAIN]
```

The decision rule is:

```text
Cosine Distance > OOD Threshold
        ↓
   Out of Domain
```

```text
Cosine Distance ≤ OOD Threshold
        ↓
      In Domain
```

---

## Output

The detector returns the classification result of the incoming query.

Possible results:

* `OutOfDomain`
* `Accept`

The detector can also return the calculated cosine distance and the OOD threshold.

### Example — Out of Domain

```json
{
  "cosine_distance": 0.85,
  "ood_threshold": 0.70,
  "result": "OutOfDomain"
}
```

### Example — In Domain

```json
{
  "cosine_distance": 0.45,
  "ood_threshold": 0.70,
  "result": "Accept"
}
```

---

## Key Rule

The OOD Detector follows one simple rule:

```text
                 Cosine Distance
                        │
                        ▼
              Compare with Threshold
                   /          \
                  /            \
                 ▼              ▼
        Distance > Threshold   Distance ≤ Threshold
                 │              │
                 ▼              ▼
         OUT OF DOMAIN       IN DOMAIN
```

This allows Module 2 to identify queries that are semantically far from the known domain and classify them as **Out of Domain**.
