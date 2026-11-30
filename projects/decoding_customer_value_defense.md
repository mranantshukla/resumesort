# Decoding Customer Value: problem, approach, and defense (interview script)

Sources: the repo https://github.com/mranantshukla/DecodingCustomerValue (README, docs/INTERVIEWER_WALKTHROUGH.md, docs/LIMITATIONS_AND_ETHICS.md, src/business_logic/loyalty_framework.py, src/business_logic/segmentation.py) and the dataset `data/raw/Dataset.csv`. The original competition brief is NOT in the repo; the problem statement below is the repo's framing. Check it against the club's brief before the interview.

## 1. The problem statement (as framed in the repo)

- A D2C fashion brand needs to know:
  1. who its most valuable customers are,
  2. who is loyal versus merely discount-dependent,
  3. how to cut promotional reliance without cutting sales.
- The data has **no timestamps, no churn label, and no loyalty score**. Loyalty, value, and retention have to be engineered and defended, not assumed.
- Dataset: one row per customer, 3,900 customers, 18 columns (demographics, category, purchase amount, discount and promo flags, subscription, satisfaction rating, previous purchases, payment method, purchase frequency).

## 2. My approach

1. **Clean and validate:** severity-tagged data-quality checks, category-median imputation, winsorisation. Detected the structural quirks: discount and promo are nearly the same flag, and subscription and gender are confounded with discounting.
2. **Engineer 21 features** in five families (loyalty, promotion, value, behavioural, geography). Each has a formula, a rationale, and a `proxy_quality` tag, so the glossary says how much to trust each one.
3. **Two competing loyalty definitions:**
   - Definition A (volume-led): counts purchases; weakness: a customer who only buys on discount looks "loyal."
   - Definition B (margin-aware): rewards frequent, full-price, satisfied buying; weakness: more assumed weights.
4. **Choose the winner on five criteria**, each scored 0 to 1: revenue alignment, margin alignment, separation between groups, robustness (±20% weight perturbation, measured by overlap of the top quintile), and explainability. Validation target is an **economic value proxy with no loyalty term**, so the score is not graded against itself. Definition B won (0.69 vs 0.65 weighted).
5. **Segment** into mutually exclusive business personas (rules), with KMeans as an unsupervised overlay used only to check the rules, not to predict.
6. **SQL analytics layer:** 19 documented views on SQLite and PostgreSQL, with one semantic layer (`v_metrics_base`) so every headline number matches across dashboard, executive summary, and ad-hoc queries.
7. **Diagnostics:** bootstrap confidence intervals on headline numbers, and a sensitivity table on the two main assumptions.
8. **Recommendations:** a promotional sunset plan that sequences discount-dependent customers last, an ideal customer profile that excludes gender by design, a growth plan, and a risk analysis.

## 3. Headline numbers (from the repo; recheck by re-running the pipeline)

- Top 20% of customers: about 59.5% of projected CLV, 95% CI roughly 58.4% to 60.6%. The CI is narrow, but CLV is a proxy.
- 43% of customers discounted. About 39% of value is discount-attached.
- 233 "At-Risk Premium" customers: high value, not satisfied.
- About 230 discount-dependent high-value customers, roughly $2.1M CLV.
- Sensitivity: ±20% change in tenure moves total CLV about ±14%. ±20% change in margin moves it about ±1.4%. **Tenure is the riskiest assumption.**

## 4. Defense: threatening questions and answers

**Q1. How did you define churn? There's no churn label.**
A: I didn't measure churn. The data has no dates, so there's no way to observe a customer going quiet. Loyalty is a behavioural composite, and any churn figure is a proxy. If the data had timestamps, the first thing I'd build is cohort retention and a real churn window.

**Q2. How do you know your loyalty score is good?**
A: I didn't grade it against CLV, because CLV already includes loyalty, which would make the test circular. I graded it against an economic value proxy with no loyalty term. I also checked stability: if small weight changes flip the top group, the score is fragile.

**Q3. Aren't subscribers just discount-dependent?**
A: In this dataset, every subscriber is discounted, and no female customer is discounted. That's a data artefact, not a finding about customers. I flag it everywhere and don't make causal claims about discounting.

**Q4. Is the "top 20% hold 60%" claim real?**
A: The bootstrap interval is tight, roughly 58% to 61%. But the input is a proxy, and the tenure assumption moves total value by about 14%. So I'd quote the share, not the dollar amount, and say the dollars depend on the tenure assumption.

**Q5. Why not a predictive model?**
A: No labels. A churn or propensity model needs a target, and inventing one would fake precision. KMeans is only used to check the rule-based personas.

**Q6. Why two loyalty definitions?**
A: A single loyalty score is an opinion. Two definitions scored on the same criteria is a decision, and the winner's reasons are written down.

**Q7. Your riskiest assumption?**
A: The tenure multiplier. Under ±20% it moves CLV about ±14%. It's the first thing to validate with real transaction history.

**Q8. Is 3,900 customers enough?**
A: For ranking and direction, yes. For persona-level numbers, the intervals are wider, and I report them as wider. I wouldn't use this to size a precise budget.

**Q9. Does the sunset plan hurt loyal customers or the price-sensitive ones?**
A: It's sequenced and reversible: loyal, full-price customers are untouched, and price-sensitive customers keep the promotion while the plan runs. Retention is a guardrail. The churn exposure in the simulator is an assumption the user sets, not something the data measured.

**Q10. Are you targeting protected groups?**
A: No. The ideal customer profile excludes gender by design. Gender also appears in the confound analysis, not as a targeting variable.

**Q11. Why does discount look the same as promo?**
A: They're nearly collinear in this data, so I can't separate their effects. I flag it and avoid claiming either one alone drives behaviour.

**Q12. Would this scale?**
A: The semantic layer and indexes are set up, and the switch from SQLite to PostgreSQL is one environment variable. The data size (3,900 rows) doesn't need a warehouse, and I'd say so.

**Q13. Why KMeans if you said no ML?**
A: KMeans is unsupervised and only used to check the personas, not to predict anyone's behaviour.

**Q14. What would you do with real data?**
A: Build real cohort retention curves, measure churn over fixed windows, estimate tenure from transactions instead of assuming it, and run a holdout test on the sunset plan.

**Q15. What did you personally build, and what did the club or others do?**
A: [To confirm before the interview: which parts you wrote, and whether any were shared with a team. The repo has one commit, so git can't show authorship.]

**Q16. Where did the dataset come from?**
A: [To confirm before the interview: a real brand's data shared with the club, a case dataset, or a public dataset. This decides how the resume line "for a D2C brand's 3,900 customers" is described.]

**Q17. Did you use Power BI yourself?**
A: [To confirm. The repo includes PBIP files and a page guide. Say which parts you built.]

**Q18. Test count?**
A: The walkthrough and badge say 42 tests. The README structure section says 28. Use 42 only after checking the test run.

## 5. Things not to say

- Don't say you measured churn.
- Don't quote the dollar CLV without the tenure caveat.
- Don't call the sunset plan "validated" in a causal sense. It's a recommendation to test.
- Don't say the brief named a brand, unless the club brief says so.
- Don't call the proxy "revenue" or "profit."

## 6. Open items (parked)

- Confirm the original club brief text against the framing in section 1.
- Dataset source (Q16).
- Your personal contribution (Q15) and Power BI role (Q17).
- Test count (Q18).
- Whether this project is the "Top 3, Bring Your Own Projects 2026" entry on the resume.
