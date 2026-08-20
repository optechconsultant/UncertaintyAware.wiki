Rolling Window Policy:<br>
**What it detects:**
Detects a sustained increase in flagged outputs by comparing the current flag rate with the baseline flag rate maintained from recent outcomes.

**How it works:**

1. Initially, 500 validation outcomes with known results are stored in a baseline deque.
2. The flag rate of these 500 outcomes is calculated as the baseline flag rate.
3. New inference outcomes are then collected in a separate 100-outcome deque.
4. Until 100 outcomes are collected, no drift decision is made.
5. Once the 100-outcome deque is filled, the live flag rate is calculated:
     live_flag_rate = flags / 100
6. The live flag rate is compared against the drift limit:
      baseline_flag_rate × 2.0
7. If the live flag rate exceeds this limit, the system triggers FLAGGED_DRIFT.
8. If no drift is detected, the queues are updated continuously:
9. The oldest outcome is removed from the 100-outcome deque.
10. The new outcome is added to the 100-outcome deque.
11. The removed outcome is added to the 500-outcome baseline deque.
12. The oldest outcome is removed from the 500-outcome deque.
13. This keeps both windows rolling and allows the system to continuously monitor changes in flag behaviour.

<br>**Drift condition:**

   live_flag_rate > baseline_flag_rate × 2.0

Example:

If the 500-outcome baseline contains 50 flagged outcomes:

baseline_flag_rate = 50 / 500 = 10%

If the current 100-outcome window contains 25 flagged outcomes:

live_flag_rate = 25 / 100 = 25%

Since:

25% > 10% × 2 = 20%

the policy triggers FLAGGED_DRIFT.

Why it is useful:
It detects a systematic increase in flagged outputs across recent queries, even when individual query scores do not independently indicate a problem.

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
