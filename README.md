# Billing

Billing manages one-off, recurring, usage-based, milestone and authorised manual commercial charges, including supplier obligations. It owns commercial assessment, periods, charge runs, corrections, disputes, charge handoffs and reconciliation, independently of invoice issuance, financial recognition or payment settlement. The optional workspace provides operator, finance, administrator and customer journeys; the same server contract is usable headless.

**Status:** repository preparation; no production package or running functionality. The public contract version is 1.0.0-target. Implementers and substitute authors can use [CONTRACT.md](CONTRACT.md) to develop against the intended interfaces. The provider reconciliation register and typed Billing-side ports distinguish published target contracts, compatible development subsets and unpublished dependencies. Operational integration awaits accepted implementation and qualified dependencies; do not install as an operating package yet.

The target is `@nuxt-layers/billing`, a framework-independent service with an optional Nuxt contribution; host supplies authorised scoped PostgreSQL, IAM, qualified Clock, configuration, party, compliance/privacy, audit and logging services. Optional rated, recurring, external-authority, downstream and presentation workflows require the relevant qualified providers. See [capability.json](capability.json) and [infrastructure-requirements.json](infrastructure-requirements.json).

- [Public contract](CONTRACT.md) — integration, operations, behaviour and acceptance.
- [Resources](RESOURCES.md) — architectural authority and provider reconciliation.
- [Contributing](CONTRIBUTING.md) and [AGENTS.md](AGENTS.md) — development process.
- [Toolchain](toolchain.json) — approved intended development baseline.
- [Changelog](CHANGELOG.md) — unreleased changes.
