# Reviews

Reviews lets customers describe and rate genuine experiences with identifiable products, services, sellers and venues. It collects feedback fairly, checks claims against source evidence, screens submissions, publishes and corrects them accountably, handles merchant replies and disputes, and provides review lists and explainable rating summaries.

This repository contains the target contract and declarations only, without implementation or release.

Development is AI-driven and follows the development protocol named in [RESOURCES.md](RESOURCES.md).

## Integration

[CONTRACT.md](CONTRACT.md) is the complete consumer interface: composition, types, operations, permissions, screens, errors, events, degraded behaviour and test substitutes. A framework-independent service is usable without Nuxt; HTTP routes and accessible screens are optional. Native operation needs PostgreSQL, IAM Integration, Configuration, Clock, UUID Generator, Error Normalisation, Content Security, Audit, Logging, Privacy, Legal Compliance, Policy and at least one subject source. Purchase and booking evidence, invited guests, disputes through Moderation, external providers and other modes are optional and depend on interfaces listed under *Outstanding reconciliation* in the contract.

## Repository documents

- [Contract](CONTRACT.md) — public integration surface and acceptance requirements.
- [Capability declaration](capability.json), [infrastructure requirements](infrastructure-requirements.json) and [toolchain](toolchain.json).
- [Resources](RESOURCES.md) — governing architecture, design, providers and standards.
- [Contributing](CONTRIBUTING.md), [agent instructions](AGENTS.md) and [security reporting](SECURITY.md).
- [Changelog](CHANGELOG.md).
