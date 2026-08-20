Rolling Window Policy:
1.	A DeQueue of some N query outcomes.
2.	If the flag-rate of the Deques is greater then the limit :
Returns FLAG_DRIFT as an alert 
(Even if the outcome of the query is true/PASS)
3.	Flag-rate=no.of flags in the DeQueue/Total no of outcomes
4.	Maintain a counter: queries seen, flags seen
Every 100 queries:
        live_flag_rate = flags_seen / 100
        if live_flag_rate > baseline_flag_rate × 2.0:
            POST /api/state/drift with alert
        Reset counter to 0
5.	Initially I will be having 500 validation Questions whose outcome is already known .
6.	Using those 500 questions I will calculate the flag_rate using the formula: live_flag_rate = flags_seen / 500

