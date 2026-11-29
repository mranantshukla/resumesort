# Appetizer: full interview context (Hostel Council, IIT Roorkee)

Status: Resume wording is FIXED (user decision: it cannot be changed). This file is for defending each line as printed.

## 1. Resume lines as printed

- "Built a FastAPI and SQL meal-tracking system with biometric verification for 8,000+ hostel residents"
- "Implemented meal opt-outs, automatic rebates and inter-messing through REST APIs across 15+ messes"
- "Automated monthly AI reports for every mess using Python jobs and OpenAI API to minimize manual reporting effort"

## 2. What the project is (user's account)

- Appetizer is a meal-tracking platform for hostel messes at IIT Roorkee. Students can opt out of meals and earn rebates for skipped meals. Supports inter-messing. Meals are verified with biometrics. Available on the Play Store (listing not yet verified; the one search result found was unofficial).
- **Built and deployed by MDG Space IIT Roorkee.** Hostel Council planned, managed, and ran it.
- The user was Overall Coordinator, Hostel Affairs Council, and was in charge of Appetizer.

## 3. The user's own contribution (confirmed by user, item by item)

| Work | Confirmed |
|---|---|
| Wrote requirements for rebate, opt-out, and inter-messing rules | Yes |
| Wrote SQL queries for meal counts, rebates, and reports | Yes (initially) |
| Wrote the Python script that generates monthly AI reports, automated | Yes |
| Set up OpenAI prompts and checked report output | Yes |
| Wrote or edited FastAPI backend code | NOT confirmed (not ticked) |
| Led testing by rolling out to one mess (Jawahar Bhawan) for 7 days | Yes (bug testing, not impact measurement) |
| Ran rollout with messes and students | Yes |
| Analyzed meal and rebate data to inform mess decisions | Yes |

## 4. Pilot and rollout facts

- Pilot: 7 days, Jawahar Bhawan mess. Purpose: bug testing only. No feature changes or measured impact expected from the pilot.
- After pilot: rolled out. New features introduced: inter-messing and monthly reports for mess managers.
- Monthly reports purpose: show mess managers where students are eating less and where food problems are, so messes can improve.

## 5. Impact story (verbal support only, NOT on the resume)

- Data used: student attendance and rebate data, plus daily food wastage data updated by messes.
- Loopholes found from the data, and actions taken:
  - Removed less-preferred items from the menu.
  - Made the serving spoon smaller to reduce wastage.
- Result (as stated by user): attendance improved in the problematic messes after revision. **No numbers yet.** Do not quote figures until confirmed.
- Caveat for interview: before-and-after comparison, not a controlled test. Other factors (exam schedules, menu seasons) could contribute. Suggest a comparison mess to confirm.

## 6. Reporting effort (supports the "minimize manual reporting effort" line)

- Before automation: about 18 hours per month, as the user wrote "2 + 8 + *". Breakdown of the 8 unspecified hours not confirmed. User considers this detail not important; be ready to explain it in one sentence if asked.
- After automation: about 40 minutes of review, suggested changes, and sharing. No need to compile the report manually.
- Scope: the mess-by-mess issue identification and complaint resolution still take time that depends on the number of problems. The report does not remove that work.
- Label the figures as estimates from memory.

## 7. Scale numbers (resume)

- 8,000+ residents: confirmed as TOTAL ENROLLED users (not active daily).
- 15+ messes: IIT Roorkee has 16 messes in total. Whether all 16 are live is NOT confirmed. User considers it not important. Defense if asked: the system covers the institute's messes; say the exact live count if known.

## 8. Defense per resume line

1. **"Built a FastAPI and SQL meal-tracking system..."**
   - Say: MDG Space built and deployed the platform. I was the product owner. I defined the requirements and wrote the SQL and reporting pipeline. I did not write the FastAPI backend.
   - Risk: "built" is the word they will press on. Answer it directly.
2. **"Implemented meal opt-outs, automatic rebates and inter-messing through REST APIs across 15+ messes"**
   - Say: I defined the rules and led the rollout. MDG implemented the APIs.
3. **"Automated monthly AI reports... to minimize manual reporting effort"**
   - Strongest line. Say: I wrote the script, the SQL, and the prompts, and I check the output. Reporting went from about 18 hours to about 40 minutes of review per month (estimate).
   - Be ready: the LLM writes narrative only; all figures come from SQL and Python. Confirm this is how the pipeline works.

## 9. Open items (optional)

- Play Store listing and screenshots (user has not provided the link or package ID).
- Attendance and wastage before and after numbers (for the verbal story).
- Breakdown of the 8 unspecified hours in the 18-hour figure.
- Exact count of live messes (15 or 16).
- Confirm that numbers come from SQL and Python, not from the LLM.
