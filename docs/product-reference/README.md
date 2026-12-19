# Salesforce Hub — product reference and coding-agent handoff

This directory contains the original interactive mockup (revision 2), exact visual and behavior reference, implementation requirements, seed data and the editable traceability ledger. These files are documentation/test assets, **not production application code**.

## Start here
1. Review [the implementation roadmap (issue #1)](https://github.com/abarthel11/salesforce-hub-preview/issues/1) and work through issues #2–#18 in order.
2. Inspect the actual WIP application first. If there is no existing application in the checkout, ask the owner where the WIP is; do not invent a new stack.
3. Open [reference/Salesforce_Hub_Mockup.html](reference/Salesforce_Hub_Mockup.html) locally in a browser. It runs entirely in simulated mode. Use its demo scenarios and compare the WIP UI against the exact reference.
4. Read [Salesforce_Hub_Implementation_Prompts.md](Salesforce_Hub_Implementation_Prompts.md) and the issue-specific requirements. The HTML/CSS/JS are authoritative for the demo's visuals and interactions; the playbook and issues define production behavior, safety and orchestration.
5. Update [Traceability_Ledger.csv](Traceability_Ledger.csv) as each requirement is implemented and tested. It contains 502 source anchors; add live-only requirements and document approved deviations.

## Assets
- `reference/Salesforce_Hub_Mockup.html` — original standalone interactive HTML, SHA-256 `a278fef06035e11441c993fd6191f4d8355baf457470481e4e3fbba46388818f`.
- `reference/mockup.css` and `reference/mockup.js` — extracted source for exact styling and behavior.
- `reference/fixture-data.json` — original demo tickets, backlog, settings, role and status definitions.
- `reference/control-inventory.md` — source-anchor inventory for controls, states, labels, pills, tables, notifications.
- `reference/source-manifest.json` — reference integrity and inventory information.
- `Traceability_Ledger.csv` — view/update requirement mappings, controls, permission checks, loading/success/failure, audit, test and screenshot evidence.
- `Salesforce_Hub_Implementation_Prompts.md` — full 17-phase implementation playbook.

All integrations and delivery operations inside the original mockup are simulated. Do not connect real Jira, GitHub or Salesforce systems or perform real external mutations during implementation without separate authorization. No credential data belongs in this directory.
