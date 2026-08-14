Hard Threshold Policy:
1.	This will be used if the user want to know only two outcomes pass or flag based on the answer
2.	Compares Calibrated score against q̂ (Conformal Threshold)
3.	 non-confimity-Score( particular query sent by the user)
        if  non-confimity-Score < q̂:
	        return pass
        else:
	        return flag

