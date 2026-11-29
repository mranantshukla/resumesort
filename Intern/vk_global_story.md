# VK Global Publications: Summer Intern (May to July 2025), full interview context

Status: Resume wording kept as-is for now (user decision). Use this file as the source of truth for the interview answer and any resume correction later.

## 1. Resume lines as submitted

- "Analyzed Amazon sales metrics via SQL, identifying impact segments & deploying strategies that increased sales by 18%"
- "Performed cohort analysis & A/B testing on marketing campaigns for sales forecasting, enabling data-driven budgeting"

## 2. What actually happened (user's account, in order)

1. **Context**: The company wanted to increase online sales through Amazon. The user joined as a newly recruited intern. The manager asked the user to research the problem and suggest inputs.
2. **Data request**: The user asked the manager for Amazon platform data and set up four funnel metrics:

| Stage | Metric | Formula | User's assessment |
|---|---|---|---|
| Attraction | Search CTR | Clicks / Impressions x 100 | LOW |
| Consideration | Click-to-cart rate | Add-to-carts / Clicks x 100 | LOW |
| Purchase | Cart-to-purchase rate | Purchases / Add-to-carts x 100 | GOOD |
| Post-purchase | Return rate | Returned units / Shipped units x 100 | Low, ideal |

3. **Diagnosis**: Walked the user journey. Two findings:
   - The product was not appearing near the top of search results.
   - The product listing was not presented well.
4. **Recommendation**: Change listing images, title, and description together. Informed by competitor analysis (for example, Oswal Books and others).
5. **Test**: Built a variant listing and ran it against the original.
   - Groups: about 10,000 users on the existing listing and about 10,000 on the variant.
   - Split: randomized, done through Amazon's portal by the company. The user did not have portal access and relied on the platform for randomization.
   - Duration: 7 days, just before peak season.
   - Overlap: a sharp rise in class 11 book sales coincided with the test. 10th-grade results and school admissions fall in that period, so demand spiked.
6. **Result**: Click-to-cart rate went from 8% to 9.5%.
   - Absolute: +1.5 percentage points.
   - Relative: about +18.7%. The resume's "18%" comes from this relative number, not from sales.
7. **Team**: The user and their manager ran the work. The project manager handled other metrics. The user is not claiming those.
8. **Sales**: The user did not have order or revenue data for each group. Other metrics were tracked by the team. The user believes sales should follow from the funnel but did not measure it.

## 3. Verified facts vs. open items

| Item | Status |
|---|---|
| 8% to 9.5% click-to-cart | Stated by user; match the primary metric |
| Relative lift about 18.7% | Calculated: 1.5 / 8 = 18.75% |
| About 10,000 per group | Stated; unclear whether this is users or clicks |
| Randomized, simultaneous | Stated as "supposed to be random"; not verified by user (no portal access) |
| 7-day duration | Stated |
| Seasonal class 11 spike during test | Stated; confounds sales, not necessarily the relative click-to-cart comparison |
| Sales lift | NOT measured by user; not claimed |
| Statistical significance | Not reported by user. Rough check (if 10K per arm are click counts): z approx 3.8, p < 0.001 |
| Cohort analysis | Not discussed by user. Unresolved. |
| "Marketing campaigns" wording | Does not match the listing test. Unresolved. |
| Other metrics tracked by PM | Unknown values. Not claimed. |

## 4. Recommended interview positioning (user's call, pending)

- Lead with the funnel diagnosis and the listing change. Name the primary metric clearly.
- Say sales were not measured by the user. Do not say "sales increased."
- Mention the class 11 seasonal spike proactively. Both groups ran at the same time, so the relative comparison should hold; do not credit the total sales rise to the listing.
- Say the randomization was done by the company's Amazon portal and the user did not verify it.
- Describe the team split honestly: user and manager ran it; PM tracked other metrics.

## 5. Draft 60-second answer

"As a new intern, my manager asked me to research why our Amazon sales were weak. I pulled the funnel metrics and found that search click-through and click-to-cart were weak, while cart-to-purchase and returns were fine. I saw the product wasn't ranking high and the listing wasn't presented well. I proposed updating the images, title, and description together, and looked at competitors like Oswal. We ran a 7-day test with about 10,000 users per group, randomized through Amazon's portal. The primary metric was click-to-cart, which went from 8% to 9.5%, about an 18.7% relative lift. A seasonal class 11 demand spike overlapped the test, so I wouldn't credit the overall sales rise to the listing. I didn't own the order data; my manager tracked it."

## 6. Open items to close before the interview (if the user can get them)

- Were the 10,000 per group clicks or users?
- Platform's reported significance for the 8% to 9.5% result.
- Exact dates of the test and the start of the class 11 spike.
- Whether the team's readout had sales numbers, and what they showed.
- Whether the cohort analysis was real work, and what it measured. If not, remove the bullet.

## 7. Resume wording options (for later, not applied)

- Bullet 1 (defensible): "Diagnosed Amazon listing funnel (search CTR, click-to-cart, returns) and proposed listing changes; variant lifted click-to-cart from 8% to 9.5% (+18.7% relative) in a 10K-vs-10K test."
- Bullet 2 (defensible): "Designed and ran a listing A/B test with a 10K-per-group split on product content." Drop the cohort claim unless it can be explained.
