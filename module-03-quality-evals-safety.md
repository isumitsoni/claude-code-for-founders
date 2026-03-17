# Module 3: Quality, Evals, and Safety Without an ML Team

Learn the minimum quality system a founder needs so an AI feature feels trustworthy before and after launch.

## Who this module is for
- Founders shipping AI outputs directly to users
- Teams without a dedicated ML, safety, or QA function
- Products where bad output creates trust, compliance, or customer-support risk

## What you'll have at the end
- A golden dataset of test cases
- A simple rubric for judging outputs
- A failure taxonomy
- Guardrails for risky behaviors
- A release gate for ship, fix, or stop decisions

## Lesson 1: Build a founder-sized golden dataset

### Why it matters
You cannot improve an AI feature if every test is improvised. A golden dataset gives you the same set of examples every time so you can tell whether quality is improving, staying flat, or quietly getting worse. This is the cheapest serious eval system a founder can run.

### Step-by-step instructions
1. Collect 20 to 30 real or realistic examples that represent the jobs users actually want done.
2. Split the set into three groups: normal cases, tricky cases, and red-flag cases.
3. For each example, write the expected outcome in plain English. Do not over-specify exact wording unless wording itself matters.
4. Add one note for what failure would look like. Example: wrong tone, missing step, hallucinated claim, unsafe recommendation.
5. Save the set in a table with these columns: input, expected outcome, failure risk, reviewer notes.
6. Re-run the same set before every release candidate and after every major prompt or model change.

### Artifact checklist
- 20 to 30 case golden dataset
- Normal, tricky, and red-flag labels
- Expected outcome notes
- Failure risk column

### Common failure mode + how to catch it
Failure mode: Your test set is made of ideal examples that are cleaner than real user input.

How to catch it: If your live bugs never appear in the golden set, your dataset is too sanitized.

## Lesson 2: Create a rubric and failure taxonomy

### Why it matters
Founders often say an output is "good" or "bad" without defining why. That creates random decisions and weak prompt iteration. A rubric turns opinion into repeatable judgment. A failure taxonomy shows where the system is weak so you stop fixing everything at once.

### Step-by-step instructions
1. Choose four to six quality dimensions. Good defaults are task success, correctness, clarity, consistency, trust, and latency.
2. Score each dimension on a simple scale such as 1 to 3 or red/yellow/green.
3. Define what each score means in concrete language. Example: "green on correctness means no factual or procedural errors that would change user action."
4. Review every golden-set output against the rubric and log the scores in one sheet.
5. Tag each bad output with one primary failure type: wrong answer, incomplete answer, unsafe answer, confusing answer, or broken formatting.
6. Look for clusters. Fix the failure type that appears most often or causes the highest user harm first.

### Artifact checklist
- Quality rubric
- Score definitions
- Review sheet
- Failure taxonomy
- Ranked failure clusters

### Common failure mode + how to catch it
Failure mode: You rewrite prompts based on memorable bad examples instead of common failure patterns.

How to catch it: Before making a change, ask which failure type it addresses and how often that failure appears. If you cannot answer, you are optimizing emotionally.

## Lesson 3: Add guardrails and a release gate

### Why it matters
An AI product does not need enterprise governance on day one, but it does need hard stops. Guardrails protect users from predictable harm. A release gate protects the founder from shipping because the build "basically works." Both matter more when you do not have a dedicated QA or safety team.

### Step-by-step instructions
1. List the top five ways the AI could create damage. Examples: wrong medical or legal advice, fabricated facts, broken formatting in customer-facing output, privacy leakage, or offensive content.
2. For each risk, decide what the product should do: block, warn, ask for confirmation, route to manual review, or fall back to a safer template.
3. Write clear user-facing language for uncertainty. Example: "This is a draft. Review before sending."
4. Create a release gate with explicit thresholds. Example: no red-flag failures, at least 90 percent acceptable outputs on the golden set, and no unresolved ship-blocker bugs.
5. Create a rollback rule. If trust-related complaints spike or a critical failure appears in production, pause rollout and revert to the last safe version.
6. Run one tabletop drill before launch: imagine a bad output reached a user. Write exactly who notices it, who decides, and what changes first.

### Artifact checklist
- Top five risk list
- Guardrail response table
- User-facing trust language
- Release gate thresholds
- Rollback rule
- Incident tabletop note

### Common failure mode + how to catch it
Failure mode: You rely on the model to "be careful" instead of designing explicit safeguards.

How to catch it: If a reviewer cannot point to the exact place where a risky output is blocked, warned, or reviewed, the guardrail does not exist yet.

## Module summary + next step
You now have the minimum quality system required to ship AI responsibly without pretending to be an ML org. In Module 4, you will harden the product for real usage with telemetry, rollout controls, and incident readiness.
