```mermaid
flowchart TD
    A[Flagger.py] --> B[Out Of Domain Detector]
    A --> C[Hard Threshold Policy]
    A --> D[Confidence Band Policy]
```
1. Out Of Domain Detector :
	Used to Detect if the input query belongs to the same domain of the middle-ware trained or not
2. Hard Threshold Policy:
	1. Used when the user wants only 1 outcome as either pass or Flag
	2. If this policy is executed then the below given Confidence Band Policy is not used.(To reduce the time complexity of the overall program)
3. Confidence Band Policy:
    1.	Used when the user want the outcome as either Pass ,Flag or review
    2.	if the Confidence Band Policy is used the Hard Threshold Policy will not be used
```mermaid
flowchart TD
    A[drift_detector.py] --> B[KS test<br/>implementation]
    A --> C[ACI recalibration<br/>loop]
    A --> D[Rolling window<br/>state management]
```
1. Rolling window policy:
	Maintains a deque of last N flag outcomes. If recent flag rate > limit returns FLAGGED_DRIFT even for a query that would individually pass
2. ACI recalibrator:
	The threshold need to adapt with the difficulty of the query so using the alpha we will change the threshold
3. KS Drift Detector:
