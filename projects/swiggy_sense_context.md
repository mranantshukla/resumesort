# Swiggy Sense (Open Project 2026): interview context

Status: Resume wording is FIXED (user decision). This file is the source of truth for defending each line. Sources: case brief (uploaded PDF, "Open Project 2026: Reimagining the Mobile Experience: Leveraging Generative AI for Intelligent, Frictionless Product Innovation," Society of Business with Doraemon Den) and the submission repo https://github.com/mranantshukla/swiggy-sense-op26 (single commit "Swiggy Sense - Open Project 2026 submission").

## 1. Resume lines as printed

- "Designed Swiggy Sense, a GenAI food agent to tackle decision fatigue that traditional recommenders can't solve"
- "Built an 8-stage agent pipeline (perceive, plan, guardrail, act, learn), cutting user decision time down to 30 sec"
- "Modeled a tiered revenue case (Rs. 746 cr to 2,385 cr) with 6 risk mitigations, projecting a 7.6x ROI at scale"

## 2. The case brief (verified from the PDF)

- Brief: reimagine **your favourite mobile app** with GenAI. The brief does NOT name Swiggy. The choice was ours.
- Business goal: increase revenue or reduce operational costs, measurably.
- Only GenAI capabilities (LLMs, multimodal AI, agents, generation workflows). Not predictive AI or traditional ML.
- Deliverables: (1) 6-slide strategy deck (problem and impact, why GenAI, user segments and solution, solution deep dive, success metrics, pitfalls and workarounds); (2) a published prototype URL (Lovable, Bolt, Netlify, Replit, Vercel, Emergent, or similar).
- Judging: problem clarity and depth, GenAI suitability, solution quality, uniqueness, business impact, deck flow, exhaustiveness, prototype functionality, prototype visual appeal.
- Timeline: case release 25 May; submission form 4 June; final deadline 7 June EOD.

## 3. What the repo contains (verified)

- `STRATEGY.md`: executive summary.
- `strategy/01` to `09`: nine phases. App selection (20 apps scored, top 5, Swiggy the winner), user research (segments, journey, pain trees, JTBD, personas), product vision ("Swiggy Sense"), business case (3 scenarios), architecture, risks, deck content, prototype spec, judge critique.
- `deck/deck.html`, `deck.pdf`, `deck.pptx`: the 6-slide deck.
- `prototype/index.html`: the working prototype (single HTML file, React and Tailwind from CDNs).
- `prompts/`: copy-paste prompts for Lovable, Bolt, and v0/Replit/Cursor.
- Live links in the README on GitHub Pages (prototype, landing page, deck).

## 4. Verifying each number in the resume

| Resume claim | What the repo actually says | Defense |
|---|---|---|
| "8-stage agent pipeline" | Architecture doc (phase 5) lists **nine** steps: 1 PERCEIVE, 2 INTENT, 3 RETRIEVE, 4 MEMORY, 5 PLAN, 6 GUARDRAIL, 7 PRESENT, 8 ACT, 9 LEARN. | **Mismatch.** Resume says 8. Interviewer may count. Answer: "The design has nine steps; I'd name them all: perceive, intent, retrieve, memory, plan, guardrail, present, act, learn." Do not claim eight. |
| "cutting decision time to 30 sec" | "8 min to 30 sec (-94%)" is in the business case as an **assumption and target**. The prototype is a clickable demo with scripted flows, not a user test. | **Not measured.** Say "target," and say the 8-minute baseline is also an assumption. |
| "tiered revenue case (Rs. 746 cr to 2,385 cr)" | Revenue scenarios: Conservative ₹746 cr, Base ₹1,502 cr, Aggressive ₹2,385 cr (per year). These are **scenarios**, not tiers of users or a growth path. | Say "conservative and aggressive scenarios around a base case." |
| "7.6x ROI" | Gross annual impact ₹1,642 cr (revenue ₹1,502 cr + savings ₹140 cr) divided by run-cost ₹215 cr = **7.6x**. Net annual impact = ₹1,427 cr (gross minus run-cost). | Ratio is **gross impact / run-cost**. Net is ₹1,427 cr, not 7.6x of anything. The strategy doc writes "NET ... (ROI ≈ 7.6×)," which is ambiguous; define it precisely in the interview. |
| "6 risk mitigations" | Risk register has **10 risks**, each with a mitigation (phase 6). Deck slide 6 shows a Risk to Mitigation matrix with the main ones (hallucination, privacy, trust, latency, cost). | Say "ten in the register, five or six highlighted on the slide." |

## 5. Assumptions behind the business case (phase 4), in case they're asked

- Base case lift: frequency +12% x AOV +9% x MTU +6% = +29.4% GOV (about ₹6,829 cr incremental). Multiplicative levers, each tied to a mechanism.
- Scenarios: Conservative +14.6% to Aggressive +46.7% GOV (as stated in the critique file).
- Platform take rate: 22% of incremental GOV becomes revenue (₹1,502 cr base).
- Operational savings: ₹140 cr. Run-cost: ₹215 cr/yr (about ₹2.5 per interaction with tiered routing: a cheap model for about 80% of calls, caching, capped interactions per order).
- Baseline figures (for example 15.9M users, 100M nightly "what should I eat" questions, 8 minutes per order decision) are illustrative assumptions, not audited data. The strategy doc says so.

## 6. Defense per resume line

1. **"Designed Swiggy Sense, a GenAI food agent..."**
   - Say: I chose Swiggy from about 20 apps, scored on originality, business impact, and judge appeal. The problem is decision fatigue: 20,000 options and a search bar. Recommenders rank options, but they can't take a constraint like "high-protein, under ₹300, in 25 minutes" and produce a plan, so I designed a generative agent.
   - Risk: "Why Swiggy? Isn't it a competitor?" Answer: the brief asked for our favourite app. The problem is category-wide.
2. **"Built an 8-stage agent pipeline..."**
   - Say: nine steps in the design (name them). Guardrail (grounding of items and prices against the catalogue, budget, allergens) and Learn (writing outcomes to a Food Memory) are the two I'd defend most.
   - Risk: "Which stage had the most failures?" Not tested. Say so.
3. **"Modeled a tiered revenue case..."**
   - Say: a three-scenario model with stated assumptions; the 7.6x is gross impact over run-cost; net is ₹1,427 cr. All figures are illustrative.
4. **"6 risk mitigations"**
   - Say: ten risks in the register; name hallucination, privacy, trust (tiered autonomy and preview-first), latency (fast path), and cost (tiered routing).

## 7. Known weaknesses to own (from the repo's own critique, phase 9)

- Figures are assumptions, not data. The business case is a model to show method, not a forecast.
- No user testing. The 30-second target has no measurement behind it.
- Competitor overlap: Swiggy and Zomato already run AI features; the answer is to say what you would test, not to claim the feature is new.
- Prototype is scripted demo, with mock data and flows. Be clear about that if asked whether it "works."

## 8. Corrections made to the prep notes in this update

| File | Was | Now |
|---|---|---|
| `Interview_Guide/04_resume_defense.md`, Swiggy framing | "The brief used Swiggy as the case" | Brief asked for your favourite app; you chose Swiggy after scoring about 20 apps |
| `Interview_Guide/04_resume_defense.md`, "Why Swiggy?" | "The case brief named them" | You chose it |
| `Interview_Guide/04_resume_defense.md`, "How did you measure 30 seconds?" | "[Prototype test with N users...]" | It isn't measured; it's a target from the model |
| `Interview_Guide/04_resume_defense.md`, "What are the 6 risks?" | Six risks listed | Register has ten; deck highlights five or six |
| `projects/plan.md`, Swiggy Sense bullets | "8-stage pipeline" with no caveat | Architecture doc has nine steps; 30 seconds is a target |

## 9. Open items (parked for later; do not ask until the user is ready)

- Did the user build the prototype alone (with AI tools) or with teammates? The repo has one commit and prompts for Lovable, Bolt, and v0. Confirm who did what.
- Whether the prototype was ever tested with users. If not, keep the "target" framing.
- Which AI tools were used to generate the prototype (for honesty in the interview).
- Which numbers you would defend if the interviewer asks for the source of 15.9M users and ₹2.5 per interaction. These are assumptions in the model.
- Confirm the final submission date and whether the deck PDF was the version submitted.
