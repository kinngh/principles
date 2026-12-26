# Tech

How much work can you remove and still deliver the right result? Keep a way to tell when you’re wrong, especially when someone else writes the code.

## T1 · Never outsource your ability to judge the result

Before handing work to a person, a model or a service, describe what a correct result looks like. Keep an independent way to check it. You can delegate implementation in a language you have never written and still know exactly which records an import must preserve.

For a data conversion, keep the original input. Choose a few difficult records and work out the expected answers yourself. Compare totals, check for missing or duplicated records and inspect what happened to an invalid row. A second pass that repeats the first assumption can miss the same error.

> **Check** · If the tool confidently returned a plausible wrong answer, what would expose it? If you have no way to tell, narrow the task or bring in someone who can check it.

## T2 · Make every dependency earn its place

Name the job a new dependency will take off your hands. Compare that saving with what you will have to configure, monitor, upgrade and recover when it fails. Include the cost of maintaining your own implementation in the comparison.

A text editor can count words on the device. Sending a draft to a server adds a network round trip, a place to protect the text and a failure mode when the connection drops. Shared editing across devices may justify that cost. Count the words locally either way.

> **Decide** · What capability would disappear if you removed this dependency? Which parts of the product could keep working during an outage?

## T3 · Anticipate the next step before someone has to wait

Watch a frequent sequence and find the point where someone waits for a result you could have prepared earlier. Start with work that is cheap, reversible and likely to be used. Keep the final decision with the person taking the action.

When someone selects a file to import, read its column names while they choose a destination. Show the mapping as soon as they need it. If they switch files, discard the old preview. Wait for confirmation before writing any records.

> **Measure** · How much waiting disappeared? Count the processing, bandwidth and battery spent on guesses people never used. Stop preparing ahead when the saving no longer justifies the cost.

## T4 · The best work is the work you never have to do

Start with the result and trace each step backward. Which outputs are immediately discarded, looked up again or passed along unchanged? Find the earliest point where you know the work can be skipped.

An app only cares when a price changes. If it receives every product update, a faster queue still leaves it processing irrelevant messages. Filter at the source so those webhooks never need to be sent. Check that price changes still arrive, including updates made in bulk.

> **Test** · Remove the step for one real case. Did the same result reach the right person? Count any work that moved to a customer, another service or a support team.

## T5 · Make each part independently testable

Give each part a clear input, an observable result and a way to exercise it without setting up the entire system. Keep examples of ordinary, empty and failed inputs close to the code they exercise.

A designer should be able to open an order screen with a long address, a partial refund or a delivery error without creating three orders in a live store. Save those examples so the next person can reproduce the same state.

> **Check** · Can someone reproduce a reported failure in the smallest relevant part? Then run the real connection once to check that your example still matches what the system sends.

## T6 · The cost of being wrong determines the burden of proof

Estimate who could be affected, how quickly you would notice an error and what it would take to undo the damage. A small change can deserve close scrutiny if it reaches everyone or leaves lasting effects.

For a reversible layout change, inspect the affected screens and keep a quick way back. For a search ranking change, compare real queries and start with a small audience. For a ledger migration, reconcile each entry and balance against the original and rehearse recovery before switching over.

> **Decide** · Name the failure that matters most and the evidence that would let you proceed. If you cannot get that evidence, reduce the number of people exposed or make the action easier to reverse.

## T7 · Share the work others would otherwise have to repeat

When several people rebuild the same setup, pull out the part they have in common. Give the next person a working starting point, a small example and the reasons behind choices they may need to change.

A starter project earns its keep when someone can run it, replace the example with their own work and understand what they inherited. Remove secrets and private data. Share it with the people who can use it, and publish it openly when you have the right to do so.

> **Check** · Watch someone start from a clean machine. Where do they still need you? Fix the missing step and say which versions you maintain.
