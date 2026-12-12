# RuleShift Lite: keeping agent guidance up to date

**Support operations case study · Course prototype · Fictional data**

A policy changes, but an agent can still find the old answer in a saved reply or help article. I built this prototype around the handoff I care about as a support supervisor: getting the right change to the person who can fix the guidance.

![Three steps: flag an outdated answer, confirm what needs to change, and send one request to the editor’s queue](assets/ruleshift-workflow.svg)

## The workflow

1. **Flag an outdated answer.** RuleShift compares the old and new policy and highlights an excerpt in an agent instruction. In the demo, the FAQ still says **500 USD** after a fictional limit changes to **300 USD**.
2. **Confirm the change.** A reviewer checks the excerpt. The request carries the instruction name, the old value and the new value. The prototype does not edit the instruction or contact the customer.
3. **Send one request.** Google Apps Script writes the finding to a Google Sheets queue. The technical test verified that a simulated failure before the write created no row, a successful submission created one row, and a retry returned the same request without creating a duplicate. [See the queue and event log](https://github.com/mariagermany/ruleshift-lite/blob/dz3-usability/dz3/QA-LIVE.md#скриншоты-из-google-sheets).

## What the tests changed

I defined the workflow from my experience supervising support and organised five pilot sessions across two versions. Early testers got stuck on the workflow and form. I simplified the steps and added field-specific feedback. In the revised version, all three testers completed the prefilled submission. Only one tester had usable timings for both modes, so the pilot does not establish a reliable time saving.

One tester could follow the steps but still didn’t see why the request mattered. My next test would show the outdated customer reply, then show where the request lands and who owns it. I’d ask testers to explain that handoff in their own words before measuring speed again.

I used AI to assist with implementation, fictional examples and technical checks. Participant feedback came from real sessions. This was a course prototype, not a production rollout or a measured business impact.

[Try the policy comparison demo](https://mariagermany.github.io/ruleshift-lite/) · [View the project repository](https://github.com/mariagermany/ruleshift-lite)
