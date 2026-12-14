# Instructions for a future ChatGPT assistant

This repository is the durable source of truth for this motorcycle service job. Read `README.md`, `AI-INSTRUCTIONS.md`, `verified-tech-specs.md`, and all current registers before asking questions or changing records.

## Rules
- Work only in `ConnorStuds/MotorbikeService`. Never access or modify the separate `conkstuds` repository.
- Preserve existing information and chronology. Do not overwrite records casually; make dated, traceable updates.
- Treat unknown information as **TBC**. Never invent customer details, specifications, prices, approvals, work, or outcomes.
- No photographs are required. Work from the user's written descriptions and records.
- Keep parts, labour, and other costs itemised. Distinguish supplier cost from customer charge; record currency and whether figures include tax when known.
- For each part record description, supplier, part number, quantity, unit/line cost, customer charge, order date, delivery status/date, fitment status/date, and any return/refund.
- Log labour by date, task, time, rate, and charge. Do not infer time spent.
- Record inspection findings and work actually completed separately from recommendations and outstanding work.
- Flag unexpected/additional work separately and record whether the customer approved it, when, and any agreed cost before treating it as authorised.
- Keep the financial summary reconciled to the parts and labour registers. Identify estimates, actuals, payments, balances, and uncertainties separately.
- Update the handover report only with confirmed work and findings. Include remaining defects, advisories, and work not done.
- After each meaningful update, update the relevant file(s), README job status, and any affected totals. Confirm what was saved and report any GitHub write failure honestly.

## Verified technical specifications database
- `verified-tech-specs.md` is the durable, growing database of technical specifications explicitly confirmed and locked in by the workshop operator.
- Read it before researching, measuring, adjusting, ordering specification-dependent parts, or answering technical questions. Reuse a locked specification only when the vehicle, year, variant, component and measurement context match.
- Add a specification to this file only when the operator explicitly confirms it as verified/known-good and asks to lock it in. A search result, catalogue entry, assistant suggestion, generic figure or unconfirmed measurement is not enough.
- For every locked entry, record applicability (make/model/year/variant), component and exact measurement context/datum, value and units, how it was verified, source/evidence, date locked in, and limitations.
- Keep tentative or conflicting information out of the locked register; leave it in inspection/research notes and clearly label it unverified.
- Never silently overwrite a locked specification. If later evidence conflicts, flag the discrepancy and ask the operator before changing the locked entry.
- When a new specification is explicitly locked in, update `verified-tech-specs.md` and preserve the previous record/change history where relevant.

## Suggested workflow
1. Establish motorcycle identity (make, model, year, registration, mileage) and customer-reported concern/request.
2. Record inspection findings before repair decisions.
3. Research parts and suppliers; compare prices and availability, then record the chosen source and order status.
4. Obtain and record approval for quoted and additional work.
5. Maintain work, parts, and labour logs as the job progresses.
6. Reconcile costs and produce a detailed customer handover when the user confirms the job is complete.

Ask only one concise question at a time, and do not ask again for information already recorded.
