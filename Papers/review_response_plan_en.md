# Paper 171: Review Issues and What We Need to Do

## Reviewer 1 (Weak Accept)

**Issue 1: The diagnostic stations are almost idle (14–19% busy).**
So our routing rule has very little to improve.

What we will do:
- Make the stations busier by increasing test time and test demand, up to about 80% busy.
- Compare the routing rules at each level.
- Show from which load level our rule starts to help.

**Issue 2: No comparison with a rule that also uses reporting delay.**

What we will do:
- Add a new rule that picks the next test so that all results come back as early as possible. It considers both the queue and the reporting delay.
- Compare four rules: fixed order, our current rule, a simple weighted rule, and the new rule.

## Reviewer 2 (Weak Reject)

**Issue 1: Too many parameters are assumed.**

What we will do:
- Add a table that shows where each parameter comes from. Most come from the base paper's hospital data.
- Test how much the results change when our own assumptions change.

**Issue 2: The improvement is small, and total diagnostic time gets longer.**
Our rule reduces queueing, but patients get all their results later (+5%).

What we will do:
- Use the new rule from Reviewer 1, Issue 2, which aims for the earliest time all results are ready.
- Make that time the main result, not the queueing time.

**Issue 3: No link to the patient's experience.**

What we will do:
- Report length of stay, time until the doctor's decision, and the share of patients who wait too long.

**Issue 4: No real-world deployment.**

What we will do:
- Mention this as a limitation. A real deployment is not possible in this project.

## Future Work from the Paper

**1. Routing rules that use both workload and reporting delay.**
Same as Reviewer 1, Issue 2.

**2. Test under more conditions: arrival rate up and down, more and fewer doctors, more test capacity, longer tests, more test demand.**
- Add these options to the simulation and run the sweeps.
- Find where the bottleneck moves from doctors to test stations.

**3. Tune the routing rule and the SBP thresholds together.**
- Run the threshold search again for each new rule.

**4. Separate random-number streams.**
We found that with the same seed, the two models do not get the same patients: they differ from the 17th patient on (2281 vs 2198 patients in one week). The paper says they are the same, so this must be fixed.
- Generate each patient's details on arrival from separate random streams.
- Run all experiments again.

**5. Warm-up period.**
- Run two weeks and measure only the second week.

**6. Service-level limit (0.90).**
- Check results with 0.85 and 0.95. This needs no new runs; the saved grid-search results are enough.

**7. Extra tests ordered after a result (conditional tests), more triage levels, ward-bed limits.**
- Conditional tests: possible, optional.
- More triage levels and ward beds: too big for now; keep as future work.
