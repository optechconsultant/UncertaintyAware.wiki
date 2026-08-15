**Goal:** Determine whether an incoming user query belongs to the domain on which the system was calibrated.<br>
**How OOD Detector works:**
<br>1. The OOD Inputs consist of the incoming user query, the current centroid, and the current OOD threshold. <br>
    2. The system calculates the distance between the query and the current centroid. <br>
    3. The calculated distance is evaluated against the OOD detection condition. <br>
    4. Based on the condition, the system determines the OOD status of the query. <br>
    5. The query is classified as either IN-DOMAIN or OUT-OF-DOMAIN. <br>

## High-Level OOD Detector :

``` mermaid
flowchart TD
    A["OOD Inputs:<br/>Query + Current Centroid + Current OOD Threshold"]
    B["Calculate the Distance Between<br/>the Query and the Centroid"]
    C{"Condition"}
    D["OOD Status"]
    E["IN-DOMAIN"]
    F["OUT-OF-DOMAIN"]

    A --> B
    B --> C
    C --> D
    D --> E
    D --> F
```
### Detailed OOD Distance Calculation

The detailed OOD distance calculation explains how the system converts an incoming user query into a numerical distance that can be used for OOD detection.

1. The system first receives the user query and splits it into smaller chunks.
2. An embedding is generated for each chunk, converting the textual information into numerical vectors.
3. The chunk embeddings are combined to generate a single query embedding representing the overall query.
4. The system then uses the query embedding and the current centroid as the two vectors for calculating the distance.
5. It calculates the dot product, query magnitude, and centroid magnitude and uses these values to calculate cosine similarity.
6. Finally, the cosine similarity is converted into cosine distance using 1 − cosine similarity. This distance is passed to the high-level OOD detector for determining whether the query is in-domain or out-of-domain.


```mermaid
   flowchart TD
    A["User Query"]
    B["Split Query into Chunks"]
    C["Generate Embedding for Each Chunk"]
    D["Combine Chunk Embeddings<br/>to Generate Query Embedding"]
    E["Use the Query Embedding and<br/>Current Centroid for Distance Calculation"]
    F["Calculate Dot Product"]
    G["Calculate Query Magnitude"]
    H["Calculate Centroid Magnitude"]
    I["Calculate Cosine Similarity"]
    J["Calculate Cosine Distance<br/>1 - Cosine Similarity"]
    K["Distance"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    E --> G
    E --> H
    F --> I
    G --> I
    H --> I
    I --> J
    J --> K
```

**High-Level OOD Threshold and Centroid Update** 
<br>
     This below flowchart describes how the system continuously updates the OOD threshold and centroid using information collected from in-domain queries. For each in-domain query, both the cosine distance and the query embedding are stored. Once 500 in-domain queries have been collected, the stored values are used to calculate a new OOD threshold and a new centroid.<br>



