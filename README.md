# Did the service improve?

**A field guide to AI pilots with missing outcomes** by [Rami Zwebti](https://www.ramizwebti.com/), AI Business Strategist & Engineer

[Read the eight-page field guide (PDF)](Did-the-Service-Improve.pdf) · [Get the two editable worksheets (Word)](Service-Pilot-Worksheets.docx) · [Use the text version below](#run-the-review)

A public service verifies 155 successful requests during an AI pilot, up from 140 in an earlier group of the same size. The director has one question. Should the service expand the pilot?

The answer depends on which outcomes are still missing and what happened to people who started with staff assistance.

![Fictional case. Completion could have changed by −2.5 to +22.5 percentage points overall. For assisted requests the entire range, −22.5 to −7.5 points, falls below the local minimum of −5.](Decision.png)

## Run the review

Use this when a decision is due, you can count eligible starts, and you can tell whether each known outcome met a common deadline. If you cannot count the starts, map the missing intake routes first. The method cannot recreate missing requests.

Bring a service owner, an analyst and a frontline colleague. Ask people using the service what a successful outcome should mean. Use aggregate counts in the meeting. Keep individual records in authorized systems.

1. **Set the decision, 5 minutes.** Confirm the change, comparison period, threshold for expansion and limits on harm for each route. Set these before seeing results. If set later, treat them as provisional and test them on a new group.
2. **Reconcile the records, 10 minutes.** Assign each eligible start to exactly one intake route. Keep later calls with the original request, including when a user switches channels. Include pilot-period requests where the team chose to skip AI.
3. **Test the limits, 15 minutes.** Calculate both endpoints for each route and the whole service. Ask what evidence could change the decision.
4. **Act, 15 minutes.** Record the action, owner, deadline, backup route and the message for the people using the service. Decide in advance what happens if the missing evidence never arrives.

## Worked case

This example is fictional. A local council tests AI summaries and suggested next steps for staff handling requests to move bulky waste pickups. Staff retain control of the booking. The team compares two successive periods, each with 200 eligible requests.

A success requires a valid replacement date on the booking record **and** a matching confirmation sent by the end of the second working day after intake. The outcome measures those steps. Receipt of the message and the eventual collection need separate evidence.

- **Yes** means both conditions are verified by the deadline.
- **No** means the evidence establishes that at least one condition failed, even if the other is unknown.
- **Unknown** means neither failure nor success is established. A gap in the notice log alone cannot settle the case.

Use equally mature groups. Set aside requests still inside their window and bring them back when it closes. Do not drop cases just because their outcome was hard to trace. Count a request that starts online and finishes on the phone under its original route.

| Intake route | Period | Starts | Yes | No | Unknown | Possible completion rate |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Web | Before | 160 | 108 | 35 | 17 | 67.5–78.125% |
| Web | Pilot | 160 | 129 | 4 | 27 | 80.625–97.5% |
| Assisted | Before | 40 | 32 | 5 | 3 | 80–87.5% |
| Assisted | Pilot | 40 | 26 | 11 | 3 | 65–72.5% |
| **All** | **Before** | **200** | **140** | **40** | **20** | **70–80%** |
| **All** | **Pilot** | **200** | **155** | **15** | **30** | **77.5–92.5%** |

Reconcile the counts in every row. Yes, no and unknown must add to starts. Sum route counts before calculating the overall rate so a small route does not get the same weight as a large one.

### Calculate the range

For each period, count only verified successes at the low end. Count every unknown as successful at the high end. No assumption about why results are missing is needed for this calculation.

| Quantity | Calculation | All requests |
| --- | --- | --- |
| Low rate | 100 × yes ÷ starts | Pilot 77.5% |
| High rate | 100 × (yes + unknown) ÷ starts | Pilot 92.5% |
| Smallest change | Pilot low minus earlier high | 77.5 − 80 = −2.5 points |
| Largest change | Pilot high minus earlier low | 92.5 − 70 = +22.5 points |

Use each group's own denominator, even if sizes differ. Keep full precision until the decision. If either group has zero starts, the change cannot be calculated. Record the gap separately and withhold the wider conclusion.

### Test the decision

The council has set two local conditions. Overall completion must rise at least 5 percentage points. No route can fall more than 5 points. Replace both numbers with defensible local limits before using this elsewhere.

| Scope | Smallest change | Largest change | Minimum | Result |
| --- | ---: | ---: | ---: | --- |
| All requests | −2.5 | +22.5 | +5 | Open |
| Web | +2.5 | +30 | −5 | Meets |
| Assisted | −22.5 | −7.5 | −5 | Misses |

All changes are in percentage points. **Meets** means the low end reaches the minimum. **Misses** means even the high end falls short. Otherwise the test stays **open**, including when only the high end reaches the threshold.

On the assisted route, give the pilot every benefit of the doubt. With all three unknown pilot outcomes counted as successes, 29 of 40 requests succeed. With all three earlier unknowns counted as failures, 32 of 40 succeed. Even this comparison shows a 7.5-point decline.

**Decision for this example.** Pause AI assistance on that route, keep staff handling available and assign every outstanding case. The operations lead should trace missed confirmations across shifts within five working days and ask residents where the process broke. Recheck both the booking and the notice before another limited trial.

### Which evidence deserves attention first?

Suppose the analyst resolves 12 unknown web requests in the pilot as successes and three earlier unknown web requests as failures. The new overall low is 100 × (167 ÷ 200 − 157 ÷ 200) = +5 points. The overall test now meets the threshold exactly. The assisted route still misses it.

The team can investigate assisted handoffs immediately. No additional web record can change that route's result. Where no test clearly misses, use a limited review to resolve the uncertainties that could affect the choice. Apply the same evidence rule to every record, regardless of which outcome would favor expansion.

### Keep a decision record

| If the evidence shows… | Next step |
| --- | --- |
| Any test misses | Hold expansion, protect access to the service and assign the repair. |
| No misses, but a test is open or a route is missing | Keep the current scope only if people can still get help. Name the evidence needed, deadline and fallback. |
| Every test meets | Review costs, capacity, complaints, access and other explanations before considering a reversible next step. |

Record the service, dates, counts by route, any exclusions, the decision and its limits. Add a responsible person, a date for the next review, a trigger to reverse course and a short public explanation. Keep identifiable feedback and case records out of the public note.

**Limits.** These ranges describe what unknown results could change for the recorded groups. They do not cover sampling error, incorrect records or users missing from the register. Changes in staffing, demand, case mix and season could explain the comparison. A service can act on an observed problem while still investigating its cause.

## Method and sources

The decision exercise and figures are original. The idea of keeping all outcomes consistent with observed evidence follows [Charles F. Manski’s work on partial identification with missing data](https://doi.org/10.1016/j.ijar.2004.10.006). The [UK Service Standard](https://www.gov.uk/service-manual/service-standard/point-10-define-success-publish-performance-data) and [completion-rate guide](https://www.gov.uk/service-manual/measuring-success/measuring-completion-rate) explain why teams should measure across channels and examine assisted performance separately.

The [OECD resource on measuring AI in government](https://story.oecd-opsi.org/ai-impact/) connects measurements to decisions. The decision record supports the [OECD AI Principle on accountability](https://oecd.ai/en/dashboards/ai-principles/P9) by recording evidence, responsibilities and the next action.

[Redbridge’s date-change form](https://eforms.redbridge.gov.uk/change-a-bulky-waste-booking/) and [Barnet’s public description of chat handoffs](https://www.gov.uk/algorithmic-transparency-records/barnet-council-ami-chatbot) illustrate real service steps. Neither council supplied the numbers or participated in this example.

Developed with assistance from OpenAI Codex. Python checks compared the endpoint calculations with every possible completion count across 26,896 pairs of tables with one to eight starts per group. The check covered 244,036 combinations including unequal groups. It tests the arithmetic. Real services still need their own evidence.

## Reuse

You may print, share, translate and adapt this guide and its worksheets for service improvement and training. Credit [Rami Zwebti](https://www.ramizwebti.com/), link to [the original](https://github.com/ramizwebti/ai-pilot-outcomes) and identify changes. The linked source material has its own terms.
