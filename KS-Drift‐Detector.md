**What it detects:**<br>
Detects sudden shifts in the score distribution that gradual ACI adaptation may not handle quickly.

**How it works:**<br>

Store the first 500 calibration scores in a reference queue.
Collect the next 100 scores in a current queue.
Run the KS test between the current 100 and reference 500 scores.
If p-value less than 0.05, trigger a Drift Alert.
If no drift is detected, remove the oldest 100 scores from the reference queue and add the current 100 scores.

**Key point:**<br>
KS detects sudden distribution shifts, while ACI handles gradual drift.

```mermaid
   flowchart TD
    A[KS Drift Detector Starts]
    --> B[Store First 500 Calibration Scores<br/>in Reference Queue]
    --> C[Collect Next 100 Scores<br/>in Current Queue]
    --> D[Run KS Test<br/>Compare Current 100 Scores<br/>with Reference 500 Scores]
    --> E{p-value less than 0.05?}

    E -->|YES| F[Drift Alert]
    E -->|NO| G[Remove Oldest 100 Scores<br/>from Reference Queue]
    --> H[Add Current 100 Scores<br/>to Reference Queue]
```