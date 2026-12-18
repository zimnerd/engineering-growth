# Architecture reading notes

Optional reference for the [Engineering Growth roadmap](../README.md). SwiftUI remains the current focus, and [AI-001](https://github.com/zimnerd/engineering-growth/issues/3) comes next. These notes are not a new course or a commitment to change any system.

[Original reading list](https://x.com/AskYoshik/status/2133575309236810057?s=12). Use the case studies to understand the problem, constraints and trade-offs, not as a checklist of technologies to adopt.

## Three reads to start with

| Read | Takeaway | Practice using synthetic examples |
|---|---|---|
| [Stripe: Designing robust and predictable APIs with idempotency](https://stripe.com/blog/idempotency) | A timeout does not tell the caller whether the operation succeeded. A retry key can identify the same request; it is separate from enforcing the domain rule of at most one effective payout per deed. | Sketch a payout that commits before the caller times out. Show what happens on a retry with the same key and on an independent submission for the same deed. |
| [Google SRE: Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/) | Start with latency, traffic, errors and saturation. An error in a shared service is not automatically proof that a user-facing action failed. | Define one alert for failed shift check-ins and name the signal that distinguishes it from unrelated workspace noise. |
| [Shopify: Deconstructing the Monolith](https://shopify.engineering/deconstructing-monolith-designing-software-maximizes-developer-productivity) | Clear module boundaries do not require independently deployed services. Extract a service only when the benefit justifies running it separately. | Draw boundaries for payouts, notifications and reporting in one app. Name one condition that would justify splitting a module out. |

## First exercise: a one-page payout retry decision note

Write this independently after reading Stripe. Use invented data only.

1. State what the caller knows after a timeout and what the server might already have committed.
2. Separate the request-replay rule from the ledger's one-effective-payout rule. Describe the expected ledger entries and balance after a confirmed reversal.
3. Sketch checks for a lost response after commit, a repeated request, and a separate submission for the same deed. State the expected outcome in each case.
4. Record one trade-off and what evidence would make you revisit the design. AI can ask questions and review the note; it should not write the exercise solution.

Use the other topics in the post when a concrete problem calls for them. For example, reach for postmortems when reviewing an incident, database migration case studies when planning a risky migration, and chaos testing or sharding only when the reliability or capacity problem warrants it. No client data, credentials or internal implementation details belong in this public repo.
