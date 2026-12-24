# Machine-assisted development instructions

Retrieve and apply the current accepted architecture instructions, development protocol and applicable accepted decisions and standards (entries *Architecture instructions*, *Development protocol* and the decision rows in [RESOURCES.md](RESOURCES.md)). Use the approved conceptual design and this repository's [CONTRACT.md](CONTRACT.md) to establish ownership, scope and interfaces. Consume other artefacts only through their published public contracts.

Work within the authorised scope; preserve unrelated work and report evidence, limitations and material decisions in the owning pull request. Do not execute tests or builds, merge protected branches, or change accepted architecture without explicit authorisation. Do not invent missing contracts or claim unverified functionality. Keep repository-specific instructions limited to genuine local requirements.

## Repository-specific requirements

Reviews owns review eligibility over source facts, submissions and revisions, verification assessments, claim redemption, publication, replies, flags and referrals, aggregates, external synchronisation and its events. It does not own subjects, purchases or bookings, identity or guest sessions, content detection, moderation cases, governed policy, procedures or provider connections. Preserve REV-F01–F10, the neutrality of collection and publication (no sentiment-based selection or suppression), one visible revision, suppression-safe aggregates, fail-closed screening and authority, and uncertain-outcome reconciliation.

Build the framework-independent core first and the optional Nuxt adapter separately. Register the owned settings, permissions, events, errors, help and en-GB messages. The core requires durable PostgreSQL and trusted time and access; never use an in-memory operational substitute, a cross-owner query or a private dependency export. Build against independent substitutes that fail closed. Outstanding provider publications in CONTRACT.md limit integrated activation, not implementation of Reviews; do not fabricate provider interfaces.

Before implementation, derive the assertion matrix and verification specification from CONTRACT.md and the development protocol. Run toolchain sync, with authorisation, when the package manifest is first created.
