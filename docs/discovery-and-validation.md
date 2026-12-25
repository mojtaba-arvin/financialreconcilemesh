# Product Discovery and Validation

## Candidate users and jobs

The following groups are candidates for research, not validated customer segments:

- **Finance operations:** reconcile payouts, settlements, fees, receivables, and cash movements.
- **Accounting and controllership:** investigate discrepancies and prepare reliable close evidence.
- **Payment operations:** understand differences between transaction, payout, and settlement records.
- **Marketplace and merchant operations:** compare orders, refunds, fees, and merchant payouts.
- **Developers and product teams:** normalize financial records and reuse reconciliation behavior across business workflows.
- **Auditors and reviewers:** inspect the evidence and transformations behind a reconciliation result.

## Financial record semantics

- Which transaction, invoice, payment, settlement, fee, refund, and receivable concepts must be distinguished?
- How do source systems represent pending, authorized, captured, settled, reversed, refunded, or disputed amounts?
- Which currencies, minor-unit conventions, precision rules, and rounding policies apply?
- How should timestamps, business dates, time zones, settlement periods, and accounting periods be interpreted?
- Which identifiers are stable, and how are missing, reused, or inconsistent references handled?
- How should taxes, fees, credits, chargebacks, and partial payments be represented?

## Matching and reconciliation

- Which records are expected to match, and what evidence supports each relationship?
- What are the common causes of false matches, duplicate matches, and missed matches?
- How should partial payments, split settlements, grouped payouts, and one-to-many relationships be reviewed?
- What confidence explanation is useful to an accountant or finance operator?
- When should the system abstain and leave records unmatched?
- Which exceptions are routine timing differences, and which require investigation?

## Exception handling and financial authority

- Who can confirm, reject, or override a candidate match?
- Which thresholds or discrepancy types require additional approval?
- How are write-offs, refunds, reversals, chargebacks, and adjustments authorized?
- What evidence must be retained for reviewer decisions?
- Which records must remain read-only, and which downstream actions remain with the authoritative system?
- How are corrections and reopened reconciliations handled?

## Data rights, privacy, and security

- Which records contain personal, bank, merchant, or commercially sensitive information?
- What authorization and data-sharing rights apply to each source?
- How are tenant and customer boundaries enforced across financial datasets?
- What retention, deletion, redaction, backup, and audit obligations apply?
- Which identifiers should be masked or minimized for routine review?
- What evidence is needed to reproduce a reconciliation without exposing unnecessary account details?

## Validation dimensions

Validation should distinguish:

1. **Normalization correctness:** whether amounts, currencies, dates, states, fees, and adjustments retain their intended meaning.
2. **Match quality:** precision, recall, and false-match behavior on representative, independently labeled records.
3. **Explainability:** whether reviewers can understand why records were matched or left unmatched.
4. **Exception completeness:** whether partial, duplicate, stale, missing, and contradictory records are surfaced.
5. **Reproducibility:** whether the same inputs and declared contract context produce reviewable outcomes.
6. **Security and privacy:** whether data access, tenant boundaries, masking, retention, and audit controls meet applicable obligations.
7. **Operational usefulness:** whether the workflow reduces avoidable investigation effort without hiding unresolved differences.
8. **Accounting suitability:** whether accountable finance reviewers accept the evidence for the intended, explicitly bounded use.

These are candidate measures. No reconciliation accuracy, close-time reduction, fraud reduction, or compliance outcome is claimed.

## Open questions

- Which recurring reconciliation workflow has the clearest unmet need?
- Which record types and source variations must be supported first?
- What evidence is sufficient for a high-confidence match?
- Which edge cases should always remain manual?
- What is the correct boundary between reusable data semantics and consumer-owned financial policy?
- Which distribution and compatibility requirements matter to actual consumers, without presupposing a package or service?
