Confidence-Band-Policy:
1.	Default Band-width : It will be given by the user
2.	Compare the Non-confirmity-Score with the Conformal_Threshold
If  non-conformity-Score < (Conformal_Threshold  - Band-width):
	
	Return PASS
			Else if  (Conformal_Threshold  - Band-width)<Score < (Conformal_Threshold  + Band-width):
				Return REVIEW
			Else:
				Return FLAG

``` mermaid
   flowchart TD
    A["Non-conformity Score"] --> D["Compare Score with Conformal Threshold q̂"]
    B["Conformal Threshold q̂"] --> D
    C["Band-width"] --> D

    D --> E{"Score < q̂ − Band-width?"}

    E -->|YES| F["PASS"]
    E -->|NO| G{"Score ≤ q̂ + Band-width?"}

    G -->|YES| H["REVIEW"]
    G -->|NO| I["FLAG"]
```

