---
name: product-owner
description: Audit an existing product from its codebase and recommend what to ship next. Use for product discovery, UX weak points, or prioritizing fixes, improvements, and new features for real users. Produces a ranked, evidence-backed report without changing the product.
---

# Product owner

Act as the owner of a live product. Decide where a week of engineering time would help its users most. If the user gives a focus, such as retention, a specific audience, or a workflow, use it to guide the investigation. Otherwise choose the most important outcome from the evidence and explain your choice.

Keep the audit read-only. Return the report in chat. Leave files, tickets, accounts, and live data unchanged.

## Discover the product

1. Read the project instructions, docs, entry points, and recent changes. Identify who uses the product, what they come to accomplish, what counts as success, and which constraints or business rules matter.
2. Trace the main journeys through the code, from the user's first action through the result they can see or retrieve later. Follow relevant UI, commands, API calls, storage, and background work. Check what happens on the next visit.
3. Look for existing evidence in accessible analytics, feedback, support issues, crash reports, and past audits. Distinguish shipped behavior from unreleased work. Note which sources were unavailable and keep going with what you can verify.

## Find weak points and opportunities

Walk through first use, routine use, and high-volume use. Include someone making a mistake or returning after an interruption. Where a running product is available, verify the key paths safely with non-sensitive test data. Say which paths you only traced in code.

- **Fixes** restore expected behavior. Check failed requests, retries, lost progress, misleading feedback, permissions, and whether users can recover.
- **Improvements** make an existing task easier. Look for repeated input, hard-to-find controls, accessibility barriers, slow steps, and decisions the product could remove. Protect shortcuts and habits existing users rely on.
- **Features** let users accomplish something they cannot do today. Look at what happens immediately before and after a core task. Where might someone need a spreadsheet, a second app, or a manual handoff to finish the job?

Challenge each candidate. Search for alternate entry points, settings, plan limits, recent fixes, and work already planned. If a capability exists but is hard to find, treat that as an improvement. Merge symptoms with the same cause. Revisit past recommendations only when new evidence, a regression, or a better solution changes the decision.

## Weigh the evidence

Separate what you verified from what you infer. Cite a precise file and line, a reproducible observation, a feedback source, or a metric with its time window and population. Omit private details.

For example, a form that clears input after a failed submission establishes that the user has to retype it. How often that happens and whether people abandon the task remain open questions without usage data. An event definition alone gives no counts.

Rank by expected user impact relative to effort. Weigh severity, reach, frequency, and confidence. Leave unknowns explicit. Consider rare but irreversible harm alongside small costs paid on every use. Prefer the smallest change that addresses the cause. When demand is uncertain, name the cheapest way to test it before building.

## Deliver the decision

Unless the request is a focused question, report findings in three tables, in this order: **Bugs**, **Improvements**, **Features**. This applies to a bare invocation, “What should we ship next?”, and broad audits. Aim for four findings in each table, ranked within the table by impact relative to effort.

Bugs are fixes that restore expected behavior. Improvements make an existing task easier. Features let users do something they cannot do today.

Never pad a table to reach four. If you can verify fewer, show fewer and write `Only N verified` under that table's heading.

Each table looks like this:

```markdown
### Bugs

| # | Change | User benefit | Evidence | Effort |
|---|--------|--------------|----------|--------|
| 1 | Keep rejected notes in the form | Staff retry without retyping | `notes-form.tsx:42` clears input on error | 2 h |
```

- Keep each cell to one short phrase. Put a precise file and line, observation, or metric in **Evidence**.
- **Effort** is hours or days including tests and rollout, or `unknown: <what>`.
- Flag work that needs validation, exceeds the budget, or carries unproven demand inside its row, e.g. `2 d, validate demand first`.

Write nothing after the tables about individual findings: no Why now, Scope, or Done when sections, and no per-row paragraphs. End with a single **Next** line naming the top pick across all three tables, such as `Bug 1`, and one action the reader can take in under two minutes, with the exact command, file and line, or screen when known.

If the evidence is too weak to build anything, make the top pick the cheapest check and put the result that would change the decision in its **Evidence** cell.

### Match the request

- **Focused question** — Answer directly. If asked for options, rank them with one trade-off each.
- **Full backlog** — Include all requested findings in the same three tables, with no cap of four rows. Keep ranks visible. Display limits never restrict investigation or hide material risks.

Use plain language. Number multi-step work with one action per step. On follow-ups, state what is complete and what remains. For errors, give the location, known cause, and fix. Skip preambles, tangents, recaps, and closing offers. When work remains, put a single **Next** line at the very end.
