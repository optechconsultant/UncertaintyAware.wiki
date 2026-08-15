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
**FLOW:**
<br> 1.The system receives the OOD status from the OOD detection process.
<br> 2.If the query is OUT-OF-DOMAIN, its distance and query embedding are not stored, and the system continues inference.
<br> 3.If the query is IN-DOMAIN, its cosine distance and query embedding are stored, and the in-domain query counter is incremented.
<br> 4.The system checks whether 500 in-domain queries have been collected.
<br> 5.If fewer than 500 queries have been collected, inference continues using the current OOD threshold and current centroid.
<br> 6.Once 500 in-domain queries are collected, the stored distances and query embeddings are used to calculate the new OOD threshold and new centroid. The updated values are then used for subsequent inference. Reset System Check Counter to Zero.

```mermaid
   flowchart TD
    A["OOD Status"]
    B{"Is the Query IN-DOMAIN?"}
    C["Continue Inference"]
    D["Store Cosine Distance<br/>and Query Embedding"]
    E["Increment In-Domain Query Counter"]
    F{"500 In-Domain Queries Collected?"}
    G["Calculate New OOD Threshold<br/>and New Centroid"]
    H["Update OOD Threshold<br/>and Centroid"]
    I["Reset System Check Counter to Zero"]
    J["Reset Stored Distances<br/>and Query Embeddings"]
    K["Continue Inference Using<br/>Current Centroid and OOD Threshold"]

    A --> B
    B -->|No| C
    B -->|Yes| D
    D --> E
    E --> F
    F -->|No| K
    F -->|Yes| G
    G --> H
    H --> I
    I --> J
    J --> K
``` 

**Detailed OOD Threshold and Centroid Calculation.**
<br>1. Retrieve the 500 stored cosine distances.
<br>2. Sort the distances.
<br>3. Calculate the 95th percentile.
<br>4. Set that value as the new OOD threshold.
<br>5. Retrieve the 500 stored query embeddings.
<br>6. Calculate the mean of the query embeddings.
<br>7. Set that mean as the new centroid.
<br>8.Update the current threshold and centroid with new threshold and centroid. 

``` mermaid
flowchart TD
    A["500 In-Domain Queries Collected"]

    B["Retrieve Stored Cosine Distances"]
    C["Sort the 500 Cosine Distances"]
    D["Calculate 95th Percentile"]
    E["New OOD Threshold"]

    F["Retrieve Stored Query Embeddings"]
    G["Calculate Mean of 500 Query Embeddings"]
    H["New OOD Centroid"]

    I["Update OOD State"]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> I

    A --> F
    F --> G
    G --> H
    H --> I
```
