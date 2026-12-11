# Countercheck — Retail Operations Workbench
Countercheck is a standalone portfolio demonstration of a multi-outlet retail operator’s workflow. It uses 36 synthetic orders across three fictional outlets. No server, dependencies, integrations, credentials, production assets, or original records are included.

Open `index.html` in a modern browser. Demo edits persist on reload in the same tab using session storage where available. A fresh browser session starts with the original synthetic fixtures.

## Try these workflows
1. **Triage → order → case.** Open a flagged item from Overview or find a specific order. Review its item, SKU, and parcel reference, then record an owner, replacement or return reference, and outcome. Resolve the case or leave it waiting for follow-up.
2. **Supplier statement → explain → confirm.** In Finance, load the synthetic sample statement. Review the two unexplained lines and open the linked cases. If justified by their sample variances, record **+14.00** for CASE-340 and **−8.00** for CASE-345 under Supplier cost adjustment, add an outcome, and set Stage to Resolved. Recheck the statement. Confirmation stays disabled until every line is individually explained and its linked variance case resolved; the confirmed actuals then update monthly contribution.
3. **Catalog → stage → review.** Stage a change in a sample item’s inventory or commission rate, review the before/after values, then apply and verify. Review the result in the Activity log.

The estimates and fixture calculations are illustrative, not accounting guidance. No change reaches any external system.
