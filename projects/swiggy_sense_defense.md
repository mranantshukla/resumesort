# Swiggy Sense: problem, approach, and defense (interview script)

Source: Open Project 2026 case brief (uploaded PDF) and submission repo https://github.com/mranantshukla/swiggy-sense-op26. Figures are the submission's illustrative assumptions unless stated.

## 1. The problem statement (what the case asked)

- Brief: "Reimagine your favourite mobile app using Generative AI." Make it more intelligent, personalised, and effortless.
- Business goal: measurable impact through **increased revenue** or **reduced operational cost**.
- Constraints: GenAI only (LLMs, multimodal AI, agents, generation workflows). No predictive AI or traditional ML.
- Deliverables: a 6-slide strategy deck (problem and impact; why GenAI; users and solution; deep dive; success metrics; pitfalls and workarounds) and a published prototype URL.
- Judging: problem clarity and depth, GenAI suitability, quality of solution, uniqueness, business impact, deck flow, exhaustiveness, prototype function and visual appeal.

## 2. My problem framing

- **App chosen:** Swiggy, from about 20 apps scored on originality, business impact, and judge appeal. The brief did not name Swiggy.
- **Problem:** the *first-mile decision*. Swiggy automated delivery, but the choice of what to eat is still manual. About 100M users a night face 20,000 options and a search bar.
- **Root pain (from user research):** "Eating well, every day, is exhausting cognitive labour."
- **Consequences:** abandoned sessions, lower order frequency, smaller baskets, group-order friction, and health-focused users who stop ordering.
- **Why GenAI, not recommenders:** a recommender can only re-rank the existing catalogue. It can't take a constraint like "high-protein, under ₹300, in 25 minutes," generate a plan, and act on it. That needs generation and agency.

## 3. The approach (the nine phases)

1. App selection: 20 apps scored, top 5, Swiggy chosen.
2. User research: segments (daily decider, household CEO, group organiser, power user, health-driven), journey and emotion curve, pain tree, JTBD, personas.
3. Product vision: 30 ideas narrowed to five "superpowers" on one core: Food Memory and Context Fusion.
4. Business case: three scenarios, KPI tree, cost to serve.
5. Architecture: nine-step agent pipeline with guardrails.
6. Risks: a ten-item register, each with a mitigation.
7. Deck content.
8. Prototype specification.
9. Judge critique and fixes.

## 4. The solution: Swiggy Sense

- One-liner: "Stop choosing. Start eating."
- Five superpowers:
  1. **Sense Home:** one generated "plate of the moment" plus two alternatives, each with a one-line reason.
  2. **Cravings camera and voice:** express intent by photo, fridge scan, or voice.
  3. **Meal Missions:** a multi-day goal (for example, "hit protein this week, ₹2,000 budget"), planned and ordered across the week.
  4. **One-Tap Table:** group ordering with a negotiated single order and automatic bill split.
  5. **Auto-Pilot Pantry:** household restocking within budget guardrails.
- Moat: **Food Memory** (taste, health, household, rotation) plus **Context Fusion** (time, weather, calendar, location).
- Design rule: "magic with a seatbelt": grounding, preview before action, guardrails, and one-tap undo.

## 5. Architecture (nine steps, as written in the design doc)

1. PERCEIVE: voice to text; fuse context.
2. INTENT: structured goal (for example, comfort food, budget ≤ ₹300, solo, fast).
3. RETRIEVE: candidate dishes (vector search), live offers, delivery times.
4. MEMORY: loves, hates, rotation, allergies.
5. PLAN: generate a primary plate plus alternatives; assemble the cart; pick an offer and slot.
6. GUARDRAIL: verify items and prices against the live catalogue; within budget; no allergens.
7. PRESENT: plate, one-line reason, two alternatives (preview).
8. ACT: user approves, or auto-places if autonomy is granted.
9. LEARN: write the outcome to Food Memory.

**Note:** the resume says "8-stage." The design doc has nine. Say nine if asked.

## 6. Business case (illustrative, assumption-driven)

- Lift levers (multiplicative): frequency +12%, AOV +9%, monthly users +6%. Combined **+29.4% GOV**, about ₹6,829 cr a year.
- Platform take rate 22% of incremental GOV: ₹1,502 cr revenue.
- Operational savings: ₹140 cr.
- Run-cost: ₹215 cr a year (about ₹2.5 per interaction, with tiered routing, caching, and capped interactions).
- **Gross impact ₹1,642 cr ÷ run-cost ₹215 cr = 7.6x.** Net impact = ₹1,427 cr a year.
- Scenarios (revenue): conservative ₹746 cr, base ₹1,502 cr, aggressive ₹2,385 cr.
- Decision time: about 8 minutes today (assumption) to about 30 seconds (target), a 94% reduction. Not measured.

## 7. Defense: threatening questions and answers

**Q1. Isn't this just a recommender with a chatbot?**
A: No. A recommender ranks what exists. Sense generates a plan under constraints, checks it against the live catalogue, and can act (place the order). But a good filter could be a strong baseline, so the claim needs an A/B test: Sense against the existing browse flow, measuring time to first order and conversion.

**Q2. Did you test this with users?**
A: No. The prototype is a scripted, clickable demo with mock flows. The 30-second number is a target, and I say so every time. The test I'd run: a usability study on Sense Home (time to decision, task success), then a controlled rollout measuring time to first order, conversion, repeat orders at 30 days, cancellations, and support contacts.

**Q3. Where do the numbers come from?**
A: Assumptions, and labelled that way in the business case. The biggest are the three lift levers (frequency, AOV, monthly users). The brief asked for assumptions to be stated, and the document does that. I can name the most sensitive one (frequency +12%) and say it needs a holdout to validate.

**Q4. What does 7.6x mean?**
A: Gross annual impact (₹1,642 cr) divided by run-cost (₹215 cr). It is not net profit. Net impact is ₹1,427 cr a year.

**Q5. Why ₹746 cr and ₹2,385 cr?**
A: Those are the conservative and aggressive revenue scenarios around a ₹1,502 cr base. They aren't tiers of users or a growth path.

**Q6. Is Swiggy already doing this?**
A: I haven't verified Swiggy's current feature set in depth, so I won't claim the idea is unique. The angle is the agent layer (generate, constrain, act) and the memory. If they already have parts of it, the next step is to measure what they have and where Sense adds to it.

**Q7. Will the model hallucinate prices or dishes?**
A: The guardrail step checks every item and price against the live catalogue before the user sees it. The design target is under 1% wrong facts. That's a target, not a measured rate.

**Q8. What about privacy, especially health data?**
A: Food Memory is consent-gated, viewable, editable, and deletable. Health use is limited to ordering within stated goals, not medical advice. The risk register covers this (risk 2 and risk 10).

**Q9. Who pays for the model at 100 million users?**
A: The run-cost is modelled at about ₹2.5 per interaction, using a cheaper model for most calls, caching, and capped interactions per order. This is an assumption; it would need a cost test on real traffic.

**Q10. What if the agent orders something the user doesn't want?**
A: Preview first. Nothing is ordered without approval until the user grants autonomy, and every order has undo. This is the autonomy ladder in the deck.

**Q11. Latency: will planning feel slow?**
A: The design uses a fast path for common requests, streaming output, and pre-computed meals. It's a design mitigation; latency has not been measured.

**Q12. Why does the brief ban predictive ML, and does your design use any?**
A: The core is generative and agentic. Food Memory is a structured store the agent reads, not a trained predictive model. Context Fusion uses signals like time and weather as inputs to the generator. If an interviewer asks whether any part is predictive, say which inputs are used and that the model that acts is generative.

**Q13. Why Swiggy and not Zomato?**
A: The brief asked for our favourite app. The problem (decision fatigue) is category-wide, so the same agent logic applies to Zomato. I'd test it there with their data.

**Q14. Is the prototype real?**
A: It's a working front end with scripted flows and mock data. It shows the experience and the trust layer. It isn't connected to Swiggy's ordering system.

**Q15. Did you build the prototype yourself?**
A: [To confirm before the interview: which parts you wrote, which came from AI tools, and whether teammates contributed.]

**Q16. Why copy Swiggy's look?**
A: The brief asked that the prototype look like the existing product. The Sense layer uses a distinct gradient so AI features stand out.

**Q17. Which risk worries you most?**
A: Wrong autonomous action and trust. If users don't trust the agent, autonomy never unlocks, so the preview and undo design is the centre of the product.

**Q18. What's your next step if this were real?**
A: Three steps: a usability study on Sense Home; an A/B test of the plate-of-the-moment against the current browse flow; a cost test of the model routing on real traffic. Gate each step on the metrics above.

**Q19. What did you learn?**
A: Framing a product problem as a decision problem, not a browse problem, and that a strong business case still needs its assumptions labelled and tested.

## 8. Things not to say

- Don't say "tested with users" or "30 seconds was achieved."
- Don't say "8-stage pipeline." Say nine steps.
- Don't call 7.6x the net return.
- Don't say the brief named Swiggy.
- Don't claim the prototype is connected to real orders.

## 9. Open items (parked)

- Confirm your role in the prototype build (Q15).
- Confirm whether any user feedback was collected at any point.
- Confirm which AI tools were used, if asked.
