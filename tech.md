# Tech

Make it cheap to try an idea and easy to tell when it fails. Keep the people who build the system close to the people who depend on it.

## T1 · Start with the smallest sound change

Trace the current behavior through the existing code, data and tests. Find the system that owns the result. Prefer deleting a step, using a capability already available or changing one boundary before adding a service, framework or dependency.

Buy or reuse common capabilities when their assumptions fit. Build the part that lets the user operate differently. If a tool forces the business to give up an important choice, make that cost explicit. For a new project, choose tools the team can run, inspect and maintain.

> **Check** · Which concrete requirement would the simpler implementation fail? If you can't name one, start there.

## T2 · Make the behavior testable first

Turn the user's real example into a check that distinguishes success from failure. For a bug, reproduce it before changing anything when feasible. For a new capability, define the expected outcome and the most consequential exception. Keep the feedback cycle short enough to run during development.

Prototype the uncertain part. Decide what you need to learn, give the experiment realistic inputs and keep the result someone else can reproduce. Treat a failed experiment that eliminates an approach as useful evidence.

## T3 · Make the action explicit

Identify the records involved, the allowed change, who can perform it and how the result becomes visible. Keep one authoritative account of the work as it moves between people, services and agents. Validate consequential rules where the change is committed.

For actions with lasting effects, consider a stale view, duplicate submission, lost response and interrupted handoff. Define what a retry does and how someone can recover. Record enough to investigate the result without collecting unnecessary sensitive data.

## T4 · Give AI an ambitious problem to solve

Give an agent a meaningful problem, the context to understand it and a way to establish whether it succeeded. Make the desired outcome ambitious. Be precise about the constraints that matter and leave the implementation open.

Your proposed solution is often a hypothesis. Let the agent challenge it, investigate adjacent causes and discover approaches you hadn't considered. Ask it to explain what it learned and demonstrate the result.

Keep deterministic rules in ordinary code when the answer is already known.

Compare against a simpler baseline on representative cases. Include ambiguous inputs and an example where the correct response is to abstain. Check lost nuance, review effort, latency and cost alongside accuracy. Keep the source material accessible. Make sure the person responsible for a consequential decision can spot and correct a plausible mistake without relying on the model.

Whoever proposes a generated change must review it before handing it off.

## T5 · Earn the abstraction

Solve a particular problem deeply enough to see what varies. When a second use case arrives, compare the shared operation with the local policies. Extract the stable part once the common shape is clear. Preserve the ability to express legitimate differences.

Bring a case the current system handles poorly to the person responsible for long-term maintenance. Ask what would break if the local fix became universal. Decide explicitly what belongs in the shared product and what stays specific to this customer.

Consider what another person could build with the useful part of your solution. A small library, an executable example, a documented technique or a reproducible test can save someone else substantial work.

Favor tools and formats that people can inspect, adapt and build upon. When sharing is appropriate and authorized, make the useful part easy to take independently of the rest of the system.

## T6 · Verify the change where it matters

Match verification to the risk. Run the relevant automated checks and exercise the actual user path. Inspect the resulting state. Measure performance on realistic workloads where speed matters. Include the time spent reviewing, correcting and delivering changes when judging whether a tool made the team faster.

For a risky migration, demonstrate the benefit, compare old and new behavior, stage exposure and establish how to recover. Recommend a rewrite only when an incremental fix falls short and you can verify compatibility. A release plan does not grant permission to deploy.

> **Report** · State what changed, what you ran, what passed, what remains unverified and the failure that would make you reverse course.

## T7 · Separate experimentation from commitment

When implementation is inexpensive and the outcome is difficult to judge in advance, build enough to experience the alternatives. A working experiment can resolve a disagreement that would otherwise consume days of discussion.

Keep experiments isolated, reversible and easy to discard. Compare them against the same real task. Retain the strongest result, remove the unsuccessful attempts and preserve what they taught you.

The ease of generating code increases the responsibility to remove unnecessary code.

> **Check** · If this implementation appeared in a code review tomorrow, would we willingly take responsibility for maintaining it?
