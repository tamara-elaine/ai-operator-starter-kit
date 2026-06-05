---
name: lead-qualification
description: Score a lead or list of leads against the ideal customer profile before spending time or money on outreach. Use when triaging inbound leads, reviewing a scraped list, or deciding which prospects are worth researching.
---

# Lead qualification

A reusable procedure for deciding whether a lead is worth pursuing, with the reason recorded so a human can inspect it later.

## When to run

- A new list of prospects came in and needs triage before contact spend
- A single inbound lead needs a fit decision
- A pipeline needs cleaning of weak or duplicate records

## Steps

1. Load the lead or list. Normalize obvious fields (name, company, domain, role).
2. Score each against the ICP. Fill in your own criteria here, for example:
   - Real business with visible traction
   - A decision-maker or owner is reachable
   - The category is one you can credibly help
   - A clear, specific opportunity is visible from public signals
3. Assign one of: `qualified`, `review_required`, `disqualified`.
4. For every decision, store a short written reason. Never leave a mystery score.
5. Dedupe by normalized domain so one business does not become several leads.
6. Return a short summary: how many qualified, how many need review, top reasons for disqualification.

## Rules

- Do not confuse list volume with usable pipeline. A big list is the top of the funnel, not the pipeline.
- Reject masked or unusable contact fields as research-only, not send-ready.
- Do not send anything. Qualification stops at the decision and the reason.
