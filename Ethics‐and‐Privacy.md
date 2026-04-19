# Ethics, Privacy & Compliance

**You are not building an LMS. You are building a behavioral surveillance platform. Act accordingly.**

## Data Ownership & Consent

- **Progressive consent** – separate toggles for basic vs. behavioral tracking.
- **Ghost record** – on account deletion, anonymise LRS records (remove email/name, keep UUID for training).
- **Portability** – “Export My Learning DNA” (zip of xAPI JSON) for GDPR/FERPA compliance.

## Bias & Fairness

- **Disparate Impact Ratio (DIR)** – monthly audit. If DIR < 0.8, disable AI recommendations.
- **Explainable AI** – log the evidence snapshot that led to every recommendation.
- **No autonomous high-stakes decisions** – AI flags for instructor review only.

## Data Minimisation

- PII stays in Drupal SQL. LRS stores only UUIDs.
- Raw behavioral logs purged after 12 months, aggregated into “mastery scores”.
- Encryption at rest (AES-256) for MongoDB.

## Worst-Case Breach Protocol

If LRS is leaked:
- Attacker sees behavior for “User 550e…” but no names or emails.
- No financial or medical data is stored.
- Anonymised data cannot be re-identified without access to Drupal database.

## Legal Baselines

- GDPR (right to be forgotten, portability)
- FERPA (educational records)
- COPPA (under-13 consent)
- WCAG 2.2 (accessibility)

## Audit Checklist

- [ ] Can a user delete all their data permanently?
- [ ] Can a user export their learning records in a standard format?
- [ ] Is the LRS physically unable to identify a user without Drupal?
- [ ] Is there a “kill switch” to disable all AI features?