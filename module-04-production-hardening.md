# Module 4: Production Hardening and Incident Readiness

Add the minimum operational discipline required to keep an AI product stable once real users depend on it.

## Who this module is for
- Founders with a working pilot or early live product
- Teams seeing real user traffic, support requests, or reliability issues
- Operators who need simple, practical production habits

## What you'll have at the end
- A production health dashboard
- Event tracking for key product steps
- A rollout and rollback plan
- An incident response checklist
- A support handoff template

## Lesson 1: Instrument the product so you can see what is happening

### Why it matters
Founders often discover production problems from angry users instead of telemetry. That is too late. You do not need a complex observability stack to start. You need visibility into whether people can complete the flow, where they fail, and whether cost, latency, or quality is drifting.

### Step-by-step instructions
1. Track the core flow as events. At minimum log entry, submit, output generated, output accepted, retry, and error.
2. Define one dashboard with seven numbers: traffic, activation, completion rate, retry rate, error rate, average latency, and estimated cost per completed task.
3. Add filters for user segment, plan type, geography, or workflow so you can spot concentrated failures.
4. Add a lightweight review of bad outcomes. Save failed requests and user complaints in one place for weekly review.
5. Set alert thresholds for obvious breakpoints such as error spikes, latency spikes, or sudden output rejection by users.
6. Review the dashboard on a fixed schedule, not only when something feels wrong.

### Artifact checklist
- Event map
- Seven-number dashboard
- Segment filters
- Failed-output review queue
- Alert thresholds

### Common failure mode + how to catch it
Failure mode: You track traffic and ignore task completion quality.

How to catch it: If your dashboard can tell you visits but not successful outcomes, it is a marketing dashboard, not a product health dashboard.

## Lesson 2: Use flags and staged rollouts

### Why it matters
The fastest way to turn a small issue into a public incident is a full rollout. A staged rollout gives you time to spot real-world edge cases before they hit everyone. Feature flags also let you reverse course without rewriting the product in a panic.

### Step-by-step instructions
1. Decide what can be turned on or off independently: new model, prompt update, pricing change, workflow step, or UI experiment.
2. Create a release checklist that includes quality gate pass, owner, rollback path, and user communication plan.
3. Roll out in stages. Good default: internal only, trusted users, 10 percent, 50 percent, then full release.
4. Watch the same metrics at each stage: completion, latency, complaints, support tickets, and cost.
5. Stop the rollout if any key metric breaks the threshold defined in Module 3 or this module.
6. Save a short release note after each stage so the team remembers what changed and why.

### Artifact checklist
- Feature flag list
- Release checklist
- Staged rollout plan
- Stage-by-stage review note
- Rollback criteria

### Common failure mode + how to catch it
Failure mode: You call something a rollout plan, but it has no stop condition.

How to catch it: If nobody knows what exact signal triggers a pause, the rollout plan is only a hope document.

## Lesson 3: Prepare for incidents before you have one

### Why it matters
Incidents feel rare until they happen. Then every missing phone number, missing owner, and missing decision rule becomes obvious at once. Incident readiness is not about large-team ceremony. It is about deciding in advance how you respond when the AI behaves badly, the costs spike, or users lose trust.

### Step-by-step instructions
1. Write an incident definition with three levels: minor, major, and critical.
2. For each level, define who owns detection, who decides on rollback, and who communicates with users.
3. Create one incident template with five fields: what happened, who is affected, what changed, immediate action, and next update time.
4. Run one practice drill with a realistic scenario such as hallucinated output sent to customers or a broken model change doubling latency and cost.
5. After the drill, document what took too long and fix that first.
6. Build a support handoff note so customer-facing people know what the issue looks like and what to tell users.

### Artifact checklist
- Incident severity levels
- Incident owner list
- Incident update template
- Practice drill notes
- Support handoff template

### Common failure mode + how to catch it
Failure mode: The founder is the only person who knows what to do.

How to catch it: Hand the incident template to someone else. If they cannot run the first 15 minutes without you, your process is still trapped in your head.

## Module summary + next step
You now have the core production habits that make an AI product survivable in the real world. In Module 5, you will connect product quality to economics, pricing, growth, and the team decisions that determine whether the business can keep scaling.
