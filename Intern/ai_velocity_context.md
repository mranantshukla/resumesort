# AI Velocity: Gen AI Intern (May to July 2026), interview context

Status: Resume wording is FIXED (user decision). This file is the source of truth for defending each line. Interview-prep priority is lower than VK Global and Appetizer. The JD does not ask for ML; the transferable point is "a model's offline score is not the user outcome."

## 1. Resume lines as printed

- "Fine-tuned 7B LLMs across all 3 post-training stages on the proprietary codebase to build a Next Edit Suggestion (NES) model for the in-house IDE, improving CCEval accuracy by 3.94% and internalizing org-specific code patterns"
- "Enabled the new NES task with a 5.21% gain on Zeta Eval while limiting CCEval accuracy regression to just 0.91%"

## 2. The problem (user's account)

- AI Velocity needed a **code-completion agent** that knows its own codebase. A general model does not know which files, functions, and classes matter inside one company's code.
- The team fine-tuned a model on the company's codebase so that autocomplete in the IDE uses organization context.
- Commercial logic (user's point): the same pipeline can be repeated for other companies. Take a company's codebase, fine-tune, and ship the same autocomplete product to it.

## 3. The three-stage training pipeline (user's account)

| Stage | What it does | Why it matters |
|---|---|---|
| 1. Continuous pre-training | Repo chunked into the format the agent expects; the model learns the codebase | The model "memorizes" the organization's code |
| 2. Supervised fine-tuning (SFT) | Teaches the output format: complete only the requested function; keep classes and structure intact; do not spill into code beyond the function | Output is usable as an autocomplete suggestion |
| 3. DPO (direct preference optimization) | Trained on preference pairs (good vs bad completions) from **live users of the product** at AI Velocity | Aligns the model with what developers accepted; both answers can be syntactically valid, one is preferred |

## 4. Numbers, as confirmed by the user

| Claim | Source stage | Baseline | Result | Type |
|---|---|---|---|---|
| CCEval +3.94% | SFT | 40% (user-stated) | 43.94% | **3.94 percentage points** (absolute). Relative gain = 3.94 / 40 = about 9.9% |
| +5.21% on Zeta Eval | DPO (per user) | Not stated | Not stated | **Open:** the resume says Zeta Eval; the user described DPO as the source. Confirm benchmark, baseline, and type |
| CCEval regression 0.91% | Not stated | Not stated | Not stated | **Open:** which stage, and percentage points or relative |

- Verbal fix for the interview: the resume says "by 3.94%," but the defensible phrasing is "3.94 percentage points, from 40% to 43.94%." Say the percentage points first, and say the relative gain if asked.

## 4a. CORRECTION from the user (latest account; supersedes section 3 row 3 and the DPO claims)

- The team tested on **Zeta Eval**. That is where the 5.21% gain was measured.
- The DPO stage came late in the internship. The plan was to curate **accepted and rejected** completions. The curated set was the next step, not finished within the two months.
- Focus shifted to **deployment**: getting the model to work in the product, rather than preference training.
- Accept/reject signal source: the product's accept/reject buttons on each response (same as basic ChatGPT-style feedback). Easy to collect once users are live; the team had not yet used it to train DPO.
- Open (not needed for a product interview, but must not be overclaimed): whether any DPO training ran on preference pairs. Until confirmed, do NOT say DPO was trained on user feedback.
- Note: "Zeta Web" (as spoken) vs "Zeta Eval" (on the resume). Zeta Eval is an evaluation benchmark. Confirm the exact name before using it.

### Safe interview wording (true on the account given)
"The team's evaluation was on Zeta Eval, where we measured the gain for the new edit-suggestion task. The preference stage was designed around accept and reject signals from the product's live users. The curated preference set was the next step; within my internship we focused on getting the model deployed."

### What this changes on the resume (fixed text; verbal fix only)
- "Fine-tuned across all 3 post-training stages" overstates the work if DPO did not train. Do not repeat "all 3 stages" as a fact in the interview. Say "the three-stage plan; I contributed to evaluation and the deployment work" unless the user confirms otherwise.

## 5. Product-analyst angle (what the JD wants)

- Preference data came from live user feedback, so the offline benchmark was tied to real acceptance decisions. This is the strongest link to JD #2 and #3.
- Metrics to name if asked (only as a design view, not as results from the internship unless confirmed): suggestion acceptance rate, edits kept after N minutes, keystrokes saved; guardrails: latency, rejection rate, developer trust.
- Offline vs online gap: a benchmark gain does not guarantee more accepted suggestions. Say this in one sentence.

## 6. Defense per resume line

1. **"Fine-tuned 7B LLMs across all 3 post-training stages..."**
   - Say: a 7B model, three stages (continuous pre-training, SFT, DPO). Name what each stage did (section 3).
   - Risk: "Did you do all three yourself?" Open. Confirm which stages you ran and which the team ran.
   - Risk: "Why 7B?" Open. Likely answers: latency and cost in an IDE, versus a larger API model. Confirm with the team's reasoning.
2. **"...improving CCEval accuracy by 3.94%..."**
   - Say: 3.94 percentage points, 40% to 43.94%, from SFT. Relative is about 9.9%.
3. **"Enabled the new NES task with a 5.21% gain on Zeta Eval..."**
   - Open: confirm benchmark and baseline before using this line in the interview.
4. **"...limiting CCEval accuracy regression to just 0.91%"**
   - Open: confirm the stage, the units, and the guardrail threshold.
   - Say (once confirmed): a guardrail on existing completion quality; the 0.91 loss was accepted for the new NES gain.

## 7. Open questions (parked; ask when the user is ready)

- Zeta Eval or CCEval for the 5.21%? What was its baseline and units?
- Is the 0.91% regression on CCEval? Percentage points or relative? Which stage caused it?
- Which of the three stages did the user run personally? Who built the training data and the evaluation split?
- Why 7B, and what latency and cost constraints applied?
- How were the DPO preference pairs collected and labeled? Who defined "accepted" and "rejected"?
- Any online metric (acceptance rate, retention of suggestions) measured after launch?
- Confidentiality: describe the method and metrics, not code or proprietary data.
