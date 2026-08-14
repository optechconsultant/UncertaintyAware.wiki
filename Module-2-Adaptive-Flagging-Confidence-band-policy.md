Confidence-Band-Policy:
1.	Default Band-width : It will be given by the user
2.	Compare the Non-confirmity-Score with the Conformal_Threshold
If  non-conformity-Score < (Conformal_Threshold  - Band-width):
	
	Return PASS
			Else if  (Conformal_Threshold  - Band-width)<Score < (Conformal_Threshold  - Band-width):
				Return REVIEW
			Else:
				Return FLAG

