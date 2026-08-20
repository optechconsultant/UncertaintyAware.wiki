**ACI Recalibrator:**

**What it detects:**<br>
Handles gradual within-domain drift by continuously adapting the calibration parameter α.

**How it works:**<br>

For each query without detected drift, calculate α and store it in an α queue.
Once 50 α values are collected, calculate their average.
Send the average α to threshold recalibration.
Reset the α queue to 0 and continue.

**Formula:**<br>
αₜ = αₜ₋₁ + γ(α − errₜ)

Key point:<br>
ACI adapts to gradual drift continuously, while drift alerts are handled separately.

```mermaid
   flowchart TD
    A[ACI Recalibrator Starts] --> B[Receive Query]
    B --> C{Drift Detected?}

    C -->|YES| D[Do Not Calculate Alpha]

    C -->|NO| E[Calculate Alpha]
    E --> F[Store Alpha in Alpha Queue]
    F --> G{50 Alpha Values Reached?}

    G -->|NO| B

    G -->|YES| H[Calculate Average Alpha]
    H --> I[Send Average Alpha to Threshold Recalibration]
    I --> J[Reset Alpha Queue to 0]
```

