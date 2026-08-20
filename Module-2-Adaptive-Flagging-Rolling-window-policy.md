Rolling Window Policy:


```mermaid
flowchart TD
    A[Load 500 Known Validation Outcomes]
    --> B[Store Outcomes in Baseline Deque]
    --> C[Receive New Query Outcome]
    --> D{100 Reached?}

    D -->|NO| E[Add Outcome to 100-Outcome Deque]

    D -->|YES| F[Calculate Live Flag Rate<br/>live_flag_rate = flags / 100]
    --> G[Calculate Drift Limit<br/>DL = Flags in Current 500 Outcomes / 500]
    --> H{Condition:<br/>live_flag_rate is greater than baseline_flag_rate × 2.0?}

    H -->|YES| I[Drift Alert]
    H -->|NO| J[Update Base Queue<br/>and Current Queue]
```
