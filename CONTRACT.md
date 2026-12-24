# Billing public contract

| Item | Value |
|---|---|
| Artefact | billing — domain capability, service, framework-independent core with optional Nuxt presentation |
| Package | `@nuxt-layers/billing` |
| Public contract | `1.0.0-target` (compatibility major 1; development package 0.0.0) |
| Status | Target contract for independent implementation and mocks. No package manifest, production implementation, release or verification exists in the baseline repository. |
| Authority | Accepted Billing conceptual design at architecture revision `de36c73ea30f89d5e925d991cdfc10e8079408be`; governing ADRs and standards take precedence. |

This document defines Billing's intended consumer boundary. Normative terms must, must not and may have their ordinary requirements meanings. The numbered references §1–7 retained in the behavioural text refer to the conceptual design sections reproduced or developed here: §1 ownership, §2 lifecycle, §3 interfaces, §4 permissions, §5 settings/host/operations, §6 screens and §7 acceptance. No consumer needs private source. The interface names below are Billing-owned target names, not a declaration of another provider's API.

## Install

Target dependency: `"@nuxt-layers/billing": "github:nuxt-layers/billing#master"`. Use the accepted development revision with the resolved lockfile. Before package implementation, use a separately scoped test substitute implementing this contract; do not attempt to install this empty repository as a package. Node 26.14.0, pnpm 12.25.1; optional Nuxt 4.7.1, Vue 3.5.47, Vue Router 5.6.1. Core uses compiled ESM and declarations, not client-side server imports or Nuxt runtime.

| Entry point | Target exports and usage |
|---|---|
| `@nuxt-layers/billing` | Optional Nuxt layer for routes, components, and resource registration; headless consumers use /server |
| `/contracts` | All public TypeScript types below, validation schemas keyed by operation name, contract version, BILLING_PERMISSIONS, BILLING_ERROR_CATALOGUE, setting and event definitions |
| `/server` | composeBilling and BillingService; server-only composition, resources, task, event and lifecycle handlers |
| `/client` | useBillingClient, transport for HTTP operations only; no service-only functions, caller or database access |
| `/migrations` | Ordered owner migration descriptors and versioned migration runner; operate with separate scoped migration role |
| `/testing` | createBillingTestDouble, isolated fixtures, controllable clock and failure scripting; test-only runtime; refused in operational configuration |
| `/messages`, `/help` | Native audience-scoped release-compatible en-GB resource contributions |

One documented composition call:

```ts
import { composeBilling } from '@nuxt-layers/billing/server'
const billing = await composeBilling({ ...host.billingBindings, presentation: false })
```

Host-owned bindings are the named ports described below. For Nuxt extend the package only for enabled presentation/HTTP integration and supply presentation true with optional basePath; the composition operation registers applicable contributions. Do not write Billing adapters for business rules, SQL, workflows or screens. Total attributable composition ≤50 lines including all provider selection, registration and configuration. Deployment runs migrateBilling using a separate owner migration pool and runtimeRole; the runtime pool never owns the schema, has BYPASSRLS, superuser or migration grants. The migration runner checks ordered IDs/digests and refuses incompatible or modified history; no host writes SQL for Billing. Initialisation validates required resources and reports unavailable selected modes rather than registering operational effects against unqualified providers.

## 1. Purpose and ownership

Billing is an independently consumable domain capability. It serves applications, commercial operators, finance teams, authorised customers and suppliers, and other source owners. The native service works without a payment provider, invoice system or graphical interface.

**BIL-01–06.** Billing owns commercial assessment, periodisation, finalisation, credits and disputes (BIL-01); recurring rating, proration and runs independently of Subscription (BIL-02); attributable supplier charge assessment without fictitious sales orders (BIL-03); commercial adjustments independently of financial/document correction (BIL-04); exactly one native or approved external charge authority per scope (BIL-05); and an optional standard workspace with a complete headless core (BIL-06).

| Responsibility outside Billing | Owner |
|---|---|
| Tariffs, quotes, discounts, coupons, authoritative price/FX and rounding decisions | Pricing |
| Recurring agreements, entitlement, contractual allowances and licensed allocations | Subscription |
| Accepted purchase/sale commitments, amendments and returns | Order |
| Reservation, performance, measured consumption and corrections | Booking, Asset, Logistics, Warehouse, Inventory, Time Attendance and relevant service/resource owners |
| Marketplace seller participation and fee basis; scheme dues eligibility | Marketplace; Membership respectively |
| Real-world counterparties and representation; digital standing and memberships | Party; IAM suite respectively |
| Statutory invoice/credit/debit documents, numbering, supplier invoice capture and delivery | Invoice |
| Financial recognition, journals, receivables, payables, bank reconciliation and settlement balance | Accounting |
| Payment mandates, authorisation, capture, refunds, reversals and payment-provider disputes | Payment Gateway |
| Purchase orchestration | Checkout |
| Applicable legal/tax constraints, approved policy and binding procedure authority | Legal Compliance and designated competent policy/tax source; Workflow for procedure execution |
| Provider connectivity, credentials and callback verification | Integrations |
| Delivery of notices, scheduling and cross-owner transport | Notifications, Scheduler, Message Queue |
| Independent evidence custody, diagnostics and derived analytical reports | Audit, Logging and Reporting respectively |

Billing owns arrangements, billing policies within delegated terms, evidence receipts, period and charge decisions, calculation snapshots, adjustments, disputes, runs, charge handoffs, commercial collection instructions, authority mappings, reconciliation exceptions and their history. It does not own debt collection, financial balances, arbitrary contract editing, source usage measurement, pricing offers or refund execution. A charge is neither a payment request nor evidence of settlement. Hosts select modes and resources; they do not calculate, validate, persist or reconcile charges on Billing's behalf.

Apply the Artefact Definition, Responsibility Boundaries, Information, Persistence, Installation Architecture and applicable governing standards. In particular preserve the authority, composition, independence, policy and tenant boundaries of ADR-0001, 0002, 0006, 0008, 0009, 0011, 0012, 0014–0019 and 0022. The six approved surfaces BIL-S01–06 are defined in §3.

## Settings



Billing declares settings and validates domain meaning; Configuration owns effective setting resolution, governed changes and history. Installation sets allowed ceilings and modes; tenant/entity overrides only within delegated policy and narrower bounds; arrangement rules are versioned business records, not arbitrary user preferences. No account preference can change commercial amounts or scope. Legal constraints and bound agreement prevail over discretionary defaults; incompatible settings hold affected operations. Changes apply prospectively at explicit effective time/revision; preserve snapshots and require reapproval for changed pending effects. Settings are server-visible to authorised roles, never secrets.

| Setting | Type / default | Scope / constraints | Authority and activation |
|---|---|---|---|
| billing.enabled | Boolean / false until provisioned | Installation/tenant | Administrator; readiness gates before enable |
| billing.presentation | Boolean / false | Installation | Host; headless unaffected |
| billing.allowed-modes | Set native/external / native | Installation ceiling | Administrator; external needs approved scope epoch |
| billing.default-zone | IANA zone / UTC | Installation/tenant | Settings manager; arrangement explicitly records effective zone |
| billing.cutoff-lag | Duration / 0 | Tenant/entity, 0–31 days | Manager; terms/legal constraints prevail |
| billing.backbilling-window | Duration / 0 (no automatic back-billing) | Tenant/entity, 0–366 days | Approved policy; longer lawful correction via explicit review |
| billing.approval-thresholds | Currency/direction → exact non-negative amount / no automatic material approval | Tenant/entity | Independently approved; missing threshold requires review |
| billing.collection-mode | none/manual/authorised-provider / none | Tenant/entity | Governed approval; separate source authority always |
| billing.notice-policy | Qualified rule references / no optional notices | Tenant/entity | Required legal notice rules cannot be disabled |
| billing.retention-policy | Required qualified class/jurisdiction rule refs / no default for final evidence | Tenant/entity | Legal/Privacy qualification before activation |
| billing.draft-retention-days | Integer / 30 | 1–90; no unresolved/protected record deletion | Governed settings |
| billing.export-expiry-hours | Integer / 24 | 1–168, narrower legal limits | Governed settings |
| billing.request-limit | Integer / 60 per minute per actor/scope | 1–600; separate worker quotas | Installation ceiling; 429 on excess |
| billing.run-item-limit | Integer / 10000 | 1–100000 per run, chunk ≤200 | Installation/tenant; partition larger runs |
| billing.concurrent-runs | Integer / 2 | 1–20 per tenant; one per overlapping scope/period | Installation ceiling |
| billing.retry-limit | Integer / 8 | 1–20; uncertain external effect read-back first | Installation; bounded exponential backoff 5s–1h |
| billing.reconciliation-interval | Duration / 1h | 5m–24h subject to deadlines | Tenant/entity; schedule revision |
| billing.audit-policy | Qualified evidence-definition refs / governing baseline | Installation/tenant | Cannot weaken required tier |
| billing.provider-binding | Opaque approved connection/feature reference / absent | Scoped external or downstream mode | Authorised manager; Integrations owns secret |



## Host passes


Use provider-neutral public ports and the current governing Composition Standard; no mandatory Nuxt dependency in domain logic, no reciprocal package cycles. Required selected-mode contracts fail closed for affected effects. Missing implementation of a conceptual provider is not evidence of a working integration.

| Dependency or contribution | Public contract / resource | Required or optional / applicability | Inputs, outputs and behaviour when unavailable or failing |
|---|---|---|---|
| Identity, Authentication, Authorisation | standing-query, governance-facts; authentication-assertion, reauthentication; access-decision | Required | Trusted scope/standing, caller and assurance, current decision; deny on absence |
| Clock | current-time, calendar-periods, temporal-arithmetic, temporal-validation, time-zone-interpretation | Required | Qualified instants, intervals and rule provenance; block time-dependent effects |
| Configuration | setting-declaration, effective-settings | Required | Versioned effective values; absent/invalid required values block affected scope |
| Party | party-reference, representation-evidence | Required attributable operation | Qualified counterparties and representation; hold ambiguous attribution |
| Error Normalisation | normalise-error | Required | Source catalogue and safe outcome; unknown remains qualified |
| UUID Generator | generate-uuid, validate-uuid | Required | Owned stable identities; refuse unsafe new identities |
| Audit | evidence-intake, evidence-definition | Required accountable mode | Tier/receipt; enforce required guarantee before effect |
| Logging | diagnostic-intake | Required operational binding | Safe diagnostics; runtime outage degraded, not false business failure |
| Legal Compliance, Privacy | qualified-constraint, hold-instruction, privacy-custodian; disclosure-constraint, retention-coordination | Required applicable protected operations | Qualified law/retention/disclosure; fail closed for affected effect/disclosure |
| Message Queue | message-handoff | Required distributed relay; optional direct-consumption mode | Stable events/transport receipts; local outbox retained on failure |
| Scheduler | schedule-registration, occurrence-dispatch | Required recurring/unattended mode; optional manual mode | Due occurrence and stable dispatch; no new untracked schedule; manual one-off remains possible |
| Pricing | price-decision, quote | Required rated-price mode | Qualified tariff, price, discount, tax/FX certainty; hold missing basis |
| Source domains | Approved source evidence/term contracts | Conditional on selected arrangement | Qualified agreement, usage, fulfilment and correction via host-bound ports or verified source events; hold missing facts |
| Invoice, Accounting, Payment Gateway | invoice-issue, credit-debit-document, document-settlement-status; financial-operation-result, authority-reconciliation; payment-initiation, payment-refund, payment-reconciliation | Optional selected downstream workflow | Independent intents, receipts and reconciliation; absent destination unavailable/pending, native charge unaffected unless binding policy requires |
| Integrations | provider-operation, callback-intake, synchronisation | Required external mode | Verified provider operations/read-back/mapping; no native fallback |
| Workflow | procedure-requirement-evidence, approval-case, approval-outcome | Required if binding procedure selected | Qualified completed procedure; hold on absence |
| Notifications | notice-intake, delivery-status | Required applicable notice mode | Versioned notice and receipt; hold binding effect or retain pending follow-up |
| Reporting | Source contribution; optional report-query | Optional | Native views independent; advanced reports absent |
| Search | source-registration, index-projection | Optional | Safe scoped projection; native list/search by approved fields remains |
| Caching, Observability | Selected cache and signal-intake ports | Optional | Bounded authoritative fallback; redacted metrics; no effect on correctness |
| Storage, Export | file-placement/file-delivery/file-deletion; generate-file | Optional retained files/expanded format | Source export job owns disclosure; unavailable file feature explicitly refused, bounded direct JSON/CSV remains |
| Theme Manager, UI, Help | effective-theme, component-library, contextual-help | Optional presentation | Headless unaffected; enabled GUI uses required visual components; inline essential help remains without Help |

Billing does not directly depend on Subscription, Order, Booking, Membership, Marketplace or usage owners as mandatory imports; those sources supply qualified evidence to its public intake, with selected host bindings declared for any actual direct query. Reciprocal information exchange is not a software dependency. Expose declaration of typed core, HTTP, permissions, settings, source contribution, events, worker handlers, optional presentation, help and messages in a single documented composition operation. Consumer supplies compatible ports, trusted context and scoped resources; no consumer calculation, manual copying of pages or private adapters. Apply ADR-0012 one-call and applicable 50-line capability-specific Nuxt integration ceiling. Required providers must be compatible and actually qualified; unimplemented or insufficient contracts are prerequisites for affected modes, not invented APIs.



### Composition and provider bindings

```ts
export interface AccessResource { scope: Scope; kind: string; id: UUID; owningGroupId: UUID; controller: Ref; creatorPrincipalId?: UUID; purpose: string }
export interface AccessDecision { allowed: boolean; reason: string; requirement?: { minimumLevel: 'aal1'|'aal2'; phishingResistant: boolean; maxAuthenticationAgeSeconds?: number } }
export interface PortRequest { interfaceId: string; action: OperationName; scope: Scope; subject?: Ref; payload: Json; operationId?: UUID; purpose: string; correlationId: string }
export type PortResult = { status: 'qualified'; value: Json; evidence: readonly Ref[]; asOf: Instant; revision: string } | { status: 'denied'|'unavailable'|'unknown'|'unsupported'|'inconsistent'; reason: string; evidence?: readonly Ref[] }
export interface BillingBindings {
  database: import('pg').Pool
  resolveScope(caller: Caller, selection: Scope, purpose: string): Promise<ScopeAuthority | null>
  resolveCaller(event: unknown): Promise<Caller | null>
  decide(caller: Caller, action: string, resource: AccessResource): Promise<AccessDecision>
  clock: TypedQualificationPort<'current-time'|'calendar-periods'|'temporal-arithmetic'|'temporal-validation'|'time-zone-interpretation'>
  configuration: TypedQualificationPort<'setting-declaration'|'effective-settings'>
  party: TypedQualificationPort<'party-reference'|'representation-evidence'>
  audit: TypedQualificationPort<'evidence-intake'|'evidence-definition'>
  logging: TypedQualificationPort<'diagnostic-intake'>
  'legal-compliance': TypedQualificationPort<'qualified-constraint'|'hold-instruction'|'privacy-custodian'>
  privacy: TypedQualificationPort<'disclosure-constraint'|'retention-coordination'>
  'message-queue'?: TypedQualificationPort<'message-handoff'>
  scheduler?: TypedQualificationPort<'schedule-registration'|'occurrence-dispatch'>
  pricing?: TypedQualificationPort<'price-decision'|'quote'>
  invoice?: TypedQualificationPort<'invoice-issue'|'credit-debit-document'|'document-settlement-status'>
  accounting?: TypedQualificationPort<'financial-operation-result'|'authority-reconciliation'>
  'payment-gateway'?: TypedQualificationPort<'payment-initiation'|'payment-refund'|'payment-reconciliation'>
  integrations?: TypedQualificationPort<'provider-operation'|'callback-intake'|'synchronisation'>
  workflow?: TypedQualificationPort<'procedure-requirement-evidence'|'approval-case'|'approval-outcome'>
  notifications?: TypedQualificationPort<'notice-intake'|'delivery-status'>
  reporting?: TypedQualificationPort<'report-query'>
  search?: TypedQualificationPort<'source-registration'|'index-projection'>
  caching?: TypedQualificationPort<'cache-read'|'cache-write'|'cache-invalidation'>
  observability?: TypedQualificationPort<'signal-intake'>
  storage?: TypedQualificationPort<'file-placement'|'file-delivery'|'file-deletion'>
  export?: TypedQualificationPort<'generate-file'>
  'theme-manager'?: TypedQualificationPort<'effective-theme'>
  ui?: TypedQualificationPort<'component-library'>
  help?: TypedQualificationPort<'contextual-help'>
  localisation?: TypedQualificationPort<'translation-request'>
  'source-qualification'?: TypedQualificationPort<'source-qualification'>
  presentation?: boolean
  basePath?: string
}
export type BillingPermission = 'billing.arrangement:read' | 'billing.arrangement:manage' | 'billing.arrangement:approve' | 'billing.evidence:submit' | 'billing.evidence:read' | 'billing.charge:assess' | 'billing.charge:approve' | 'billing.charge:finalise' | 'billing.charge:read' | 'billing.run:manage' | 'billing.run:read' | 'billing.run:execute' | 'billing.adjustment:propose' | 'billing.adjustment:approve' | 'billing.dispute:open' | 'billing.dispute:read' | 'billing.dispute:manage' | 'billing.dispute:resolve' | 'billing.handoff:manage' | 'billing.handoff:read' | 'billing.handoff:receive' | 'billing.collection:request' | 'billing.collection:refund' | 'billing.exception:read' | 'billing.exception:manage' | 'billing.authority:read' | 'billing.authority:manage' | 'billing.authority:approve' | 'billing.settings:read' | 'billing.settings:manage' | 'billing.report:read' | 'billing.export:create' | 'billing.import:manage' | 'billing.import:approve' | 'billing.privacy:execute' | 'billing.operations:read' | 'billing.operations:execute'
export interface PermissionDefinition { name: BillingPermission; description: string; risk: 'low'|'medium'|'high'|'critical'; effect: 'view'|'change' }
export interface BillingResources {
  permissions: readonly PermissionDefinition[]
  settings: readonly SettingDeclaration[]
  routes: readonly { path: string; operations: readonly OperationName[]; helpKey: string }[]
  messages: readonly { locale: string; namespace: 'billing'; keys: readonly string[] }[]
  help: readonly { topic: string; audience: string }[]
  events: readonly BillingEventType[]
  tasks: readonly { name: string; every: string; run(context: RequestContext, occurrence: string): Promise<CommandResult<Operation>> }[]
}
export interface MigrationDescriptor { id: string; digest: string; compatibility: string }
export interface MigrationResult { applied: readonly string[]; schemaVersion: number }
export interface BillingComposition {
  service: BillingService
  resources: BillingResources
  relay(context: RequestContext, checkpoint?: string): Promise<CommandResult<{ checkpoint: string; offered: number; pending: number }>>
  close(): Promise<void>
}
export function composeBilling(bindings: BillingBindings): Promise<BillingComposition>
// /migrations only, not a request-time operation
export const billingMigrations: readonly MigrationDescriptor[]
export function migrateBilling(input: { pool: import('pg').Pool; runtimeRole: string }): Promise<MigrationResult>
export type UuidOutcome<T> = { ok: true; value: T } | { ok: false; error: { source: 'uuid-generator'; revision: string; inputCode: string; outcome: 'rejected'|'failed' } }
export interface IdentifierLibrary { generate(version?: 4|7): UuidOutcome<{text: UUID; bytes: Uint8Array; version: 4|7; variant: 2}>; validate(input: string|Uint8Array, expectedVersion?: 4|7): UuidOutcome<true> }
export interface TestDoubleOptions {
  mode: 'test'
  bindings: Omit<BillingBindings, 'database'>
  identifiers: IdentifierLibrary
  seed?: { arrangements?: readonly Arrangement[]; evidence?: readonly Evidence[]; charges?: readonly Charge[] }
  faults?: readonly { operation: OperationName; stage: 'before-effect'|'after-commit-before-response'|'provider-timeout'|'provider-rejected'|'audit-unavailable'; count: number }[]
}
export function createBillingTestDouble(options: TestDoubleOptions): Promise<BillingComposition>
```

TypedQualificationPort is a Billing-owned boundary for binding and test simulation, not a claimed provider operation. Its request interfaceId must be one of the provider identifiers in the dependency table or declaration below; action, scope and permitted facts correspond to the originating operation. It must return qualified owner evidence, never fabricate a success, caller, price, legal rule, receipt or approval. The value is constrained by the applicable row of the dependency table and the lifecycle rules (for example pricing returns exact Amounts components and provenance, handoffs return StatusReceipt, time returns qualified instant/interval, configuration returns Settings, evidence intake returns independently qualified receipt references). Incomplete or incorrectly shaped values are unavailable, not successful. Where actual provider exports are available the Billing-owned binding implements their public interface; no host-written domain logic. This generic boundary intentionally does not establish an unpublished provider API; exact adapter contracts remain subject to reconciliation. Identity and Authentication qualify resolveCaller; Authorisation qualifies decide. Error Normalisation's root normaliseError and UUID Generator's intended generation/validation are direct library dependencies, not host service implementations. Never substitute an unapproved random identifier implementation or local authorisation in operational mode. The IdentifierLibrary local structural interface is internally bound to the approved UUID direct library by Billing; injected identifiers are test-only, never a host-operated allocation service.


### Binding payload requirements

The following defines the Billing-facing request and result at each binding. These are local structural target types, not exported methods of any other artefact. `PortRequest` fields provide scope, action, subject, operation identity and correlation for every row. A binding must refuse unknown interface IDs and reject unqualified or expired results. A receipt contains a reference to independently authoritative evidence, not just a transport acknowledgement.

```ts
export interface TimeReading { instant: Instant; observedAt: Instant; validUntil: Instant; quality: 'qualified'|'unqualified'; uncertaintyMs: number; provenance: Ref; ruleProvenance?: { runtime: string; nodeVersion?: string; icuVersion?: string | null; tzdbVersion?: string | null; evidence: Ref } }
export interface QualifiedParty { party: Ref; role: 'issuer'|'counterparty'|'payer'|'beneficiary'; representation: Ref; valid: Interval }
export interface PriceBasis { itemKey: string; basis: Basis; quantity: Quantity; direction: Direction; currency: Currency }
export interface PriceDecision {
  price: Ref; valid: Interval; quantity: Quantity; rate: Money; qualifiedAmounts?: Amounts; allowance?: Quantity; rules: readonly Ref[]; expiresAt?: Instant
  rating: { kind: 'fixed'|'unit'|'tiered'|'volume'; bands?: readonly { upTo: Decimal|null; rate: Money }[]; minimum?: Money; maximum?: Money; qualifiedDiscounts: readonly { rule: Ref; amount: Money }[]; applicationOrder: readonly Ref[] }
  tax: { basis: Ref; treatment: 'inclusive'|'exclusive'; components: readonly { kind: string; rate: Decimal; decision: Ref }[]; qualifiedZero: boolean }
  rounding: Ref; fx?: { decision: Ref; sourceCurrency: Currency; targetCurrency: Currency; rate: Decimal; valid: Interval }
}
export interface ConstraintRequest { resource: Ref; operation: OperationName; interval?: Interval; party?: Ref; direction?: Direction; currency?: Currency; facts: readonly Ref[] }
export interface ConstraintDecision { status: 'allowed'|'held'|'forbidden'; constraints: readonly Ref[]; procedureRequired: boolean; noticeRequired: boolean; evidenceTier: 'standard'|'controlled'|'critical'; expiresAt?: Instant }
export interface BillingEvidenceAssertion { assertionId: UUID; subject: Ref; action: OperationName; type: string; version: Revision; outcome: 'attempted'|'denied'|'authorised'|'pending'|'committed'|'failed'; occurredAt: Instant; observedAt: Instant; sourceRevision: Revision; correlationId: string; causationId?: UUID; policy: PolicyRefs; facts: Readonly<Record<string,string|number|boolean>>; references: readonly Ref[] }
export interface BillingEvidenceDefinition { type: string; version: Revision; families: readonly number[]; risk: PermissionDefinition['risk']; tier: 'standard'|'controlled'|'critical'; purpose: string; classification: string; retentionClass: string; policy: Ref; effectiveFrom: Instant; effectiveUntil?: Instant; allowedActors: readonly ('human'|'service'|'delegated'|'automated'|'anonymous'|'unknown')[]; allowedOutcomes: readonly BillingEvidenceAssertion['outcome'][]; fields: readonly { name: string; type: 'boolean'|'integer'|'token'|'string'|'instant'|'decimal'; required: boolean; classification: string }[]; coverageMethod: 'none'|'sequence'|'manifest' }
export interface EvidenceReceipt { source: Ref; assertionId: UUID; tier: 'standard'|'controlled'|'critical'; state: 'pending'|'accepted'|'confirmed'|'rejected'|'unknown'; receipt?: Ref; coverage: 'complete'|'partial'|'unknown' }
export interface DestinationIntent { id: UUID; subject: Ref; snapshotDigest: string; direction: Direction; parties: readonly Ref[]; amount: Amounts; purpose: string; authority: readonly Ref[]; period: Interval; original?: Ref }
export interface PaymentIntent { id: UUID; subject: Ref; snapshotDigest: string; amount: Money; merchantOrPayee: Ref; payerAuthority: Ref; balanceEvidence: Ref; purpose: 'collection'|'refund' }
export interface SourceQualification { source: Ref; arrangement: Ref; itemKey: string; interval: Interval; purpose: string; basis: Basis; proposedTerms?: Terms; requiredFacts: readonly ('agreement'|'evidence'|'allowance'|'fx'|'tax'|'fixed-price-authority')[] }
export interface SourceFacts { source: Ref; agreement: Ref; agreementValidity: Interval; agreementState: 'accepted'|'suspended'|'ended'|'unknown'; qualifiedParties: readonly Ref[]; direction: Direction; evidence: readonly EvidenceInput[]; price?: Ref; fixedDecision?: PriceDecision; allowance?: Ref; coverage: 'complete'|'partial'|'unknown' }
export interface ScheduleBinding { arrangement: Ref; rule: PeriodRule; effective: Interval; occurrenceKey: string }
export interface HandoffQuery { intentId: UUID; subject: Ref; snapshotDigest: string; externalRefs: readonly Ref[] }
export interface NoticeIntent { id: UUID; subject: Ref; template: Ref; recipient: Ref; requiredBy?: Instant; parameters: Readonly<Record<string,Json>> }
export interface FileIntent { job: Ref; format: 'json'|'csv'; purpose: string; contentDigest: string; size: number; expiry: Instant; bytes: Uint8Array; dataRegion: string; owningGroupId: UUID }
export interface BindingShapes {
  'current-time': { input: {}; output: TimeReading }
  'calendar-periods': { input: { rule: PeriodRule; interval: Interval }; output: readonly Interval[] }
  'temporal-arithmetic': { input: { interval: Interval; seconds: number; zone: string }; output: Interval }
  'temporal-validation': { input: { instant: Instant; zone: string }; output: { valid: boolean } }
  'time-zone-interpretation': { input: { civil: string; zone: string; gapRule: string; foldRule: string }; output: TimeReading }
  'setting-declaration': { input: { declarations: BillingResources['settings'] }; output: { receipt: Ref } }
  'effective-settings': { input: { keys: readonly SettingKey[]; change?: { expectedRevision: Revision; effectiveAt: Instant; values: Partial<SettingValues>; justification: string; approvals?: readonly Ref[] }; changeRef?: Ref }; output: { settings: Settings; change?: { reference: Ref; state: 'pending'|'applied'|'rejected'|'unknown' } } }
  'party-reference': { input: { party: Ref; role: QualifiedParty['role']; at: Instant }; output: QualifiedParty }
  'representation-evidence': { input: { party: Ref; representative: Ref; at: Instant }; output: QualifiedParty }
  'evidence-definition': { input: { definitions: readonly BillingEvidenceDefinition[]; revision: Revision }; output: { receipt: Ref } }
  'evidence-intake': { input: { assertion: BillingEvidenceAssertion; tier: EvidenceReceipt['tier']; fingerprint: string; mode: 'submit'|'reconcile'; policy: readonly Ref[] }; output: EvidenceReceipt }
  'diagnostic-intake': { input: { code: string; stage: string; severity: 'debug'|'info'|'warn'|'error'|'critical'; elapsedMs?: number; count?: number; error?: PublicError }; output: { receipt?: Ref; state: 'accepted'|'pending'|'unknown' } }
  'qualified-constraint': { input: ConstraintRequest; output: ConstraintDecision }
  'hold-instruction': { input: { resource: Ref }; output: readonly DispositionInstruction[] }
  'privacy-custodian': { input: DispositionStatus; output: { receipt: Ref } }
  'disclosure-constraint': { input: ConstraintRequest & { fields: readonly string[] }; output: { permittedFields: readonly string[]; policy: Ref } }
  'retention-coordination': { input: ConstraintRequest; output: { rule: Ref; disposeAfter?: Instant; held: boolean } }
  'message-handoff': { input: EventEnvelope; output: { receipt: Ref; state: 'accepted'|'unknown' } }
  'schedule-registration': { input: ScheduleBinding; output: { schedule: Ref } }
  'occurrence-dispatch': { input: { schedule: Ref; occurrenceKey: string; dueAt: Instant }; output: { receipt: Ref } }
  'price-decision': { input: PriceBasis; output: PriceDecision }
  'quote': { input: PriceBasis & { quote: Ref }; output: PriceDecision }
  'invoice-issue': { input: DestinationIntent; output: StatusReceipt }
  'credit-debit-document': { input: DestinationIntent & { original: Ref }; output: StatusReceipt }
  'document-settlement-status': { input: HandoffQuery; output: StatusReceipt }
  'financial-operation-result': { input: DestinationIntent; output: StatusReceipt }
  'authority-reconciliation': { input: HandoffQuery; output: StatusReceipt }
  'payment-initiation': { input: PaymentIntent; output: StatusReceipt }
  'payment-refund': { input: PaymentIntent; output: StatusReceipt }
  'payment-reconciliation': { input: HandoffQuery; output: StatusReceipt }
  'provider-operation': { input: { provider: Ref; operation: OperationName; intent: Ref; originalKey: string; snapshotDigest: string }; output: { receipt: Ref; state: EffectState; subject?: Ref; features: readonly string[] } }
  'callback-intake': { input: { provider: Ref; receipt: Ref; originalKey: string }; output: StatusReceipt }
  'synchronisation': { input: { provider: Ref; cutoff: Instant; checkpoint?: string }; output: { coverage: Qualified<Interval>; receipts: readonly Ref[]; checkpoint: string } }
  'procedure-requirement-evidence': { input: ConstraintRequest; output: { required: boolean; procedure?: Ref; completion?: Ref } }
  'approval-case': { input: { action: OperationName; subject: Ref; snapshotDigest: string; expiresAt: Instant }; output: { case: Ref } }
  'approval-outcome': { input: { case: Ref; snapshotDigest: string }; output: { decision: 'approved'|'rejected'|'pending'; approvals: readonly Approval[] } }
  'notice-intake': { input: NoticeIntent; output: { notice: Ref; receipt: Ref } }
  'delivery-status': { input: { notice: Ref }; output: { state: 'pending'|'delivered'|'failed'|'unknown'; observedAt: Instant; receipt?: Ref } }
  'report-query': { input: SummaryQuery; output: Qualified<Summary> }
  'source-registration': { input: { source: 'billing'; fields: readonly string[] }; output: { receipt: Ref } }
  'index-projection': { input: { subject: Ref; description?: string; withdrawn: boolean }; output: { receipt: Ref } }
  'cache-read': { input: { key: string; revision: string }; output: { hit: boolean; summary?: Qualified<Summary> } }
  'cache-write': { input: { key: string; summary: Qualified<Summary>; ttlSeconds: number }; output: { accepted: boolean } }
  'cache-invalidation': { input: { key: string }; output: { accepted: boolean } }
  'signal-intake': { input: { code: string; count?: number; elapsedMs?: number; observedAt: Instant }; output: { receipt?: Ref } }
  'file-placement': { input: FileIntent; output: { file: Ref; receipt: Ref } }
  'file-delivery': { input: { job: Ref; file: Ref; purpose: string }; output: { bytes: Uint8Array; size: number; sha256: string; contentType: 'application/json'|'text/csv'; file: Ref; receipt: Ref } }
  'file-deletion': { input: { job: Ref; file: Ref }; output: { receipt: Ref } }
  'generate-file': { input: { job: Ref; format: string; source: Ref }; output: { file: Ref; receipt: Ref } }
  'effective-theme': { input: { locale: string }; output: { theme: Ref } }
  'component-library': { input: { names: readonly ('UiWorkspace'|'UiNavigation'|'UiSurface'|'UiTable'|'UiBadge'|'UiAlert'|'UiButton'|'UiInput'|'UiSelectMenu'|'UiAdaptiveRow'|'UiEmptyState')[] }; output: { available: boolean; revision: string } }
  'contextual-help': { input: { topic: string; locale: string; audience: string }; output: { resource: Ref } }
  'translation-request': { input: { source: Ref; locale: string }; output: { approvedVariant: Ref } }
  'source-qualification': { input: SourceQualification; output: SourceFacts }
}
export type BindingId = keyof BindingShapes
export interface TypedQualificationPort<K extends BindingId> {
  qualify<I extends K>(request: Omit<PortRequest, 'interfaceId'|'payload'> & {
    interfaceId: I; payload: BindingShapes[I]['input']
  }): Promise<
    | { status: 'qualified'; value: BindingShapes[I]['output']; evidence: readonly Ref[]; asOf: Instant; revision: string }
    | Exclude<PortResult, { status: 'qualified' }>
  >
}
```

Use the typed qualification shape for each provider's own declared interface IDs. Cache bindings use cache-read/write/invalidation; source-qualification is an explicit consumer-owned input adapter for selected source owners, not a separate capability. Storage handles bytes through its actual StorageService; the file metadata and receipt shapes above cannot replace its byte-transfer calls. Theme and UI resources are registered through their actual public Nuxt contribution where selected; a positive qualification by itself is not a presentation implementation. Exact provider wrappers must be implemented inside Billing's reusable integration, not by each consumer.

Accounting mapping is concrete at the target boundary: map Billing's source reference to `{ owner:'billing', type:kind, id, version:String(revision), tenantId }`; submit `recordFact` with Accounting's bookId selected by separately qualified entity/book mapping, idempotencyKey derived from the immutable Billing intent/component, correlationId, and payload `{ ownerRef, sourceRevision, predecessor?, occurredAt?, effectiveDate, taxDate?, component, factKind:'billing', amounts:[{amount,currency}], quantities?, partyRef?, evidenceRefs }`. Effective date must be qualified in the accounting entity's civil calendar. Billable and supplier amounts and adjustments retain their direction and signed source components. Do not prescribe ledger postings. Do not include Billing private policy or raw evidence; use permitted opaque evidence references. Accounting returns its CommandResult with separately stated certainty and resulting SourceFact or operation reference; a confirmed fact intake is not posted recognition. Query getSourceStatus for the registered source with accounting.source:submit, or a permitted read grant; compare latestRevision, posting, openItems and reconciliationRequired. Never invent sourceEffectKey or financial balances, never infer settlement from accepted fact intake. Unknown or mismatched mapping holds the Accounting handoff. This is a target-to-target mapping, not accepted integration.


For setting wire values the durations cutoff-lag, backbilling-window and reconciliation-interval are integer seconds (0, 0 and 3600 defaults respectively); other numeric settings use units named in the settings table. Mode set is a duplicate-free array default ['native']; missing approval thresholds require review, not a zero monetary threshold; absent mandatory retention policy is not an empty accepted policy. Reference arrays are immutable, versioned qualified references. provider-binding defaults null. Setting validators reject incorrect/unknown key or unit, duplicates, invalid reference revisions, loosening protected policy, unsafe scope or bounds. The typed declaration maps defaultValue and required to the table; Installation = platform, entity = explicitly qualified group with no inheritance. The owner-supplied validator is always executed at request and activation; settings are not a second local policy store.

Pricing return values are qualified inputs for Billing, not a payable ledger; Billing rates the exact eligible quantity and slices using the authorised schedule, tier/volume rules, date or elapsed proration, allowance, discounts, tax, rounding and currency evidence. Banded rates are ordered by strictly increasing boundary, final null only for open-ended band; volume applies the eligible band to the whole qualified quantity, tiered applies each applicable segment. Do not derive discount, tax or FX from unsupported generic defaults; explicit qualified zero/exempt is distinct from missing. If Pricing returns a qualified exact amount instead of rules, verify exact interval/quantity, currency and revision, then retain its decision and applicable proration basis without reinterpreting its rules. Conflicting or incomplete authority holds the affected calculation. Fixed agreement basis may be used without a Pricing provider only within the approved fixed-price terms and qualified tax/rounding rules; source and legal authority still required. Use the selected source-qualification binding for authoritative fixedDecision (including tax, rounding and FX where applicable) from the qualified agreement or approved tax/price authority; no source can invent a tax decision. Verify evidence authority and exact validity before use. This binding is conditionally mandatory where the source facts cannot already be independently qualified through a verified owner event. Missing required decision holds the assessment.

### Published provider contract reconciliation (normative adapter obligations)

The following mappings are selected against the root contracts observed on 23 December 2026, not against their private implementation. The Billing package owns every transformation and validation shown here. The host selects an already composed owner service or supplies a contract-conformant binding, not a new implementation of commerce or IAM. Portable Billing core depends only on its own structural ports; a Nuxt-specific binding may call documented Nuxt server utilities in an active trusted request. No import of another artefact's private source, storage schema or unexported utilities is allowed.

**IAM.** Identity v1's `getIdentityDirectory().resolveActor(principalId, { consistency: 'strong' })` and `describeGroup(groupId, { consistency: 'strong' })` provide current direct memberships, group tenant and standing. Use `getIdentityAccessGovernance().describeGroup({ groupId, identityId, correlationId })` for qualified governing group and ownership facts. Unknown, paused/restricted or mismatched standing is never a new charge authority; a selected scope is resolved from verified installation and tenant context, verified group ownership, entity Party association and independently granted access. For an existing record use its persisted owningGroupId and controller, not the requesting actor's own group. For a new record or scope-level query use the qualified ScopeAuthority controlling group and stable scope resource identity. Do not create a fictitious group for an accountless counterparty.

Authentication v2 target uses `getAuthenticatedPrincipal(event)` and `requireAuthenticatedPrincipal(event, requirement?)` with `minimumLevel`, `phishingResistant`, `maxAuthenticationAgeSeconds`, and allowed kinds. Map principalId, kind, standing, expiry, authenticatedAt and assurance without increasing the proof. The principal has no implicit tenant, role, group or permission; obtain context from Identity and verified selection. Require ordinary standing and unexpired assertion. A v1 implemented principal may support the compatible person-only subset after explicit qualification; remembered-device AAL2 is not sufficient alone for high or critical Billing decisions. v1 service AAL2 is not human proof; guest/service target v2 assertion fields must be qualified, or the affected action is refused. For critical actions both proof freshness and phishing-resistant proof freshness must satisfy the 900-second floor. No browser value, role name or party ID can establish these facts.

Authorisation v4 uses `authorise({ subject, permission, resource, requestTenantId })`, with subject = verified principalId, kind, authenticatedAt, assurance; resource = `{ type: permission.split(':')[0], id, owningGroupId, creatorPrincipalId?, attributes? }` derived from the owner record or qualified target scope. The type is determined by the operation's *permission*, not by the UI tab or untrusted resource string. Use the exact requestTenantId. Register the expanded Billing permission catalogue via `provideAuthorisationPermissions` at suite composition; no wildcard for high or critical. Require allowed === true and current strong standing, bound procedure and segregation-of-duties where applicable; a returned allowed flag cannot waive Billing's scope, evidence, mode or lifecycle checks. Keep step-up requirements only in permitted responses; generic denial otherwise. Do not map v2 null-assurance service/guest assertions to a fictional human AAL for the v4 API: if the selected verified IAM binding cannot represent and decide the service/guest grant preserving its semantics, that mode fails closed. The currently published IAM Integration root contract is legacy and names the archived organisation and unimplemented common composition. Do not consume those installation instructions or invent a working common adapter; the above contract-owned ports isolate that upstream migration without requiring Billing conceptual changes. Billing does not register or administer IAM grants.

**Clock.** Use the portable `createRequiredClock(provider, settings?)` from `@nuxt-layers/clock/core`; never use the system-bound `now` or construct a browser date to establish due time. The provider supplies now(): string and separate UTC-01 qualification. Clock `read()` gives { instant, source, assurance: 'not-verified' }, not independent assurance; require matching host-provider observation, uncertainty, validUntil and provenance. Clock `isValid('instant', value)`, `isValidTimeZone(zone)`, `periodOf({kind:'date',value}, unit)`, `civilDay`, `add`, `compare`, `intersect`, `intervalLength`, `calendarDifference`, `resolveLocal`, `toInstant`, `toZone` and `transition` are the documented temporal operations. Billing owns recurrence anchors, split rules and eligible proration, never reimplements time-zone interpretation. For the approved first-valid-instant gap rule, use the Clock zone transition boundary rather than assuming Temporal 'compatible' necessarily selects the first valid instant; fold uses 'earlier' or explicit qualified rule. Use provenance of actual selected rule version; serverTimeRuleProvenance/resolveServerLocalWithProvenance on /server are request-bound, not portable worker imports. Where runtime-reported provenance alone is insufficient, hold the effect until a qualified rules reference is supplied. Preserve supplied precision; do not derive trusted chronology from UUID timestamps or use whole-unit difference for exact subunit proration. On CLOCK_INVALID_CONFIG, CLOCK_PROVIDER_UNAVAILABLE, unknown/stale assurance or missing rule evidence hold with BILLING_TIME_UNAVAILABLE; invalid interval/zone maps to BILLING_PERIOD_INVALID. Already authorised historical facts retain original provenance.

**Configuration.** Register the Billing-owned declarations once through `defineConfigurationSetting` from `@nuxt-layers/configuration/contracts`, with owner billing, version 1, explicit schema, asynchronous owner validator, scopes, server visibility, organisational sensitivity, risk, inherits none, default and required semantics; supply declarations at `composeConfiguration` (or documented catalogue provider replaces, not appends, the full host catalogue). Installation maps to platform; tenant scope maps to the matching tenant; commercial entity settings map to an expressly qualified controlling group only if that group represents the exact entity without broadening scope. Configuration has no arbitrary entity scope; do not create a fictitious group, silently inherit a parent setting, use an account scope or create a second settings store. If the selected installation cannot represent an entity override, refuse that override and use only authorised applicable installation/tenant values. Use getConfiguration({ tenantId, groupId?, keys, visibility:'server' }) only after Billing has checked matching scope and permission. Map values, provenance and per-key revisions; definition owner/version and qualification must match. Default/deployment values need no invented persisted change ID. Unverified legacy values, invalid/no required values, stale revision or incompatible owner definition hold affected operations. `getConfigurationChanges().request` is the governed mutation (subject, target, set, expected and justification through its published change contract); preserve returned pending change reference and observe `get`/effective settings, never auto-approve. An approval supplied to Billing does not waive Configuration's actual scope permission, approval digest or pending change. Use qualified current setting revisions in the immutable calculation snapshot; no private Configuration state.

**Error Normalisation and UUID Generator.** The former root exports normaliseError(raw, inputCode, catalogue, context?, disclosure?) and resolveDefinition. Supply an explicitly approved stable Billing input code and trusted schema-1 catalogue; raw error is opaque. Outcome comes from actual durable effect observations; retry advice is not authorisation. Only an authorised safe public projection is returned; map an explicitly permitted field or validated parameter list, never leak the catalogue resolution or diagnostic object. Schema tokens and 256-definition/16-parameter limits apply. UUID Generator's approved stateless design defines generate-uuid(version?:4|7) → {ok:true,value:{text,bytes,version,variant:2}} or {ok:false,error}; validate-uuid(input,expectedVersion?) → {ok:true,value:true} or the same typed failure. The published target root exports are `generateUuid` and `validateUuid`; the Billing-owned allocation binding implements those exact semantics; select v7 for owned record identities and preserve valid imported v4/v7 identifiers, use canonical lowercase UUID and verify scope/existence separately. Entropy/time failure refuses allocation; unique collision is retried boundedly before commitment; retry an existing command with the original operation UUID. No unapproved production fallback.

**Audit v1 target.** The prior development candidate is explicitly incompatible with the new root target. From the published target use Audit<E>.submit(event, assertion), reconcileReceipt(event,{sourceEventId,assertionFingerprint}), catalogue and authorised changeDefinition; source-owned outbox uses /relay createAuditRelay with claim() and checkpoint(claimId, acceptedReceipt). The trusted Audit event is a source workload/actor context; never provide it from a browser. Register Billing evidence definitions under source/owner billing, with non-overlapping versioned effective intervals, protected required inventory, allowed actors/outcomes, family 5/6 for commercial/value effects, 4/7/8/9/10/11/12/13 as appropriate for configuration/disclosure/lifecycle/privacy/compliance/security/integration/control, risk/tier, purpose/classification, retention class, policy reference, bounded field rules and coverage method. No arbitrary fields or raw source record copies. Map each source event to AuditAssertion schemaVersion 1: sourceEventId stable across retries; type, version, action; target {owner:'billing',type,id,revision:String(revision)}; outcome attempted/authorised/pending for pre-effect intent, committed only for durable local completion, denied/failed when qualified; occurrenceTime and observationTime; sourceRevision, correlationId/causationId; only approved bounded facts and references. Source, caller, assurance and scope are resolved by Audit from the qualified producer event, not asserted in payload. Record a separate stable intent assertion and completion assertion for critical effects; neither substitutes for the other. AuditReceipt accepted with matching sourceEventId, evidenceId, sequence and observed receipt is independent custody; pending, uncertain/unavailable or rejection must not checkpoint or claim custody. Reconcile same assertionFingerprint and ID after lost answer; never change it. For a standard action local outbox commitment is required; controlled and critical actions enforce required independent assurance and deadline exactly as policy dictates. Coverage, receipt, admission and integrity are distinct from commercial truth, legal compliance and transport success. The legacy candidate cannot be used as proof of v1 target fidelity.

**Message Queue.** Use documented /server composeMessageQueue result handoff and /outbox source-claim interface. The source claim is a committed immutable Billing event identified by installation/tenant, origin billing, event ID/version, resource and revision; minimise and bind scope/classification, correlation, causation and authorised payload. Only verified committed source claims go to transport; no producer SQL query into queue store. Use the published claim/envelope types when available; the current root document does not give a complete callable type for handoff, so do not infer its parameter order or fields. Enforce the published 256 KiB encoded-claim and 100 matching-subscription ceilings, preserve pending source row on refusal or unknown custody, and reconcile immutable claim before advancing. Acknowledgement is transport custody only; never an Invoice/Accounting/Payment or Audit receipt. Queue has no ordering guarantee; source revision and consumer idempotent transaction enforce causal reconciliation. Direct owner-bound consumption remains independent of transport.

**Accounting.** The concrete mapping in the binding requirements to recordFact and getSourceStatus uses its v1 target, not actual implementation. Bind registered source identity, financial book through qualified scope mapping, exact numeric components and immutable adjustment predecessor. Use Accounting's own allowed typed command and source-specific permissions. An accepted source fact (not journal posting) maps to a handoff accepted observation; posted/corrected confirmed only for the specific mapped recognition revision and component; mismatched or unreconciled source status maps to inconsistent or unknown. No posting, payment, tax return or settlement inference. Use a distinct intent per destination and source snapshot. 

**Storage and export.** The Storage contract exposes server storageFor('billing',{contentTypes:['application/json','text/csv']}) and a scoped StorageService: put(scope,{visibility:'private',contentType,sha256,size,body}), head(scope,key), get(scope,key), remove(scope,key). Supply caller, tenantId, authoritative owning group and permitted dataRegion; Billing verifies release and current permission itself. A retained export file is only ready after put returns a key and verified head/info matches contentType,size,sha256; keep the opaque key and export job metadata in Billing, never construct keys or disclose them. For bytes delivery, get returns info and stream; read within declared bounds and verify digest/size before producing ExportDownloadResult. Remove is idempotent; uncertain put must be reconciled by verified owner evidence or surfaced as unresolved orphan cleanup, never assume success because a retry wrote different bytes. No public bucket, raw provider URL or arbitrary signed download; signed URLs are not the Billing byte-download contract. Disposition removes owner file access immediately; backup deletion guarantees are separately qualified, not assumed. On tenant mismatch/denial refuse without disclosing existence; checksum mismatch holds export; provider failure/unknown retains job and fails closed with BILLING_STORAGE_UNAVAILABLE. No Storage is required for bounded JSON/CSV directly delivered by Billing under the approved mode. Export's extended rendering interface is not published; native formats continue. Storage does not administer permissions or Billing's export record.

**Theme Manager and UI.** Theme Manager's documented effectiveTheme from useThemeRuntime() is the sole token authority. The published Nuxt layer supports import of its presentation.css and /contracts public theme definitions; no private repository/actor/authorisation utility may be imported. Its stored-theme public composition is explicitly blocked. The selected workspace is refused when the required qualified theme integration is absent; a bundled default alone is not proof of operational composition. UI's documented layer and #components imports supply the declared UiWorkspace, UiNavigation, UiSurface, UiAdaptiveRow, UiTable, UiBadge, UiAlert, UiButton, UiInput, UiSelectMenu and UiEmptyState; include shared UI tailwind.css in the Theme Manager pipeline. Billing owns its domain components, not supplied by UI. Exclude protected actions until qualified server decisions, use UiBadge only as passive state display, UiEmptyState only for confirmed empty and retain accessible native semantics for unsupported specialised controls. Core and headless operations never depend on a theme or UI runtime.

### Unpublished and insufficient provider interfaces: closure of the Billing boundary

The rows in the reconciliation register and BindingShapes above define every selected-mode requirement, not proposed changes to provider APIs. For a missing contract, implementation and independent mock authors implement the Billing-side port exactly, including outcome, time, authority, provenance and scope. When the owner publishes its root contract a reusable Billing adapter is implemented against it; if it cannot express any mandatory field or guarantee, the affected selected mode is not operationally eligible. This is an explicit provider-delivery prerequisite and not a missing Billing design decision. No other repository need be changed to implement or mock Billing. Do not use a provider whose contract is only a target as an accepted operational dependency.

For each binding call the following rules apply universally: (1) resolve trusted caller, scope and owning group; (2) validate canonical provider identity, selected mode, permitted purpose and exact required interface; (3) transmit only required typed values and immutable operation/snapshot reference; (4) validate returned revision, observation, expiry, authority, scope and data completeness; (5) retain a durable qualified receipt or pending/unknown outcome; (6) reject mismatched, revoked, malformed, expired, missing or ambiguous evidence and repeat only under identical identity where replay is safe. A payload from another service is not proof of source authorship. Source proof is established by server-bound authenticated producer and owner verification. Read-only fallback is allowed only for authorised historical information and optional reporting/cache/search modes; never for a new commercial or financial effect. Optional means not required to install headless Billing, never optional when a selected workflow depends on it.

Source-domain exchange has no mandatory direct import edge. Subscription supplies agreement and entitlement/allowance/allocation, Order accepted commitments and amendments, Booking reservation/performance/correction, Asset utilisation, Logistics/Warehouse/Inventory custody and consumption, Time Attendance approved time, Marketplace fee basis, Membership dues eligibility and Checkout purchase outcome. Every source submits authenticated receiveEvidence with source owner/kind/id/revision, interval, exact unit/quantity, attestation, quality and immutable correction link; arrangement/basis references bind the qualified agreement and price rules. Billing returns a durable receipt and independently qualified assessment/charge result. Selected source queries use source-qualification, not a provider-named method; source missing/unknown holds the specific item. Subscription or Billing is the sole renewal initiator for each occurrence; historical source corrections are revised facts not a second charge. No producer may set charge state, due amount or approval. Source corrections and downstream receipts are matched to stable owner identity/revision; absence of delivery never implies zero or refusal.

### Dependency reconciliation register

Provider declarations below signify required conceptual interfaces, not successful integration. Version is the compatibility major selected for the declared interface; development and target statuses are explicitly distinguished; unpublished means the root contract was not retrievable (HTTP 404), not that the provider repository does not exist. All required selected-mode capabilities remain prerequisites for operational acceptance.

| Provider | Compatibility and reconciliation |
|---|---|
| identity | v1 development, standing and governance mapping must preserve qualified membership; legacy explicit ports, not shared caller shape. |
| authentication | v2 target for complete scope; v1 development subset only when demonstrably compatible with human proof and standing; reject unavailable service/guest authority. |
| authorisation | v4 development; map existing subject/group decision to exact scope and resource; no permission synthesis. |
| clock | v1 compatibility (1.3 candidate): createClock from /core; qualified Clock semantics required, no unqualified system-clock fallback. |
| configuration | v1; existing startup/setting resolution ports differ from shared shape; use effective values and declarations, reconcile scope and revision. |
| party | Unpublished: Attributable commercial counterparties |
| error-normalisation | 0.1.0 package, schema 1 catalogue/normaliseError from root; preserve explicit outcome/retry, safe projection. |
| uuid-generator | Published target contract 1: Owned identities |
| audit | 1.0.0-target published; earlier incompatible development candidate is not an operational dependency. Typed assertion/receipt/definition and source relay mapping above. |
| logging | Unpublished: Operational diagnostic binding |
| legal-compliance | Unpublished: Qualified legal constraints, preservation and disposition |
| privacy | Unpublished: Protected disclosure and retention |
| message-queue | Development contract /server composeMessageQueue, handoff, /outbox; root lacks full typed callable shape, so only the published semantics are reconciled; retain source checkpoint and distinguish transport acknowledgement. |
| scheduler | Unpublished: Recurring and unattended mode; absence: Manual authorised one-off operations remain; unattended execution unavailable. |
| pricing | Target v1: exact rated-price or quote projection below; absence: Only separately authorised fixed commercial basis; otherwise hold. |
| invoice | Unpublished: Selected invoice workflow; absence: Charge remains locally authoritative; document status unavailable/pending. |
| accounting | 1.0.0-target: recordFact with factKind billing, source owner/id/revision, component, predecessor, amounts/quantities, party and evidence; Accounting derives sourceEffectKey. getSourceStatus by owner/type/id/revision returns independently qualified posting, open items, commitments and reconciliation status. Settlement confirmation needs separately qualified financial evidence. Map Accounting exact target source inputs, not a journal command; verify book/entity authority, components and correction identity; target only, not proven compatible. |
| payment-gateway | Unpublished: Selected collection or refund workflow; absence: Payment/refund unavailable; no effect inferred. |
| integrations | Unpublished: External authority mode; absence: Native scope remains independent; selected external scope held without fallback. |
| workflow | Unpublished: Binding procedure mode; absence: Hold effect when procedure required and unavailable. |
| notifications | Unpublished: Applicable notice mode; absence: Hold binding effects or preserve pending follow-up. |
| reporting | Unpublished: Advanced reports; absence: Native summaries remain available. |
| search | Unpublished: Reusable discovery; absence: Bounded authorised native filters remain. |
| caching | Unpublished: Optional derived summary acceleration; absence: Bounded authoritative reads. |
| observability | Unpublished: Operational metrics integration; absence: Redacted native health remains. |
| storage | Development StorageService, storageFor('billing'), scoped byte placement, validation, delivery and deletion mapping above; owner keeps records. |
| export | Unpublished: Expanded export format; absence: Bounded native JSON/CSV remains. |
| theme-manager | development contract explicitly reports composition blocker; headless only until compatible presentation binding. |
| ui | development increment 1; Nuxt layer and #components, shared Theme Manager tokens; no private component source. |
| help | Unpublished: Optional contextual help; absence: Essential inline instructions and native resource contribution remain. |
| localisation | Unpublished: Qualified legal content translation; absence: Use source-approved variants only; hold if mandatory variant missing. |

Source owners do not need an import edge to Billing: Subscription (agreement, entitlement, allocation and single initiator), Order (accepted obligation/amendment), Booking (reservation and performance), Asset (utilisation), Time Attendance (approved time), Logistics/Warehouse/Inventory (qualified measured delivery, stock or custody), Marketplace (seller fee basis), Membership (eligible dues), Checkout (purchase result) contribute qualified source facts through receiveEvidence and the arrangement basis. Their conceptual declarations were reviewed; their root contracts were not retrievable. Subscription, Checkout and Membership explicitly consume Billing charge-assessment/charge-lifecycle/commercial-evidence as applicable. Booking's declaration names Billing without an interface identifier; reconcile on publication. Invoice, Payment Gateway and Accounting retain destination ownership and send separately qualified receipts. Reporting consumes readReportSource, Policy/Workflow consume authorised getPolicyFacts and procedure evidence; no private joins. Neither Billing nor a mock may assume that the counterpart implements a proposed adapter.

### Infrastructure and operational behaviour

Require durable transactional relational store with scoped owner credentials, exact decimals, isolation, unique constraints, recoverable history and outbox; use governing infrastructure resource declarations. Current declared Docker Desktop resource is application PostgreSQL 18 with owner migration/runtime/diagnostic roles. DB-01 requires owner schema/grants/RLS and logical/PITR recovery evidence; DB-SEARCH-01 applies only if specialised database search selected, not required for bounded native exact filters. UTC-01 qualified time is required through the Clock binding; no direct time-service administration. No direct Temporal, broker, S3, private provider network or infrastructure administration dependency; Scheduler/Workflow/Message Queue own their resource requirements. Optional retained bytes use Storage's approved resource. Infrastructure owner/host provisions resources and installation backup/restore; Billing owns migration, record recovery and reconciliation. No fallback to ephemeral store, test provider or uncatalogued deployment.

Initialise by validating schema/compatible migrations, scoped credentials, required ports, settings, authority epochs, source checkpoints and outstanding operations; refuse affected commands until ready. Health separates installed, configured, enabled, operational, degraded and authorised; expose scoped redacted store/worker/authority readiness, queue depth and oldest age, held counts, time/provider/evidence status, last checkpoint and recovery time. Stop accepting new work on shutdown, persist checkpoints/leases, finish safe local transactions within 30 seconds or abandon lease for retry; never abandon a committed fact. Scheduled activities: due cycles, late-evidence checks, handoff and provider reconciliation, expiry/dispute deadline and notice checks, outbox relay, archive/disposition and export expiry. Stable occurrence key and scope lease prevent overlaps; missed work reconciles from durable checkpoints, not skipped or blindly repeated. Bound worker leases to 5 minutes with renewal and fencing; timeout/cancellation stops uncommitted work only. Scheduler supplies activation, Billing owns outcomes and work state. Backpressure preserves mandatory evidence/outbox; refuse further effects when durable capacity is unsafe. Use jittered bounded retries, quarantine permanent/conflicting inputs, reauthorise protected work and expose operator retry/reconcile/cancel controls. No automatic compensation without separately approved commercial authority.

| Operational concern | Requirement / limit | Failure and recovery behaviour |
|---|---|---|
| Input/response bounds | 1 MiB ordinary command; ≤200 list items; 1000 evidence refs/assessment; bounded strings 4096 characters, external opaque refs 256; import chunks ≤1000 records, export ≤100000 per job | Reject excessive work; larger operations partition, no silent truncation |
| Normal load target | Reference environment with 4 application vCPU, 8 GiB RAM, qualified local store: 100 concurrent users, 1 million historical charges, 20 mixed authorised requests/s; p95 local list/detail ≤500 ms, ordinary local draft/commit ≤1 s excluding independent receipt/provider time | Return pending within 2 s for long work; expose qualified saturation and queue; preserve isolation |
| Run target | 10000 eligible items within 15 min with available qualified local dependencies; progress at least every 30 s; no starving another scope | Chunk and resume; report measured exception/provider wait separately |
| Event/notice relay | Eligible committed outbox offered within 60 s under normal load; alert oldest pending >5 min or stricter evidence deadline | Keep pending durable, bounded retry and reconciliation |
| Availability/recovery | Target 99.9% monthly core availability under provisioned dependency SLA; accepted installation recovery profile target RPO ≤15 min, RTO ≤4 h; local committed transaction durability; never assert zero loss across disaster restore | Restore independently, check integrity and source/remote gaps before re-enabling; expose unreconciled coverage; no duplicate effects |
| Compatibility | Version public operations, event/model/catalogue and snapshot semantics; additive changes by default, approved migration for breaking changes | Preserve historic calculation/readability; staged compatible migration and rollback only where safe, no destructive silent upgrade |

Metrics: latency, throughput, saturation, run completion/age, held/duplicate/unbilled coverage, handoff/unknown and retry age, outbox lag, audit capture deadline, provider mode and readiness, migration and recovery status; no confidential amounts in operational telemetry. No global tenant monitoring data exposed to ordinary customer. Apply operational and source ownership distinctions during maintenance, recovery and upgrades.

## Client and server functions


Expose all intended operations via the owning server-side typed contract, independent of HTTP, plus optional presentation. Public interface identifiers are conceptual, not claims of implemented exports. The six approved surfaces are BIL-S01 commercial evidence intake; S02 charge management; S03 financial handoff; S04 lifecycle and reconciliation; S05 queries/reporting; S06 events and operational integration. Preserve discovery identifiers charge-assessment, charge-lifecycle, billing-run, charge-dispute and charge-history.



### Public TypeScript definitions

All records are immutable JSON-compatible values unless otherwise specified. The byte-transfer and migration interfaces use native binary/server-only values; they are never serialised into generic JSON payloads. UUID, Instant, Decimal, Currency and opaque references are validated string aliases, not coercions. Decimal is canonical base-10, no exponent or leading plus, no floating-point conversion; Instant is RFC 3339 UTC, revision positive safe integer. Optional fields are omitted, never undefined on the wire. Null is used only for an explicitly unknown fact; never treat null as zero. References are identities, not authority.

```ts
export type UUID = string
export type Instant = string
export type Decimal = string
export type Currency = string
export type Revision = number
export type Direction = 'customer' | 'supplier'
export type Json = null | boolean | number | string | readonly Json[] | { readonly [key: string]: Json }
export interface Scope { installationId: UUID; tenantId: UUID; entityId: UUID }
export interface Ref { owner: string; kind: string; id: string; scope: Scope; revision?: Revision }
export interface Interval { start: Instant; end: Instant }
export interface Money { amount: Decimal; currency: Currency; scale: number; rounding: Ref }
export interface Quantity { amount: Decimal; unit: string; precision: number }
export interface Amounts { subtotal: Money; discounts: Money; net: Money; tax: readonly { kind: string; amount: Money; decision: Ref }[]; gross: Money; treatment: 'inclusive' | 'exclusive'; rounding: Ref; fx?: Ref }
export interface Caller { installationId: UUID; tenantId: UUID; subjectId: UUID | null; kind: 'person' | 'service' | 'guest'; assurance: { level: 'aal1' | 'aal2' | null; phishingResistant: boolean; authenticatedAt: Instant; phishingResistantAt?: Instant }; standing: 'allowed' | 'restricted' | 'unknown'; expiresAt: Instant; assertionRef: Ref; service?: { owningGroupId: UUID; audience: string; credentialRef: Ref }; guest?: { eligibilityRef: Ref; owningGroupId: UUID; purpose: string; resourceRef: Ref; permittedOperations: readonly OperationName[] } }
export interface ScopeAuthority { scope: Scope; controllingGroupId: UUID; controller: Ref; contextKind: 'tenant'|'organisation'|'group'|'personal'; standingRef: Ref; entityParty: Ref; verifiedAt: Instant }
export interface RequestContext { event: unknown; scope: Scope; purpose: string; correlationId: string; deadline?: Instant; signal?: AbortSignal }
export interface Approval { reference: Ref; action: OperationName; scope: Scope; revision: Revision; snapshotDigest: string; actor: Ref; expiresAt: Instant; procedure?: Ref }
export interface Command<P> { operationKey: string; payload: P; approvals?: readonly Approval[] }
export interface Versioned { id: UUID; expectedRevision: Revision }
export interface Reasoned extends Versioned { reason: string }
export interface ReadId { id: UUID; revision?: Revision }
export interface PageQuery { limit?: number; cursor?: string; state?: string; party?: Ref; arrangementId?: UUID; interval?: Interval; direction?: Direction; currency?: Currency; source?: Ref; reference?: string; text?: string; sort?: 'effective-time' | 'recorded-time' | 'amount'; order?: 'asc' | 'desc' }
export type Projection<T> = T extends readonly (infer U)[] ? readonly Projection<U>[] : T extends object ? { readonly [K in keyof T]?: Projection<T[K]> } : T
export type Qualified<T> = { asOf: Instant; revision: Revision; freshness: 'current'|'stale'|'unknown'; missing: readonly string[] } & (
  | { coverage: 'complete'; disclosure: 'full'; value: T }
  | { coverage: 'complete'|'partial'; disclosure: 'minimised'|'redacted'; value: Projection<T> }
  | { coverage: 'partial'; disclosure: 'full'; value: T }
  | { coverage: 'unknown'; disclosure: 'unknown'; value: null }
)
export interface Page<T> { items: readonly T[]; nextCursor: string | null; consistencyPoint: string }
export interface RecordBase<S extends string> { id: UUID; scope: Scope; owningGroupId: UUID; revision: Revision; controller: Ref; initiator: Ref; recordedAt: Instant; effectiveAt?: Instant; classification: string; state: S }
export type PolicyRefs = readonly Ref[]
export interface PeriodRule { cadence: 'once' | 'daily' | 'weekly' | 'monthly' | 'quarterly' | 'annual' | 'milestone' | 'usage-window'; anchor: string; zone: string; anchorType: 'calendar' | 'agreement'; charging: 'advance' | 'arrears'; proration: 'civil-days' | 'elapsed'; initiator: 'billing' | 'source'; cutoffLagSeconds: number; gapRule?: 'next-valid' | 'reject'; foldRule?: 'earlier' | 'later' | 'reject' }
export interface RatedItem { key: string; sourceKind: string; unit: string; price: { kind: 'qualified-price'; ref: Ref } | { kind: 'fixed'; amount: Money; authority: Ref }; eligibleEvidence: readonly string[]; allowance?: Ref }
export interface Terms { issuer: Ref; counterparty: Ref; payer?: Ref; beneficiary?: Ref; agreement: Ref; representation: readonly Ref[]; direction: Direction; items: readonly RatedItem[]; currency: Currency; tax: Ref; validFrom: Instant; validTo?: Instant; period: PeriodRule; correctionPolicy: PolicyRefs; approvalPolicy: PolicyRefs; handoffPolicy: PolicyRefs; collectionPolicy: PolicyRefs; noticePolicy: PolicyRefs }
export interface Arrangement extends RecordBase<'draft'|'active'|'suspended'|'ended'> { terms: Terms; nextOccurrence: Qualified<Instant | null>; history: readonly Ref[] }
export interface EvidenceInput { source: Ref; observed: Interval; effective: Interval; quantity: Quantity; quality: 'verified'|'estimated'|'incomplete'|'contradictory'; correctionOf?: Ref; arrangementId: UUID; itemKey: string; attestation: Ref; disclosure: PolicyRefs }
export interface Evidence extends RecordBase<'received'|'accepted'|'held'|'rejected'|'superseded'> { evidence: EvidenceInput; digest: string; reason?: string }
export interface Basis { arrangementId: UUID; arrangementRevision: Revision; occurrence: string; period: Interval; evidenceRefs: readonly Ref[]; manualAuthority?: Ref }
export interface CalculationStep { kind: string; input: readonly Decimal[]; output: Decimal; rule: Ref }
export interface CalculationLine { itemKey: string; interval: Interval; evidence: readonly Ref[]; quantity: Quantity; price: Ref; termsRevision: Revision; amount: Amounts; steps: readonly CalculationStep[] }
export interface Calculation { obligationKey: string; basis: Basis; sources: readonly Ref[]; lines: readonly CalculationLine[]; steps: readonly CalculationStep[]; amount: Amounts; warnings: readonly string[]; missing: readonly string[]; digest: string; expiresAt?: Instant; estimated: boolean }
export interface Assessment extends RecordBase<'proposed'|'calculated'|'held'|'rejected'|'approved'|'cancelled'|'finalised'> { calculation: Calculation | null; approvals: readonly Ref[]; charge?: Ref }
export interface Charge extends RecordBase<'finalised'|'adjusted'> { assessment: Ref; period: Interval; itemKey: string; direction: Direction; amount: Amounts; original?: Ref; finalisedAt: Instant; authorityEpoch: Revision; explanation: Calculation | null; adjustments: readonly Ref[]; handoffs: readonly Ref[] }
export interface ItemResult { obligationKey: string; state: 'eligible'|'held'|'failed'|'committed'|'skipped'|'cancelled'; subject?: Ref; reason?: string }
export interface Run extends RecordBase<'scheduled'|'collecting'|'calculating'|'reviewing'|'held'|'finalising'|'completed'|'partial'|'cancelled'> { occurrence: string; periods: readonly Interval[]; cutoff: Instant; snapshotDigest: string; totals: readonly { direction: Direction; amount: Amounts }[]; counts: { eligible: number; processed: number; held: number; failed: number; remaining: number; skipped: number; cancelled: number }; items: Page<ItemResult> }
export interface Adjustment extends RecordBase<'draft'|'approved'|'rejected'|'applied'> { original: Ref; reason: string; basis: Ref; requestedDelta: Amounts; decision?: Ref; result?: Ref }
export interface Dispute extends RecordBase<'open'|'investigating'|'decision-pending'|'upheld'|'partly-upheld'|'rejected'|'closed'> { charges: readonly Ref[]; claimant: Ref; reason: string; contestedAmount: Money; evidence: readonly Ref[]; investigator?: Ref; decision?: Ref; deadline?: Instant; appealOf?: Ref; remedies: readonly Ref[]; restrictions: PolicyRefs }
export type Destination = 'invoice'|'accounting'|'payment-gateway'
export interface Handoff extends RecordBase<'prepared'|'requested'|'accepted'|'confirmed'|'rejected'|'unknown'|'inconsistent'> { subject: Ref; destination: Destination; intentId: UUID; snapshotDigest: string; requestedAmount?: Money; confirmedAmount?: Money; externalRefs: readonly Ref[]; observedAt?: Instant; attempts: number }
export interface Authority extends RecordBase<'active'|'held'|'read-only'> { mode: 'native'|'external'; epoch: Revision; provider?: Ref; features: readonly string[]; mappings: readonly { local: Ref; remote: Ref }[]; coverage: Qualified<Interval | null>; cutovers: readonly Ref[] }
export interface Cutover extends RecordBase<'prepared'|'approved'|'held'|'active'|'cancelled'> { mode: 'native'|'external'; provider?: Ref; cutoff: Instant; mappings: readonly { local: Ref; remote: Ref }[]; coverage: Qualified<Interval | null>; snapshotDigest: string }
export interface ExceptionRecord extends RecordBase<'open'|'investigating'|'resolved'|'accepted-exception'> { subject: Ref; kind: string; expected: Json; observed: Json; responsibleOwner: string; deadline?: Instant; disposition?: Ref }
export type EffectState = 'rejected'|'held'|'accepted'|'pending'|'completed'|'externally-confirmed'|'unknown'|'inconsistent'|'cancelled'
export type Certainty = 'not-committed'|'committed'|'uncertain'|'unknown'
export interface PublicError { schemaVersion: 1; code: string; category: 'invalid'|'unauthenticated'|'forbidden'|'not_found'|'conflict'|'throttled'|'unavailable'|'internal'|'unclassified'; outcome: 'rejected'|'failed'|'cancelled'|'timed_out'|'uncertain'|'unknown'|'not_committed'|'committed'; messageKey: string; correlationId: string; retry: 'no'|'conditional'|'unknown'; parameters?: Readonly<Record<string,string|number|boolean>> }
export interface Operation { id: UUID; subject?: Ref; state: EffectState; certainty: Certainty; attempts: number; progress?: { completed: number; total: number | null }; deadline?: Instant; errors: readonly PublicError[]; statusUrl?: string }
export interface CommandResult<T> { operation: Operation; result?: Qualified<T> }
export type QueryResult<T> = { ok: true; data: Qualified<T> } | { ok: false; error: PublicError }
export interface SummaryQuery { interval: Interval; direction?: Direction; currency?: Currency; groupBy: readonly ('scope'|'arrangement'|'counterparty'|'item'|'source'|'period'|'currency'|'direction'|'mode'|'state')[]; bucket?: 'day'|'week'|'month'|'quarter'|'year' }
export interface Summary { query: SummaryQuery; rows: readonly { dimensions: Readonly<Record<string,string>>; measure: string; count?: number; amount?: Money; denominator?: number; cutoff: Instant }[] }
export type SettingKey = 'billing.enabled'|'billing.presentation'|'billing.allowed-modes'|'billing.default-zone'|'billing.cutoff-lag'|'billing.backbilling-window'|'billing.approval-thresholds'|'billing.collection-mode'|'billing.notice-policy'|'billing.retention-policy'|'billing.draft-retention-days'|'billing.export-expiry-hours'|'billing.request-limit'|'billing.run-item-limit'|'billing.concurrent-runs'|'billing.retry-limit'|'billing.reconciliation-interval'|'billing.audit-policy'|'billing.provider-binding'
export interface SettingValues {
  'billing.enabled': boolean
  'billing.presentation': boolean
  'billing.allowed-modes': readonly ('native'|'external')[]
  'billing.default-zone': string
  'billing.cutoff-lag': number
  'billing.backbilling-window': number
  'billing.approval-thresholds': readonly { currency: Currency; direction: Direction; amount: Decimal }[]
  'billing.collection-mode': 'none'|'manual'|'authorised-provider'
  'billing.notice-policy': PolicyRefs
  'billing.retention-policy': PolicyRefs
  'billing.draft-retention-days': number
  'billing.export-expiry-hours': number
  'billing.request-limit': number
  'billing.run-item-limit': number
  'billing.concurrent-runs': number
  'billing.retry-limit': number
  'billing.reconciliation-interval': number
  'billing.audit-policy': PolicyRefs
  'billing.provider-binding': Ref|null
}
export interface SettingDeclaration { key: SettingKey; owner: 'billing'; version: Revision; scopes: readonly ('platform'|'tenant'|'group')[]; visibility: 'server'; sensitivity: 'organisational'; risk: PermissionDefinition['risk']; defaultValue: Json; required: boolean; inherits: 'none'; validate(value: Json): Promise<boolean> }
export interface SettingProvenance { origin: 'default'|'deployment'|'platform'|'tenant'|'group'; definitionVersion: Revision; changeRef?: Ref; effectiveAt?: Instant; qualification: 'qualified'|'unverified' }
export interface Settings { values: Partial<SettingValues>; provenance: Partial<Record<SettingKey,SettingProvenance>>; revision: Revision }
export type ExportDownloadResult =
  | { ok: true; bytes: Uint8Array; contentType: 'application/json'|'text/csv'; filename: string; asOf: Instant; expiresAt: Instant }
  | { ok: false; error: PublicError }
export interface ExportJob extends RecordBase<'pending'|'completed'|'held'|'failed'|'expired'|'cancelled'> { coverage: Qualified<number>; format: 'json'|'csv'; expiresAt?: Instant; file?: Ref }
export interface ImportManifest { schemaVersion: 1; scope: Scope; digest: string; records: readonly { kind: string; id: UUID; revision: Revision; record: Json }[] }
export interface ImportJob extends RecordBase<'staged'|'held'|'applying'|'completed'|'failed'|'cancelled'> { digest: string; coverage: Qualified<number>; findings: readonly { record?: Ref; reason: string; severity: 'warning'|'error' }[] }
export interface Health { installed: boolean; configured: boolean; enabled: boolean; operational: boolean; degraded: boolean; authorised: boolean; dependencies: readonly { name: string; status: 'ready'|'unavailable'|'unknown'; asOf?: Instant }[]; queueDepth: number; oldestPending?: Instant; heldCount: number; checkpoint?: string; recoveredAt?: Instant }
export type BillingEventType = 'billing.arrangement.created' | 'billing.arrangement.revised' | 'billing.arrangement.approved' | 'billing.arrangement.suspended' | 'billing.arrangement.resumed' | 'billing.arrangement.ended' | 'billing.evidence.accepted' | 'billing.evidence.held' | 'billing.evidence.rejected' | 'billing.evidence.superseded' | 'billing.charge.assessed' | 'billing.charge.held' | 'billing.charge.approved' | 'billing.charge.finalised' | 'billing.charge.adjusted' | 'billing.run.started' | 'billing.run.completed' | 'billing.run.partially-failed' | 'billing.run.cancelled' | 'billing.adjustment.approved' | 'billing.adjustment.rejected' | 'billing.adjustment.applied' | 'billing.dispute.opened' | 'billing.dispute.decided' | 'billing.dispute.appealed' | 'billing.dispute.closed' | 'billing.handoff.requested' | 'billing.handoff.status-changed' | 'billing.collection.requested' | 'billing.refund.requested' | 'billing.provider-authority.changed' | 'billing.reconciliation.exception' | 'billing.reconciliation.resolved' | 'billing.settings.changed' | 'billing.operation.completed' | 'billing.operation.failed'
export interface EventEnvelope { schemaVersion: 1; eventId: UUID; type: BillingEventType; scope: Scope; subject: Ref; occurredAt: Instant; recordedAt: Instant; operationId: UUID; correlationId: string; causationId?: UUID; outcome: EffectState; sources: readonly Ref[]; amounts?: Amounts }
export interface StatusReceipt { owner: Destination; intentId: UUID; snapshotDigest: string; sourceRevision: Revision; observedAt: Instant; coverage: 'complete'|'partial'|'unknown'; state: 'accepted'|'confirmed'|'rejected'|'unknown'|'inconsistent'; externalRefs: readonly Ref[]; amount?: Money; attestation: Ref }
export interface DispositionInstruction { instruction: Ref; subject: Ref; action: 'hold'|'restrict'|'release'|'disclose'|'erase'|'correct'; authority: Ref; effectiveAt: Instant }
export interface DispositionStatus { instruction: Ref; state: 'held'|'pending'|'completed'|'rejected'; evidence: readonly Ref[] }
```

An authorised projection may omit restricted fields (including provenance and amounts); absent restricted fields must not be populated with invented values. Full operator forms use the above shapes; disclosure is the intersection of each field's permission, scope and purpose. The return projection is `Qualified<T>` with withheld fields omitted rather than leaked; a fully disclosed complete value has the exact T shape. Unknown coverage has null value; explicitly denied queries return ok:false, not a successful empty page; consumers must not assume a value when absent. Query errors are discriminated by ok; command errors are contained in operation.errors with actual certainty. Transport interruption before a response is unknown until read-back. Exact command payloads follow.


```ts
export interface BillingService {
  createArrangement(context: RequestContext, input: Command<Terms>): Promise<CommandResult<Arrangement>>
  reviseArrangement(context: RequestContext, input: Command<Versioned & { terms: Terms }>): Promise<CommandResult<Arrangement>>
  activateArrangement(context: RequestContext, input: Command<Versioned>): Promise<CommandResult<Arrangement>>
  suspendArrangement(context: RequestContext, input: Command<Reasoned & { effectiveAt: Instant }>): Promise<CommandResult<Arrangement>>
  resumeArrangement(context: RequestContext, input: Command<Versioned & { effectiveAt: Instant; missedPeriods: 'assess'|'hold' }>): Promise<CommandResult<Arrangement>>
  endArrangement(context: RequestContext, input: Command<Reasoned & { effectiveAt: Instant }>): Promise<CommandResult<Arrangement>>
  listArrangements(context: RequestContext, input: PageQuery): Promise<QueryResult<Page<Arrangement>>>
  getArrangement(context: RequestContext, input: ReadId): Promise<QueryResult<Arrangement>>
  receiveEvidence(context: RequestContext, input: Command<EvidenceInput>): Promise<CommandResult<Evidence>>
  listEvidence(context: RequestContext, input: PageQuery): Promise<QueryResult<Page<Evidence>>>
  getEvidence(context: RequestContext, input: ReadId): Promise<QueryResult<Evidence>>
  previewCharge(context: RequestContext, input: Command<Basis>): Promise<CommandResult<Calculation>>
  assessCharge(context: RequestContext, input: Command<Basis>): Promise<CommandResult<Assessment>>
  approveAssessment(context: RequestContext, input: Command<Versioned & { snapshotDigest: string }>): Promise<CommandResult<Assessment>>
  rejectAssessment(context: RequestContext, input: Command<Reasoned>): Promise<CommandResult<Assessment>>
  cancelAssessment(context: RequestContext, input: Command<Reasoned>): Promise<CommandResult<Assessment>>
  finaliseCharge(context: RequestContext, input: Command<Versioned & { snapshotDigest: string }>): Promise<CommandResult<Charge>>
  listAssessments(context: RequestContext, input: PageQuery): Promise<QueryResult<Page<Assessment>>>
  getAssessment(context: RequestContext, input: ReadId): Promise<QueryResult<Assessment>>
  listCharges(context: RequestContext, input: PageQuery): Promise<QueryResult<Page<Charge>>>
  getCharge(context: RequestContext, input: ReadId): Promise<QueryResult<Charge>>
  createRun(context: RequestContext, input: Command<{ periods: readonly Interval[]; cutoff: Instant; occurrence: string; arrangementIds?: readonly UUID[] }>): Promise<CommandResult<Run>>
  previewRun(context: RequestContext, input: Command<Versioned>): Promise<CommandResult<Run>>
  approveRun(context: RequestContext, input: Command<Versioned & { snapshotDigest: string }>): Promise<CommandResult<Run>>
  finaliseRun(context: RequestContext, input: Command<Versioned & { snapshotDigest: string }>): Promise<CommandResult<Run>>
  cancelRun(context: RequestContext, input: Command<Reasoned>): Promise<CommandResult<Run>>
  retryRun(context: RequestContext, input: Command<Versioned & { obligationKeys: readonly string[] }>): Promise<CommandResult<Run>>
  listRuns(context: RequestContext, input: PageQuery): Promise<QueryResult<Page<Run>>>
  getRun(context: RequestContext, input: ReadId & { itemQuery?: PageQuery }): Promise<QueryResult<Run>>
  proposeAdjustment(context: RequestContext, input: Command<{ original: Ref; reason: string; basis: Ref; requestedDelta: Amounts }>): Promise<CommandResult<Adjustment>>
  decideAdjustment(context: RequestContext, input: Command<Versioned & { decision: 'approve'|'reject'; snapshotDigest: string; reason: string }>): Promise<CommandResult<Adjustment>>
  applyAdjustment(context: RequestContext, input: Command<Versioned>): Promise<CommandResult<Charge>>
  listAdjustments(context: RequestContext, input: PageQuery): Promise<QueryResult<Page<Adjustment>>>
  getAdjustment(context: RequestContext, input: ReadId): Promise<QueryResult<Adjustment>>
  openDispute(context: RequestContext, input: Command<{ charges: readonly Ref[]; lineKeys: readonly string[]; reason: string; contestedAmount: Money; evidence: readonly Ref[] }>): Promise<CommandResult<Dispute>>
  addDisputeEvidence(context: RequestContext, input: Command<Versioned & { evidence: readonly Ref[] }>): Promise<CommandResult<Dispute>>
  assignDispute(context: RequestContext, input: Command<Versioned & { investigator: Ref }>): Promise<CommandResult<Dispute>>
  decideDispute(context: RequestContext, input: Command<Versioned & { decision: 'upheld'|'partly-upheld'|'rejected'; reason: string; remedy?: { original: Ref; delta: Amounts; basis: Ref } }>): Promise<CommandResult<Dispute>>
  appealDispute(context: RequestContext, input: Command<Reasoned & { evidence: readonly Ref[] }>): Promise<CommandResult<Dispute>>
  closeDispute(context: RequestContext, input: Command<Reasoned>): Promise<CommandResult<Dispute>>
  listDisputes(context: RequestContext, input: PageQuery): Promise<QueryResult<Page<Dispute>>>
  getDispute(context: RequestContext, input: ReadId): Promise<QueryResult<Dispute>>
  requestHandoff(context: RequestContext, input: Command<{ snapshot: Ref; destination: 'invoice'|'accounting'; purpose: string }>): Promise<CommandResult<Handoff>>
  requestCollection(context: RequestContext, input: Command<{ charge: Ref; payerAuthority: Ref; outstandingEvidence: Ref; amount: Money }>): Promise<CommandResult<Handoff>>
  requestRefund(context: RequestContext, input: Command<{ remedy: Ref; capturedEvidence: Ref; authority: Ref; amount: Money }>): Promise<CommandResult<Handoff>>
  receiveHandoffStatus(context: RequestContext, input: Command<Versioned & { receipt: StatusReceipt }>): Promise<CommandResult<Handoff>>
  reconcileHandoff(context: RequestContext, input: Command<Versioned & { receipt?: StatusReceipt }>): Promise<CommandResult<Handoff>>
  listHandoffs(context: RequestContext, input: PageQuery): Promise<QueryResult<Page<Handoff>>>
  getHandoff(context: RequestContext, input: ReadId): Promise<QueryResult<Handoff>>
  listExceptions(context: RequestContext, input: PageQuery): Promise<QueryResult<Page<ExceptionRecord>>>
  resolveException(context: RequestContext, input: Command<Reasoned & { correction?: Ref; disposition?: Ref }>): Promise<CommandResult<ExceptionRecord>>
  reconcileScope(context: RequestContext, input: Command<{ interval: Interval; targets: readonly ('evidence'|'charge'|'invoice'|'accounting'|'payment-gateway'|'authority')[] }>): Promise<CommandResult<Page<ExceptionRecord>>>
  getAuthority(context: RequestContext, input: {}): Promise<QueryResult<Authority>>
  prepareCutover(context: RequestContext, input: Command<{ mode: 'native'|'external'; provider?: Ref; cutoff: Instant; mappings: readonly { local: Ref; remote: Ref }[] }>): Promise<CommandResult<Cutover>>
  approveCutover(context: RequestContext, input: Command<Versioned & { snapshotDigest: string }>): Promise<CommandResult<Cutover>>
  activateCutover(context: RequestContext, input: Command<Versioned & { freezeEvidence: Ref; coverageEvidence: Ref }>): Promise<CommandResult<Authority>>
  cancelCutover(context: RequestContext, input: Command<Reasoned & { safeEvidence: Ref }>): Promise<CommandResult<Cutover>>
  getCutover(context: RequestContext, input: ReadId): Promise<QueryResult<Cutover>>
  getSettings(context: RequestContext, input: {}): Promise<QueryResult<Settings>>
  changeSettings(context: RequestContext, input: Command<{ expectedRevision: Revision; effectiveAt: Instant; changes: Partial<SettingValues>; justification: string }>): Promise<CommandResult<Settings>>
  getSummary(context: RequestContext, input: SummaryQuery): Promise<QueryResult<Summary>>
  requestExport(context: RequestContext, input: Command<{ query: SummaryQuery; format: 'json'|'csv'; purpose: string }>): Promise<CommandResult<ExportJob>>
  getExport(context: RequestContext, input: ReadId): Promise<QueryResult<ExportJob>>
  downloadExport(context: RequestContext, input: ReadId): Promise<ExportDownloadResult>
  prepareImport(context: RequestContext, input: Command<ImportManifest>): Promise<CommandResult<ImportJob>>
  getImport(context: RequestContext, input: ReadId): Promise<QueryResult<ImportJob>>
  applyImport(context: RequestContext, input: Command<Versioned & { digest: string; coverageEvidence: Ref }>): Promise<CommandResult<ImportJob>>
  listOperations(context: RequestContext, input: PageQuery & { subjectKind: string }): Promise<QueryResult<Page<Operation>>>
  getOperation(context: RequestContext, input: ReadId): Promise<QueryResult<Operation>>
  cancelOperation(context: RequestContext, input: Command<{ id: UUID; reason: string }>): Promise<CommandResult<Operation>>
  getHealth(context: RequestContext, input: {}): Promise<QueryResult<Health>>
  runDueOccurrence(context: RequestContext, input: Command<{ occurrence: string; schedule: Ref; revision: Revision }>): Promise<CommandResult<Run>>
  executePendingWork(context: RequestContext, input: Command<{ operationId: UUID; lease: Ref }>): Promise<CommandResult<Operation>>
  relayEvents(context: RequestContext, input: Command<{ checkpoint?: string; limit: number }>): Promise<CommandResult<{ checkpoint: string; offered: number; pending: number }>>
  readReportSource(context: RequestContext, input: SummaryQuery & { purpose: string }): Promise<QueryResult<Summary>>
  receiveDispositionInstruction(context: RequestContext, input: Command<DispositionInstruction>): Promise<CommandResult<DispositionStatus>>
  getDispositionStatus(context: RequestContext, input: { instruction: Ref }): Promise<QueryResult<DispositionStatus>>
  getPolicyFacts(context: RequestContext, input: { resource: Ref; action: string }): Promise<QueryResult<{ resource: Ref; facts: Readonly<Record<string,Json>>; provenance: readonly Ref[] }>>
  contributeResources(context: RequestContext, input: { presentation: boolean; basePath?: string }): Promise<BillingResources>
}
export type OperationName = keyof BillingService
// /contracts: immutable source-owned declarations, generated validation schemas
export const BILLING_CONTRACT_VERSION: '1.0.0-target'
export const BILLING_PERMISSIONS: readonly PermissionDefinition[]
export const BILLING_SETTING_DECLARATIONS: readonly SettingDeclaration[]
export const BILLING_EVENT_TYPES: readonly BillingEventType[]
export const BILLING_ERROR_CATALOGUE: import('@nuxt-layers/error-normalisation').Catalogue
export interface ContractSchema { readonly $schema: 'https://json-schema.org/draft/2020-12/schema'; readonly [keyword: string]: Json }
export const BILLING_INPUT_SCHEMAS: Readonly<Record<OperationName,ContractSchema>>
export const BILLING_RESULT_SCHEMAS: Readonly<Record<OperationName,ContractSchema>>
export const BILLING_EVENT_SCHEMA: ContractSchema
```

The declared schemas cover serialisable public payloads and results, not RequestContext, function-valued registrations, native byte streams or host-only ports. For downloadExport the result schema describes safe metadata/error; bytes use the separate binary transport. contributeResources validates presentation/basePath input and serialisable registration metadata; actual setting validator/task callables are server-only. Schema validation does not substitute scope, lifecycle or authority checks. For HTTP, path parameters supply id, If-Match supplies expectedRevision, Idempotency-Key supplies operationKey, JSON body supplies remaining payload and approvals; GET query fields supply the corresponding query input. Scope and caller come from trusted server context rather than body or query. HTTP returns the same envelopes except successful downloadExport, which returns bytes with authorised content type and attachment filename, or normalised error. RequestContext is server-only, constructed from host-owned event and validated scope; never accept a serialised RequestContext from a browser. Preview commands use the same idempotency validation but never reserve an obligation or create a financial effect. Registration is setup-only, not a remote callable command.

### Transport, acknowledgement and error invariants

Each destination receipt binds owner, intentId, snapshotDigest, source revision, independently verified occurrence/observation and authorised amount/currency where relevant. A partial receipt records partial coverage and confirmed component amount but cannot promote the whole handoff to confirmed; state remains accepted or inconsistent/unknown pending reconciliation. A provider receipt is not permission, not a Billing charge and not evidence of a different authority's successful effect. Negative/refund amounts retain their signed commercial meaning; do not net customer/supplier or mixed-currency facts.

Successful downloadExport returns its full typed byte result, never a field-redacted binary buffer. A denied, expired or incomplete job returns ok:false and no bytes. Public errors contain only schema-1 safe projections, the source-qualified outcome and permitted correlation/parameters; internal inputCode is retained only in the source catalogue and diagnostic evidence, not blindly returned to clients.

### Operation semantics and HTTP

Every operation resolves current caller and scope via the server-only bindings; direct callers and HTTP inputs cannot establish standing. All commands receive trusted caller/scope from server context, operation key, purpose, applicable expected revision and typed payload. Approval references bind exact action, scope, revision, amount, actor/initiator, procedure and expiry. Untrusted inputs cannot set authoritative outcome, caller, tenant, policy or receipt. Queries return authorised projections with source version, as-of time, coverage, freshness and qualified downstream status. Command result includes operation ID, subject/revision, state (rejected, held, accepted, pending, completed, externally confirmed, unknown, inconsistent), effect certainty and safe errors. A completed local effect is not remote confirmation. Preview returns calculation and expiry with no reservation or financial side effect. Lists accept allowed filters by state, party, arrangement, interval, direction, currency, source and reference, stable sort by effective/recorded time or amount within currency plus ID; default 50, maximum 200, opaque query/scope-bound cursor; free text only on authorised safe reference/description. Reject unknown filters. Search projections never bypass source checks.

Paths are relative to /api/billing. GET returns 200, committed creation 201, other completed effects 200, durable accepted/pending jobs 202 with operation reference and status URL; validation 400/422, unauthenticated 401, denied 403 or nondisclosing 404, conflict 409, stale precondition 412, limits 429, unavailable 503. Use normalised errors and safe retry guidance; HTTP status alone never establishes effect certainty. All mutations require idempotency key; identical replay returns the original effect or qualified current operation status subject to current disclosure, mismatched input returns conflict. Commands changing a version require If-Match or equivalent expected revision. HTTP is a mapping to identical server decisions, not a privileged alternate route.

| Typed operation | HTTP method and path | Permission | Input → Output |
|---|---|---|---|
| createArrangement | POST /arrangements | billing.arrangement:manage | Terms, parties, source items, authority → draft |
| reviseArrangement | PATCH /arrangements/:id | billing.arrangement:manage | Effective revision and change → revised draft |
| activateArrangement | POST /arrangements/:id/activate | billing.arrangement:approve | Revision, binding approvals → active revision |
| suspendArrangement | POST /arrangements/:id/suspend | billing.arrangement:manage | Effective time/reason → suspended |
| resumeArrangement | POST /arrangements/:id/resume | billing.arrangement:approve | Resume date/missed-period decision → active |
| endArrangement | POST /arrangements/:id/end | billing.arrangement:manage | End date/reason → ended |
| listArrangements | GET /arrangements | billing.arrangement:read | Query → page with permitted cadence, next qualified occurrence/due state and revision; unknown due state explicit |
| getArrangement | GET /arrangements/:id | billing.arrangement:read | ID/revision → view/history |
| receiveEvidence | POST /evidence | billing.evidence:submit | Verified source evidence/revision → receipt |
| listEvidence | GET /evidence | billing.evidence:read | Query → receipts |
| getEvidence | GET /evidence/:id | billing.evidence:read | ID → receipt/lineage |
| previewCharge | POST /assessments/preview | billing.charge:assess | Arrangement, occurrence, source refs → explanation/expiry |
| assessCharge | POST /assessments | billing.charge:assess | Basis, period, snapshot → assessment |
| approveAssessment | POST /assessments/:id/approve | billing.charge:approve | Current snapshot/approval → approved |
| rejectAssessment | POST /assessments/:id/reject | billing.charge:approve | Reason/revision → rejected |
| cancelAssessment | POST /assessments/:id/cancel | billing.charge:assess | Reason/revision → cancelled |
| finaliseCharge | POST /assessments/:id/finalise | billing.charge:finalise | Approved revision and bound authority → charge or pending |
| listAssessments | GET /assessments | billing.charge:assess | Query → page |
| getAssessment | GET /assessments/:id | billing.charge:assess | ID → calculation and status |
| listCharges | GET /charges | billing.charge:read | Query → permitted page |
| getCharge | GET /charges/:id | billing.charge:read | ID/revision → charge, explanation, adjustment and handoff history |
| createRun | POST /runs | billing.run:manage | Scope, periods/cutoff, occurrence → run |
| previewRun | POST /runs/:id/preview | billing.run:manage | Revision → snapshot, totals, exceptions |
| approveRun | POST /runs/:id/approve | billing.charge:approve | Snapshot and procedure evidence → approved items |
| finaliseRun | POST /runs/:id/finalise | billing.charge:finalise | Revision and bound authority → job/run outcome |
| cancelRun | POST /runs/:id/cancel | billing.run:manage | Reason → stopped unfinished items |
| retryRun | POST /runs/:id/retry | billing.run:manage | Selected unresolved items/current authority → resumable job |
| listRuns | GET /runs | billing.run:read | Query → page |
| getRun | GET /runs/:id | billing.run:read | ID, optional bounded item query → progress/counts and permitted paged item results |
| proposeAdjustment | POST /adjustments | billing.adjustment:propose | Original, reason, delta/basis → draft |
| decideAdjustment | POST /adjustments/:id/decision | billing.adjustment:approve | Decision, snapshot, bound procedure → approved/rejected |
| applyAdjustment | POST /adjustments/:id/apply | billing.charge:finalise | Approved revision → immutable delta |
| listAdjustments | GET /adjustments | billing.charge:read | Query → permitted page |
| getAdjustment | GET /adjustments/:id | billing.charge:read | ID → decision and lineage |
| openDispute | POST /disputes | billing.dispute:open | Eligible charge refs, reason, amount, evidence → case |
| addDisputeEvidence | POST /disputes/:id/evidence | billing.dispute:open | Case revision/evidence refs → receipt |
| assignDispute | POST /disputes/:id/assign | billing.dispute:manage | Investigator, revision → assignment |
| decideDispute | POST /disputes/:id/decision | billing.dispute:resolve | Decision and reason/approval → case and proposed remedy |
| appealDispute | POST /disputes/:id/appeal | billing.dispute:open | Qualified appeal basis → linked case |
| closeDispute | POST /disputes/:id/close | billing.dispute:manage | Decision/remedy status → closed or held |
| listDisputes | GET /disputes | billing.dispute:read | Query → scoped page |
| getDispute | GET /disputes/:id | billing.dispute:read | ID → permitted case history |
| requestHandoff | POST /handoffs | billing.handoff:manage | Final snapshot, destination (Invoice/Accounting), purpose → intent |
| requestCollection | POST /collections | billing.collection:request | Charge, payer authority and qualified outstanding amount → payment intent |
| requestRefund | POST /refunds | billing.collection:refund | Approved remedy, captured/refundable evidence → refund intent |
| receiveHandoffStatus | POST /handoffs/:id/receipts | billing.handoff:receive | Authenticated owner status/revision → reconciled observation |
| reconcileHandoff | POST /handoffs/:id/reconcile | billing.handoff:manage | Current receipt or read-back request → qualified status |
| listHandoffs | GET /handoffs | billing.handoff:read | Query → scoped page |
| getHandoff | GET /handoffs/:id | billing.handoff:read | ID → status, receipt and attempts |
| listExceptions | GET /exceptions | billing.exception:read | Query → page |
| resolveException | POST /exceptions/:id/resolve | billing.exception:manage | Verified correction or approved disposition → resolved/held |
| reconcileScope | POST /reconciliation | billing.exception:manage | Scope, interval, targets → job and exception refs |
| getAuthority | GET /authority | billing.authority:read | Scope → mode, epoch, capability/coverage, permitted active or pending cutover references |
| prepareCutover | POST /authority/cutovers | billing.authority:manage | Proposed scope, provider, mapping, cutoff → plan |
| approveCutover | POST /authority/cutovers/:id/approve | billing.authority:approve | Plan/coverage and bound procedure → approved |
| activateCutover | POST /authority/cutovers/:id/activate | billing.authority:manage | Approved plan and confirmed freeze/coverage → epoch or held |
| cancelCutover | POST /authority/cutovers/:id/cancel | billing.authority:manage | Reason and proof safe → cancelled/held |
| getCutover | GET /authority/cutovers/:id | billing.authority:read | ID → progress/history |
| getSettings | GET /settings | billing.settings:read | Scope → effective values/provenance |
| changeSettings | PATCH /settings | billing.settings:manage | Expected revision, changes/approval → governed result |
| getSummary | GET /summary | billing.report:read | Scope, interval, grouping including period buckets → qualified measures, series, denominators, cutoff and coverage |
| requestExport | POST /exports | billing.export:create | Approved query, format/purpose → job |
| getExport | GET /exports/:id | billing.export:create | Job ID → state, coverage, expiry and permitted file metadata |
| downloadExport | GET /exports/:id/content | billing.export:create | Job ID → authorised bytes or expired/held |
| prepareImport | POST /imports | billing.import:manage | Versioned manifest/records → staged validation job |
| getImport | GET /imports/:id | billing.import:manage | Job ID → staged validation and coverage findings |
| applyImport | POST /imports/:id/apply | billing.import:approve | Approved digest, authority/coverage → job |
| listOperations | GET /operations | Corresponding resource read permission for each item; billing.operations:read only for maintenance | Scoped allowed query by subject, state, interval → permitted operation page; no cross-resource disclosure |
| getOperation | GET /operations/:id | Corresponding resource read permission (see below) | ID → scoped state/progress/receipt |
| cancelOperation | POST /operations/:id/cancel | Original command authority | ID, reason → cancelled pending work or committed result |
| getHealth | GET /health | billing.operations:read | Scope → redacted readiness, queues and coverage |
| runDueOccurrence | None; trusted Scheduler port | billing.run:execute | Occurrence/schedule and revision → durable run result |
| executePendingWork | None; trusted worker port | billing.operations:execute | Work reference/lease → progress/qualified effect |
| relayEvents | None; trusted worker port | billing.operations:execute | Bounded checkpoint → dispatch/receipt state |
| readReportSource | None; authorised source contribution | billing.report:read | Projection/query and purpose → versioned page/coverage |
| receiveDispositionInstruction | None; trusted Legal Compliance/Privacy port | billing.privacy:execute | Scoped hold/restriction/disposition instruction, authority and revision → committed receipt or qualified hold |
| getDispositionStatus | None; trusted Legal Compliance/Privacy port | billing.privacy:execute | Instruction identity → scoped status and preservation evidence |
| getPolicyFacts | None; authorised policy contribution | Relevant resource read authority | Resource/action → qualified Billing facts, not access decision |
| contributeResources | None; composition declaration | Not applicable to registration; retrieval scoped | Enabled mode → settings, permissions, help, messages, routes and handlers |

For operation list and status use the subject's arrangement, evidence, charge, run, dispute, handoff, exception or authority read permission; use charge:assess for assessments, charge:read for adjustments, handoff:read for collection/refund intents, authority:read for cutovers, exception:read for reconciliation jobs, settings:read for settings, export:create or import:manage for respective jobs, privacy:execute for trusted disposition services only, and operations:read for maintenance. A permission to initiate or approve an effect does not imply permission to read its protected result; return the permitted immediate command outcome and only show a follow-up link if the required read authority is present. Filter operation lists by a permitted subject kind and scope, apply the corresponding permission before returning rows/counts, and reject unsupported filters; operation history is not a general diagnostic or Audit log. Every shorthand here is prefixed billing. and requires current subject disclosure; initiating an operation does not permanently confer read authority. Ordinary queries and small draft commands are bounded synchronous; runs, imports, exports, cutovers, reconciliation, downstream and evidence-gated effects return durable operation references when not complete within request deadline. Bulk work uses runs or scoped jobs with per-item outcomes and separately checked authority; no arbitrary bulk endpoint that bypasses approval. External callbacks enter via verified Integrations or source service binding, not public anonymous endpoints. Worker resumption rechecks current revocation, authority and expiry. Consumers supply only qualified facts and authorised requests, follow explicit pending/unknown states and do not infer effects or access private stores.

### Errors

Use Error Normalisation catalogue schema 1, source billing, revisioned definitions, explicit inputCode BILLING_ plus each suffix below, normalised code billing. plus the lower-case hyphenated suffix, and messageKey billing.error. plus that suffix. Each uppercase suffix is a separate definition (slash-separated suffixes share the stated category). Categories in the contract are invalid, unauthenticated, forbidden, not_found, conflict, throttled, unavailable, internal and unclassified; map exactly as specified below. Set retry no for invalid/denied/permanent failures, conditional for correctable conflicts and dependency failures, unknown for uncertain outcomes. Source supplies actual outcome (rejected, failed, cancelled, timed_out, uncertain, unknown, not_committed or committed), never inferred from error. For generic unknown use unclassified; expose only the authorised public projection, not the complete normalisation result. Normalise unknown or malformed failures to safe internal/unavailable outcome, retaining correlation and actual certainty. Never expose raw SQL, provider payload, account existence or private evidence; safe parameters are permitted field, reason category, opaque operation reference, retry delay or expected revision only when authorised and representable as approved tokens, safe integers or booleans (maximum 16). Other presentation values are independently authorised UI data, not normalisation parameters. Corrected requests use a new key; uncertain effects use original key and read-back.

| Code (suffix) | Meaning / category | Outcome and retry | Message reference / disclosure |
|---|---|---|---|
| INVALID_INPUT (invalid), LIMIT_EXCEEDED (throttled) | Invalid type, amount, unit, range, size or capacity | No effect; correct or retry after stated limit | Safe field/limit |
| UNAUTHENTICATED (unauthenticated), FORBIDDEN/ASSURANCE_REQUIRED (forbidden), NOT_FOUND (not_found) | Identity, scope, permission, assurance or hidden resource | No effect; authenticate/requalify; no enumeration | Generic |
| STALE_REVISION, IDEMPOTENCY_CONFLICT, INVALID_TRANSITION (conflict) | Changed revision, reused key/different input or illegal state | No new effect; reload or correct | Permitted revision/state |
| SCOPE_MISMATCH (forbidden), PARTY_UNQUALIFIED/AGREEMENT_UNQUALIFIED (conflict) | Inconsistent commercial attribution or authority | Held/rejected; correct with owner | Reason only |
| EVIDENCE_MISSING/EVIDENCE_CONFLICT/EVIDENCE_LATE (conflict), UNIT_MISMATCH (invalid) | Missing/contradictory/late or incompatible source facts | Held; qualified correction | Safe reason |
| PRICE_UNQUALIFIED/TAX_UNQUALIFIED/FX_UNQUALIFIED (conflict), CALCULATION_INVALID (invalid) | Missing/expired qualified price, tax, FX or invalid arithmetic | Held; supply valid basis | Safe category |
| PERIOD_INVALID (invalid), TIME_UNAVAILABLE (unavailable), OBLIGATION_EXISTS (conflict) | Invalid calendar or unqualified time; already assessed obligation | No duplicate; reconcile original or correct | Safe reference |
| APPROVAL_REQUIRED/PROCEDURE_INCOMPLETE (forbidden), AUDIT_PENDING (unavailable) | Binding approval, notice/procedure or evidence not proven | Held/pending; obtain or reconcile before effect | Safe requirement |
| CREDIT_LIMIT/DISPUTE_INELIGIBLE (invalid), COLLECTION_UNQUALIFIED (forbidden) | Excess adjustment, ineligible case or absent independent collection authority | No new effect; correct | Safe reason |
| AUTHORITY_CONFLICT/CUTOVER_HELD (conflict), PROVIDER_UNSUPPORTED (invalid) | Overlap, unsupported external operation or unverified transfer | Held; resolve, no fallback | Mode/category |
| HANDOFF_REJECTED/RECONCILIATION_REQUIRED (conflict), OUTCOME_UNKNOWN (unavailable) | Owner rejection, uncertain effect or mismatch | Qualified rejected/unknown/inconsistent; read-back before replay | Operation reference |
| DEPENDENCY_UNAVAILABLE/STORAGE_UNAVAILABLE/CONFIGURATION_INVALID (unavailable) | Required contract/store/effective setting unavailable | Refuse new effect or pending if uncertain; bounded retry | Safe dependency category |
| EXPORT_RESTRICTED (forbidden), IMPORT_INVALID (invalid), INTERNAL (internal) | Disclosure denied, invalid staged data or unexpected error | No disclosure; reject/hold; reconcile if effect uncertain | Generic/correlation |

### Events, accountability and diagnostics

Owned committed event types use prefix billing. and suffixes arrangement.created/revised/approved/suspended/resumed/ended, evidence.accepted/held/rejected/superseded, charge.assessed/held/approved/finalised/adjusted, run.started/completed/partially-failed/cancelled, adjustment.approved/rejected/applied, dispute.opened/decided/appealed/closed, handoff.requested/status-changed, collection.requested, refund.requested, provider-authority.changed, reconciliation.exception/resolved, settings.changed, operation.completed/failed. Each suffix is a stable event type, not a template payload. Payload includes scope, subject type/id/revision, occurred/recorded time, event id/version, operation/correlation/causation, outcome and permitted source references; charge facts include qualified monetary components only for authorised purpose; public transport may carry opaque retrieval reference instead. Publish only after durable local commit; at-least-once relay, per-subject revision ordering, bounded backoff and replay checkpoints. Consumer inbox deduplicates by origin/id, rejects conflicting same revision, detects gaps and re-queries owner; transport acknowledgement, owner receipt, audit receipt and integrity proof remain distinct. Inbound evidence, source corrections, schedule triggers, notice/approval and independently confirmed destination outcomes are authenticated, schema/version checked and idempotent; a source event is never permission to charge.

Audit receives attributable actor/service/initiator, scope, action, resource/version, outcome, reason, policy/approval, safe source/digest, timestamps and correlation. Register evidence types for all above domain transitions plus access denied, privileged reads/exports/imports, replay, overrides, dispute investigation/appeal, retention/hold and authority change. Standard capture: durable attributable outbox with the domain effect; controlled: required source guarantee, deadline and coverage/escalation; critical: obtain specified independent receipt/guarantee before effect/finality. For critical actions prepare a durable pending intent, obtain qualified evidence of intent and authorisation, recheck binding and commit effect plus separate completion evidence. Do not describe intent evidence as completed effect. If a policy requires post-effect receipt before declaring completion, keep independently visible completion evidence pending without concealing committed business truth. If its required guarantee cannot be met safely, refuse the effect. Reconcile crash/timeout by stable ID, no downgrade of capture tier. Audit owns custody, verification and coverage, not charge truth.

Logging diagnostic code prefix billing. with stable suffixes validation, rating, period, duplicate, concurrency, run, handoff, provider, reconciliation, outbox, audit-capture, access, export, import, configuration, storage, worker, health. Each supplies safe stage, correlation, opaque resource/job id, qualified error/outcome, elapsed time/count where relevant, and severity hint (debug for bounded trace, info normal progression, warn recoverable hold/backlog, error failed operation, critical security/integrity or unsafe authority). Never include credentials, personal names, full tariff/usage/dispute/payment data, raw requests or exported content. Logging owns routing, severity policy, retention and receipt. Diagnostic outage does not change a valid charge or satisfy Audit. Report separately degraded diagnostics and evidence coverage; bounded diagnostic buffering, no unbounded retry or false receipt. Activity is a scoped projection of owned operation records, not an alternative Logging or Audit store.

### Reporting and discovery

Billing provides native authorised operational views even without Reporting. Measures: assessed/finalised net, tax and gross by currency and direction; signed adjustments and resulting commercial total (not accounting balance); due/processed/held/missing/duplicate/unbilled obligations; run completion and lag; dispute counts and contested amount, age and remedy state; handoff outstanding/confirmed/rejected/unknown, authority mismatch and coverage. Dimensions: scope, arrangement, counterparty where permitted, item/source, period/effective or recorded time, currency, direction, mode, state. Count distinct obligation or charge IDs as appropriate; exclude drafts from finalised totals, distinguish adjustments and original cohort; disclose denominators, cutoff, coverage, revision and as-of time, never sum currencies or claim revenue/settlement. Reporting owns derived reports, schedules, distribution and cross-domain measures; consume Billing's scoped projection or approved published read interface (no private SQL). Search is optional, only safe authorised reference/description projection with source revision, scope and withdrawal; reauthorise retrieval and suppress stale/withdrawn or uncertain visibility. Cache only non-sensitive static presentation/definition resources or authorised derived summaries keyed by installation, scope, access context, version and query; maximum 60 seconds for summaries, invalidate on charge, policy, authority or access change. Never cache finalisation, approval, current authorisation, balances or provider certainty. Cache absence falls back to bounded authoritative reads. Exports use the same disclosure and qualified freshness; Reporting owns its report jobs, not Billing's source export.

## Permissions


Use trusted Identity standing, Authentication caller/assurance and Authorisation's resource/action decision; no local role store or access inferred from party references. Installation is independent; tenant boundary applies to every row, query, event, job, file, reference, cache and provider credential. A controlling group/person may differ from creator; leaving an organisation removes access when standing/grants change, not ownership of historical charges. Personal billing uses a qualified personal scope and party association. Group hierarchy, tenant parentage, organisational relationship, platform support or operator access never implies inherited rights. Cross-tenant consolidation requires explicit grant for every participating scope, permitted purpose and field disclosure; otherwise refuse, not silently widen. Platform/operator health exposes redacted aggregates only; public anonymous access to charges is not applicable because all commercial records are protected. Accountless counterparties use host-approved scoped guest identity or authorised representative; no account or access token is created by Billing.

All permission names use Authorisation's resource:action syntax. The following vocabulary is exhaustive for the public surface; roles are examples of assignable grants, not fixed role IDs. Check resource and active scope on every operation, including HTTP, direct typed invocation, scheduled/service work, export and link traversal.

| Permission | Purpose / action | Resource and scope | Authority / constraints |
|---|---|---|---|
| billing.arrangement:read/manage/approve | Read, draft/revise/suspend/end, activate/resume respectively | Arrangement in authorised scope | Approve high risk; management cannot self-approve where required |
| billing.evidence:submit/read | Verified source intake; protected provenance | Source-bound arrangement/receipt | Service grant and source identity; field disclosure |
| billing.charge:assess/approve/finalise/read | Draft/preview, approve, commit, read | Scoped assessment/charge | Approve/finalise high risk; customer read only own permitted charges |
| billing.run:manage/read/execute | Create/preview/retry/cancel, read, scheduled activation | Scoped run | Execute restricted service identity |
| billing.adjustment:propose/approve | Propose, decide | Original charge/delta | Approval high or critical per risk |
| billing.dispute:open/read/manage/resolve | Claim/evidence/appeal, view, assign/close, decide | Affected party or assigned case | Resolve high risk; segregate private investigator evidence |
| billing.handoff:manage/read/receive | Intent/reconcile, view, verified owner receipt | Scoped snapshot/destination | Receive restricted verified service |
| billing.collection:request/refund | Independently authorised payment/refund intent | Scoped charge and payer/payee | High/critical; separate source authority |
| billing.exception:read/manage | View, resolve or reconcile | Scoped exception | Resolution/override risk-bound |
| billing.authority:read/manage/approve | View, prepare/cancel/activate, approve | Explicit scope/epoch | Cutover critical, independent approval |
| billing.settings:read/manage | Effective settings and permitted change | Authorised setting scope | Material changes high/critical |
| billing.report:read | Native and contributed reporting | Authorised source projection | Field/purpose restriction |
| billing.export:create | Request/download permitted export | Scoped query/job | High for privileged bulk disclosure |
| billing.import:manage/approve | Stage, approve/apply | Target scope | Critical activation/import authority |
| billing.privacy:execute | Accept qualified hold, restriction and disposition instructions and return scoped receipt | Billing-owned record classes and scope | Restricted qualified Legal Compliance/Privacy service; no general read grant |
| billing.operations:read/execute | Redacted health, maintenance operation history, trusted maintenance | Scope/worker lease | Execute restricted service; other operation history requires corresponding subject permission |

### Permission registration and scope resolution

The compound rows above denote these individual exact names; each is registered separately with the displayed description (the corresponding row's action/purpose, limited to 500 characters), effect and minimum risk. Effective approved policy may increase risk for the specific operation, never reduce the published floor. Deny when the authoritative binding cannot represent a required risk, service or guest scope.

| Names (each prefixed billing.) | Effect | Minimum risk |
|---|---|---|
| arrangement:read, evidence:read, charge:read, run:read, dispute:read, handoff:read, exception:read, authority:read, settings:read, report:read, operations:read | view | low |
| arrangement:manage, charge:assess, run:manage, adjustment:propose, dispute:open, dispute:manage, handoff:manage | change | medium |
| evidence:submit, run:execute, handoff:receive, operations:execute | change | medium; trusted service only |
| charge:approve, charge:finalise, arrangement:approve, adjustment:approve, dispute:resolve, collection:request, exception:manage, settings:manage, import:manage | change | high (critical where design/policy requires) |
| collection:refund | change | high; critical for material refunds |
| authority:manage, authority:approve, import:approve | change | critical for cutover and activation |
| export:create | change | high for privileged bulk; medium for other authorised export |
| privacy:execute | change | restricted service; binding risk, evidence and independent instruction; no broad read |

Use medium for export:create registration with mandatory operation-level high check for privileged bulk. Register privacy:execute at high and require the binding's higher risk/instruction assurance where applicable. The three scope-level read operations (authority/settings/summary) target the stable Billing scope reference under the verified controlling group, not a caller-provided arbitrary ID. Lists and summaries must authorise the query scope *and* filter records by current per-resource access and disclosure before calculating counts, totals or pagination. Dynamic permission operations listOperations/getOperation/cancelOperation/getPolicyFacts use the corresponding resource read or original-command permission exactly as the operation table prescribes; never default to broad operations:read or report:read. The caller resolveScope result is a current strong qualification, not an entitlement or permission. An invalid selection (scope mismatched, group not attributed, missing group/entity mapping or revoked grant) yields BILLING_SCOPE_MISMATCH or BILLING_DEPENDENCY_UNAVAILABLE without broadening scope.

Read and routine draft rights use risk-appropriate IAM baseline; high actions require AAL2; critical authority transfer, material waivers/refunds, privileged imports and policy-defined critical operations require phishing-resistant AAL2 within 900 seconds or stricter effective policy. Service actions use qualified service identity and bound initiating approval, not fabricated human authentication. Enforce separation of duties for cutover, material waivers, refunds and overrides, with independently authorised approver and no self-approval; configurable thresholds by currency/direction cannot relax mandatory controls. Required procedures cannot be bypassed through direct API invocation; validate binding procedure evidence and current authority before irreversible effect. Deny ambiguous or unavailable IAM or required policy decision.

Apply Security and Privacy standards, OWASP ASVS 5 L2 and applicable L3 controls. Validate input schema/size and canonical source identities; protect against IDOR, privilege escalation, CSRF, injection, replay, request flooding, decimal overflow, forged provider callbacks and malicious export formulas. Use TLS, encrypted storage/backups and approved cryptographic profiles, scoped secrets through host/provider; no payment instruments or credentials. RLS and least-privilege distinct migration/runtime/diagnostic identities supplement server authorisation. Rate-limit per actor/service and scope, bound batch sizes, quarantine conflicting events. Data minimisation: permitted snapshot rather than copying full party or source record; keep raw dispute evidence with its authorised owner and restrict private notes. No processing of special-category data unless specifically lawful and required; redact incidental material.

Legal Compliance supplies qualified constraints by issuer, jurisdiction, transaction direction, customer type, period and applicable law; Pricing or approved tax source supplies tax/FX decisions, Invoice statutory document rules, Accounting digital tax records. Billing supports traceable tax-point facts, corrections, source links, applicable digital record preservation, commercial disclosures and remedy evidence. For UK VAT apply current qualified requirements under VAT Act 1994 and VAT Regulations 1995, HMRC VAT Notices 700 and 700/21, including applicable MTD digital links and retention; do not invent statutory determination or fixed universal retention. Consumer Rights Act 2015, Consumer Contracts Regulations 2013 and applicable commenced provisions of DMCC Act 2024 Part 4 and related subscription regulations constrain eligible charges, cancellation/remedies and notices; resolve effective-date and sector/jurisdiction applicability through Legal Compliance rather than assuming every subscription provision is in force. Payment Services Regulations 2017 and PCI DSS applicability belongs to payment workflow; Billing does not process cardholder data. Apply UK GDPR/Data Protection Act 2018 and applicable jurisdictional privacy obligations. No claim of legal certification; absent mandatory qualification holds affected operation.

Retain finalised charge, provenance, adjustment and receipt records for qualified statutory/contractual period by class and jurisdiction; require explicit approved retention rule before activation. Separate temporary drafts, raw staging, exports and diagnostics with shorter defaults (§5). Legal hold overrides ordinary disposal; preservation does not grant access. Privacy rights requests route to Privacy/Legal Compliance and Billing executes lawful restricted disclosure, correction, restriction or erasure of its records. Preserve mandatory financial evidence with minimised/pseudonymised personal identifiers when lawful; never silently rewrite financial history. Deletion uses recorded disposition, removes derived projections and export access, propagates withdrawal, covers backup expiry and re-applies holds/restrictions on restore. No indefinite retention by default and no unapproved cross-border disclosure.

## Screens


### Presentation scope and design intent

BIL-06 defines an optional, complete Billing-owned workspace under /billing or a host-selected conflict-free base. When enabled it supplies all authorised human workflows below, not merely a dashboard or illustrative components. Headless mode has identical server-side behaviour. Host owns shell, branding, global navigation and composition; Billing owns domain navigation, screens, forms, decisions and feedback. Apply the Presentation Standard, UX-01–12, ADR-0009 and the shared UI visual language. Theme Manager and shared UI are required in enabled presentation; do not draw an unstyled fallback. Use Logging as the operational visual reference and Configuration as the adaptive visual reference, not as runtime dependencies. Help is optional; essential inline guidance remains available.

Provide a calm, professional finance workspace: readable, precise monetary information, uncluttered structure, clear task priority and reassuringly explicit outcomes. Prefer concise plain English, task verbs and progressively disclosed technical evidence. Avoid decorative illustrations, excessive cards, gradients, competing accents, animation of financial values or dashboard clutter. Use semantic tokens for surfaces, text, borders, action emphasis, focus, typography, spacing, density, radius and status; the theme owner controls actual values and preferences. Support light, dark, high contrast, forced colours and reduced motion; never invent a Billing palette or override accessibility. Use consistent shared iconography (calendar for runs, document for charges, alert for exceptions, conversation for disputes); labels remain visible or accessibly available. Icons are not independent evidence of authority or success.

### Visual hierarchy and adaptive layout

| Pattern | Intended appearance and behaviour |
|---|---|
| Workspace | Rounded semantic workspace within the host; first row contains page title, concise purpose and permitted primary action. Below, an explicit active tenant/commercial entity context and currency/direction/time filters where relevant; show last verified time and coverage near affected figures, not hidden in a footer. Local icon-led section navigation uses genuine links, neutral selected fill and bottom indicator; do not duplicate host toolbar or global help. |
| Overview | Spacious responsive metric strip followed by a two-column work area at sufficient container width: due/review work and recent runs on the main side; actionable exceptions and independent handoff/service state on the secondary side. Below, period trend and latest charges where independently authorised. One-column sequence on narrow screens: context, urgent action, metrics, work, trends, recent records. No placeholder figures when unavailable. |
| Record lists | Title and primary action, compact labelled filter/search toolbar, result count if qualified, active filter summary, then structured table with accessible sorting, pagination and row link. Dates and statuses readable; numeric columns right-aligned with tabular figures, currency explicit, totals clearly separated. Primary identity/reference first, then period/party, amount and state; contextual secondary actions in a labelled menu. Show current page and preserve permitted query when returning from detail. |
| Record detail | Breadcrumb/back link and reference, prominent state and exact gross or contested total where applicable, independent next action; compact summary facts; principal line-item/calculation/evidence area plus contextual status/history area when width permits. Separate original and adjustments, commercial/document/financial/payment states and source provenance. At narrow widths stack in the same reading order, essential actions before supplementary evidence. |
| Edit and review | Labelled, logically grouped fields, required/optional markers, units and scope, inline explanation; single-column editing by default, related short fields may align at sufficient width. Wide flows have a visible section index and review summary; narrow flows use ordered sections or successive steps with Back/Continue and retained permitted draft values. Separate destructive or irreversible actions from ordinary editing. Final review always shows scope, monetary effect, revision, required approvals and what will not happen. |
| Status and activity | Explicit text with shared passive badges: neutral ordinary/draft, info informational/in progress, success confirmed favourable outcome, warning held/stale/caution, error rejected/failed or critical, notification awaiting action. Unknown and partial are distinct labelled states with explanation; never use success for an accepted request or merely sent instruction. Timelines show effective and recorded time where relevant, actor/service if permitted, change and independent outcome; badges are not buttons. |
| Financial visualisation | Summary cards state measure, exact amount with currency, direction, interval, scope and as-of/coverage. Use a period bar chart for finalised gross and signed adjustments (separate series, common currency and zero baseline); run progress uses labelled processed/held/failed/remaining counts against a qualified denominator; exception and dispute summaries use labelled count bars by state. Chart data and exact values available in an adjacent accessible table, not tooltip-only; never compare mixed currencies on one total or represent commercial totals as cash or revenue. Empty/unknown data is not zero. |
| Confirmation and progress | Reversible low-risk actions use inline feedback; consequential actions use shared accessible confirmation or dedicated review page depending on complexity. Durable operation progress survives navigation through its authorised operation reference; link to the subject-specific progress view or Activity only when the corresponding route is authorised. Show exact action, affected record(s), count/amount, certainty, next step and safe link to result. No optimistic success or automatically repeated uncertain external operation. |

Use the available container, not the physical device as layout authority. At representative widths 320, 390, 768, 1024, 1440 and 1920 CSS pixels, and smaller embedded content regions, adapt navigation to labelled wrapping or accessible section menu, stack panels and replace dense record rows with labelled summaries and expandable details when needed. Keep exact required values and all authorised actions available; only intrinsically two-dimensional tables may use a labelled, keyboard-operable scroll region. No page-level unintended overflow, clipped amounts, clipped localised controls or focus obscured by sticky elements. Support 200% text enlargement, 400% zoom/reflow, keyboard/touch/pointer/screen-reader interaction, semantic headings, one main landmark in a composed page, 44 × 44 CSS pixel touch targets as the normal target, WCAG 2.2 AA contrast, visible focus and accessible error/progress announcements. No duplicated interactive DOM across breakpoints.

### Navigation and role-specific experience

Use one permission-aware host entry and local groups: Overview; Billing (Arrangements, Evidence, Charges, Runs); Resolution (Handoffs, Exceptions, Disputes); Administration (Authority, Settings, Activity); Reports. Omit unauthorised destinations and metrics before retrieval. Operators land on Overview when authorised, otherwise the first authorised destination; a customer-only user lands on Customer. A person with both experiences chooses the authorised view explicitly. Customer workspace has only Charges and Disputes within its permitted commercial context, with a labelled link between the charge history and case list; no administrative navigation or private price basis. Supplier representatives can review authorised supplier obligations in the same self-service pattern. Finance personnel see approved charge history, corrections and destination-specific handoffs, not a duplicate ledger or invoice editor. Approvers see pending review items filtered through existing assessment/run/dispute queries and approval permissions, not an independent task-authority store. Operational administrators see authority, settings, readiness and restricted activity. These are experience profiles, not role grants.

Display a scope selector only where the host supplies multiple expressly authorised scopes; no implicit aggregate or membership-derived scope. Before switching context or leaving a dirty form, offer discard/stay or explicitly save a permitted draft where supported. On switch, revocation or sign-out clear queries, detail data, selected rows, drafts, pending responses and cached presentation state from the previous context; cancel obsolete requests or ignore their results. Persist only non-sensitive presentation preferences through the appropriate host settings contract; sensitive filters, draft values and selections are not durable browser storage. Routes use opaque IDs, never party names or contact details; direct access and destination links reauthorise. Return from detail restores safe list context and focus; after create/finalise navigate to its confirmed or pending result, not a generic dashboard. Modal dismissal restores focus, Escape does not approve, validation moves focus to an accessible summary or first invalid field. Protected views follow no-store, anti-framing and referrer controls; no raw HTML, arbitrary source links or untrusted executable content.

### Screen and embedding inventory

Default routes are relative to /billing except the workspace root. Each listed view is available through Billing's optional presentation contribution; no host-owned duplicate workflow. Every action maps to §3 and its exact §4 permission, current scope, risk and procedure. Read authority does not imply action authority. A disabled permitted action explains the missing prerequisite; unauthorised controls are absent without revealing protected facts. Service-only intake, scheduler execution, relay and privacy disposition ports are not arbitrary human buttons.

| Screen / route | Composition, fields and interaction | Public operations and help/message context |
|---|---|---|
| Overview / | Scope and interval, metrics by currency/direction, actionable due and held counts, recent runs, exceptions, charge trend and permitted service health; drill down with matching filters, create arrangement or run if granted | getSummary, listArrangements, listRuns, listExceptions, listCharges, getHealth; billing.dashboard |
| Arrangements /arrangements, /arrangements/new, /arrangements/:id | List reference, permitted parties, direction, cadence, currency, effective dates, state. Detail: parties/roles, agreement and source item definitions, period rules, policy, revision timeline. Create/revise grouped form; review activation, suspend/resume/end with effective date, reason and missed-period decision | Arrangement operations; billing.arrangements |
| Evidence /evidence, /evidence/:id | Receipt list by source, period, quality, exact quantity/unit and status; detail receipt, version and correction chain, eligibility reason, permitted owner link. Source-authorised submit form only for qualified evidence, not arbitrary fabricated usage | listEvidence, getEvidence, receiveEvidence where qualified; billing.evidence |
| Charges /charges, /charges/:id; /assessments, /assessments/new, /assessments/:id | Charge and assessment views separated by labelled links. List period, counterparty, direction, currency, gross, state. Assessment: source/arrangement selector, occurrence, preview, itemised calculation with net/tax/gross, discounts, proration, warnings, expiry; save draft, approve/reject/cancel/finalise. Final detail: immutable original, signed corrections, timeline and independent handoffs; link to dispute or adjustment | Charge and assessment operations; billing.charges |
| Runs /runs, /runs/new, /runs/:id | Queue by occurrence/cutoff, scope, state and item counts; create from qualified period; preview frozen snapshot with per-currency totals, held and eligible items, selected item outcomes; review/approve/finalise, cancel remaining work, retry explicitly selected unresolved items; show progress and confirmed final results | Run and approval/finalisation operations; billing.runs |
| Handoffs /handoffs, /handoffs/:id | Destination, charge snapshot, requested/confirmed amount, receipt state, last observed and attempts. Distinct document, accounting and payment sections; request handoff, collection or refund from eligible charge/remedy with explicit authorisation; reconcile via verified owner receipt/read-back | Handoff and collection operations; billing.handoffs |
| Exceptions /exceptions | Action queue with age, type, subject, qualified expected/observed facts, responsible source, deadline and disposition. Select row for permitted contextual detail; link to affected record; reconcile scope or record verified correction/approved disposition | listExceptions, resolveException, reconcileScope, getOperation; billing.exceptions |
| Disputes /disputes, /disputes/:id; /adjustments, /adjustments/:id | Separate case and adjustment lists with status, amount/currency, age, next action. Case detail: contested lines, claimant evidence references, permitted history, assignment, decision/reason, appeal and remedy. Adjustment detail: original vs proposed delta, cumulative credit, resulting commercial total, approval and immutable application. Show downstream follow-up independently | Dispute, adjustment and charge finalise operations; billing.disputes |
| Authority /providers, /providers/cutovers/:id | Current scope/epoch, authority and feature coverage, last observation; plan comparison of retiring/proposed authority, mapping and cutoff, reconciliation findings, freeze/readiness checklist; independent approval, activate or cancel only at safe stage | Authority operations; billing.authority |
| Settings /settings | Group effective values by commercial, operational, retention and provider policy; display source, revision, inherited/overridden value, allowed scope/range and prospective change. Review only affected values and governing approval, no secrets | getSettings, changeSettings; billing.settings |
| Reports /reports, /reports/exports/:id, /reports/imports/:id | Filter panel, summary/series and exact accessible table with grouping, coverage and as-of. Request export, review scope/format/purpose and expiry, download after reauthorisation; separate administrative import panel with staged manifest, validation, coverage/difference review, independent approval and apply/progress. Optional Reporting link only | getSummary, export/import operations and getOperation; billing.reports |
| Activity /activity, /activity/operations/:id | Redacted readiness, lag and coverage; authorised operation list with subject, state, effective/recorded time and safe reference, progress, receipt, recoverable pending actions and permitted source links. Distinguish domain outcome, Audit evidence and Logging diagnostics; no raw logs or private evidence | listOperations, getOperation, cancelOperation, getHealth; billing.activity |
| Customer /customer, /customer/charges/:id, /customer/disputes, /customer/disputes/:id | Default own recent final charges and a separate permitted case list with status and next action; filter charges by period/currency and view itemised amount, tax, service dates, adjustments, permitted document links and plain-language explanation. Show separate known payment/document state, not balance. Open dispute from charge, enter eligible amount/reason/evidence reference, review, submit, follow status, appeal and remedy. No internal assessments, other parties, provider or investigator detail | listCharges, getCharge, listDisputes, getDispute, openDispute, addDisputeEvidence, appealDispute; billing.customer |

Expose independently embeddable Billing workspace, scoped charge history/detail, charge assessment/review, run progress, dispute submission/status and scoped summary through billing-presentation, with typed inputs consisting of host-provided trusted context binding, approved route/resource reference, initial allowed filters and theme/locale context. Embedding emits navigation/selection and qualified operation outcome references, never an authority assertion; host supplies navigation destinations and receives confirmed or pending results without reproducing Billing workflow logic. Each view uses the same authorised public operations, help and responsive behaviour as its routed equivalent. Invalid context or absent required presentation contracts refuse the affected presentation, not core operation.

### End-to-end interaction journeys

| Journey / outcome | Ordered user experience and decision/recovery points |
|---|---|
| Establish or change billing | Choose authorised scope and Create arrangement → select issuer and bill-to/supplier, payer if distinct and agreement/authority → define rated items, period, tax/currency, correction and handoff rules → review source evidence, effective dates and warnings → save draft or request/obtain approval and activate. Revision shows old/new values and effective dates; suspend/end/resume explains impact on future and existing obligations. Missing qualified facts hold activation; do not invent parties, prices or legal constraints. |
| One-off, manual or supplier charge | Select active arrangement and eligible occurrence/evidence or qualified manual basis → Preview → inspect calculation and explanation → save assessment → reviewer approves/rejects current snapshot → authorised finaliser confirms exact charge. Result is immutable charge or pending operation; no automatic claim of invoice/payment. Stale evidence invalidates review and returns to new preview; duplicate links to permitted original instead of recharging. Supplier path uses payable direction and no synthetic sale. |
| Recurring and usage run | Open due work or Create run, choose scope/period/cutoff → preview frozen evidence and separate currencies/directions → review exceptions and eligible items → obtain bound approval → finalise → monitor counts and per-item results → inspect held/failed items, correct via owner and retry unresolved work only. Cancellation states committed items remain. Scheduled run opens same review/progress view without a second initiator. |
| Financial follow-up | From final charge choose permitted Invoice/Accounting handoff or independently authorised collection/refund → review destination, exact amount, source snapshot and effect → confirm → view request/receipt independently. On unknown result show "Outcome not confirmed", operation reference and reconcile action; no repeated payment. Owner refusal and partial receipt lead to reconciliation exception or correction, never editing the original. |
| Investigate and reconcile | Select held/mismatched exception → inspect expected versus observed permitted facts and source → request correction outside Billing or submit verified correction/disposition → reconcile → show resolved or remaining gap with history. Scope reconciliation is bounded and returns job progress; no manual assertion of unverified receipt. |
| Customer and dispute | Open own charge → understand service period, quantity where permitted, components, total, corrections and document/payment distinction → choose "Dispute charge" → select eligible line(s), contested amount, reason and permitted evidence reference → review and submit → receive case reference and next step → track decision, lawful appeal and independent remedy progress. If ineligible show safe reason and applicable recourse; never imply a refund or suppress an unresolved remedy. Accountless guest/representative uses the same host-approved scoped journey. |
| Resolve dispute or correct charge | Investigator opens permitted case → reviews evidence, deadline and restrictions → records reasoned decision → proposes linked delta if required → independently approved adjustment → finalise immutable delta → reconcile separate document/payment follow-up → close only when policy and remedy conditions allow. Appeal creates linked review; previous decision remains visible. |
| Authority cutover | Open current authority → prepare explicit scope, provider, cutoff and mappings → inspect supported features and coverage gaps → independent approval → freeze, reconcile in-flight effects and verify no overlap/gap → activate new epoch → confirm first-period reconciliation. If held, remain read-only/held and show exact next prerequisite; cancel only safe preactivation plan. |
| Govern settings and portability | Select permitted scope and effective setting → edit validated value with source/provenance → review prospective effect, required approval and pending affected work → confirm. For export select purpose, filters, format and coverage → request and follow job → download only while authorised. For import select approved manifest/records → stage → inspect errors, duplicates, authority and differences → independent approval → apply resumably and verify coverage; no implicit charge or collection. |
| Recover interrupted work | Open result link or Activity using original operation ID → reauthorise → read actual pending/completed/unknown effect and next step → resume qualified work, cancel only pending work, or reconcile before external replay. If context changes or access is revoked, clear data and return to permitted destination. |

### Field and state behaviour

All forms use §2 information semantics, §3 input bounds and §4 authority. Choices for parties, agreements, source references, providers and approval evidence are supplied by trusted context or authorised source owner selectors; no fabricated search results, copied source databases or raw IDs as the only normal user input. When optional selection support is unavailable, accept only qualified references through the same validation or refuse that affected mode. Evidence references show permitted provenance, not an arbitrary local attachment store. Exact numeric inputs accept locale-aware display but convert to canonical decimal without rounding silently; currency and units adjacent, signed deltas explicit, precision/range and maximum credit validated. Period controls show effective civil date/time and IANA zone, resolved boundary/cutoff and proration basis; distinguish optional defaults from explicit agreement terms. Required fields, incompatibilities and missing source facts are explained before submit; preserve entered values on correctable errors within the current authorised context. No client-only validation or approval substitutes for server decision.

For each command show a distinct local editing, validating, submitting, accepted/pending, completed, held, rejected, cancelled, unknown or inconsistent state according to actual result. For queries distinguish loading, confirmed empty, denied/non-disclosing not found, unavailable, partial/stale and current; skeletons contain no fake values. Show retry only when safe; unknown effect uses original operation read-back, not a new intent. On stale revision show what changed where authorised, reload and re-review, never merge a changed financial decision silently. Pending high-risk action indicates approval, step-up or procedure requirement and returns to exact subject after qualified authentication; changed scope/revision/expiry invalidates previous review. Prevent accidental double activation in presentation while preserving server idempotency. Status text and actionable next steps remain visible without hover. No auto-dismiss of important failures or irreversible-action results. Use accessible field messages and summary links; announce meaningful progress without flooding assistive technology.

### Help and internationalisation

Billing owns native help and messages under ADR-0011/0022. Publish release-compatible source-scoped topics billing.dashboard, arrangements, evidence, charges, runs, handoffs, exceptions, disputes, authority, settings, reports, activity, customer (all prefixed billing.) plus billing.integration and billing.errors. Each screen/topic explains permitted purpose, fields, states, action prerequisites, corrections, uncertainty, recovery and source ownership; customer topics omit internal evidence, provider and investigator details, admin topics require matching authority, developer integration covers installation, configuration, modes, permissions, interfaces, events, error/retry and lifecycle. Context identifies screen/action/error and permitted audience; restricted resources never public bundles. The owning repository provides root CONTRACT.md independently sufficient for installation, one-call composition, ports, inputs/results, operations, errors, permissions, events, resources, lifecycle and compatibility; technical/storage and operator documentation stays there.

Message namespace billing: per-screen family includes every heading, field label, action, status, help/validation, empty/loading/degraded/error, progress and confirmation; billing.error.<suffix> covers every §3 code; billing.state.<state> and billing.event.<type> cover all declared states and event labels; billing.permission.<resource>.<action>, billing.setting.<name> cover declarations. Parameters are typed and minimised (display money/currency, exact quantity/unit, dates/zone, count, permitted reference, safe reason); never interpolate raw error/provider text. Complete en-GB baseline, BCP 47 locale resolution via host, approved locale fallback to en-GB; no mixed or missing essential keys, validate placeholders, plural and RTL layouts. Format with ECMA-402/CLDR and Clock; preserve exact stored amount, currency and instant; no locale-dependent calculations. Legal/contract wording uses source-approved translation and effective version, optional Localisation for qualified translation, never machine-translated terms as binding evidence. Native help/messages contributed in headless mode where relevant.

### Embedding and browser transport declarations

```ts
export interface BillingViewProps { scope: Scope; resource?: Ref; initialFilters?: PageQuery; locale?: string }
export interface BillingViewEvents { navigate: { path: string }; select: Ref; outcome: Operation }
export type BillingViewName = 'BillingWorkspace'|'BillingChargeHistory'|'BillingChargeDetail'|'BillingAssessmentReview'|'BillingRunProgress'|'BillingDisputeForm'|'BillingDisputeStatus'|'BillingSummary'
export type HttpOperation = Exclude<OperationName,'receiveEvidence'|'receiveHandoffStatus'|'runDueOccurrence'|'executePendingWork'|'relayEvents'|'readReportSource'|'receiveDispositionInstruction'|'getDispositionStatus'|'getPolicyFacts'|'contributeResources'>
export type BillingClient = { [K in HttpOperation]: (input: Parameters<BillingService[K]>[1]) => ReturnType<BillingService[K]> }
export function useBillingClient(): BillingClient
```

The named views are optional public Nuxt components with BillingViewProps, events in BillingViewEvents, no required slots; host slot content cannot replace approval, effect or error controls. Scope is an authorised selection only, not evidence of standing. useBillingClient obtains trusted server session context and uses the same route mappings. Browser errors do not assert effect absence; reconcile the original operation. Never expose worker-only operations to client code.

## Headless surface


### Scope and arrangements

A billing scope identifies an installation, tenant and accountable commercial entity; it may be narrowed to an agreement or arrangement. Service-consuming tenant, issuer, debtor/bill-to, payer, supplier, beneficiary and accounting entity may differ. Verify the applicable tenant/entity relationship and Party references and representation before creating an arrangement or finalising an assessment. A customer need not have a platform account. A tenant or group is not a legal entity. A charge belongs to exactly one scope and one direction (customer charge or supplier obligation); no automatic netting between directions, counterparties, currencies or entities.

An arrangement declares effective agreement/acceptance evidence, applicable source types, rated items, price authority, eligible quantities, charging direction, period rules, currency, tax requirement, cutoff, correction policy, handoff/collection policy, ownership and approval conditions. An authorised standalone manual arrangement is permitted with recorded contractual authority, reason and approved commercial amount or rate; it never creates an Order, tariff or supplier contract. Required arrangement fields have no implicit commercial defaults: issuer, bill-to/supplier, direction, qualified agreement, rated items, currency, applicable tax treatment and effective start. Payer defaults to bill-to only where Party and agreement evidence qualify that role; end is optional. Default one-off, arrears, no collection, no optional handoff or notice, no discretionary penalty, no automatic back-billing; explicit terms override only within lawful approved policy. A recurring arrangement must specify cadence, anchor, zone, proration basis and charging initiator; a variable charge must specify eligible evidence and units. A fixed obligation uses the qualified agreement occurrence as its evidence; no synthetic usage is required. Amendments are new non-overlapping effective revisions; suspend future assessments, not existing obligations. Ending prevents future periods beyond the effective end but retains corrections, handoffs and disputes. Resume requires valid current authority and specifies whether missed eligible periods are assessed or held under the agreement; never silently discard them.

### Evidence, periods and rating

Accept authenticated, source-scoped evidence via BIL-S01: source owner/type/id/revision, observed and effective interval, exact unit/quantity, quality and correction lineage, agreement/item association, verified outcome and disclosure constraints. Apply FAC-06/FAC-11 shared usage semantics. Use source-owned attestations for utilisation, attendance, fulfilled units, seats, storage occupancy, lease, delivery, transport detention, seller commissions, membership dues and service milestones. Customer-billable fees and carrier/supplier costs are separate. Usage thresholds and allowances come from their authoritative owners; Billing applies the qualified allowance once per authorised period, not another allocation or measurement ledger. Reject fabricated source identity, units, negative observations without explicit correction, mismatched scope and conflicting duplicate revisions. Retain duplicate receipts without counting them twice. Missing, incomplete, estimated or contradictory evidence holds the affected assessment unless the agreement expressly permits an identified estimated charge and applicable legal policy permits it; estimated amounts are separately labelled and reconciled to actual evidence.

Use Clock's qualified time, calendar and zone semantics. Store instants in UTC with full supplied precision, IANA zone, effective civil anchor, recurrence and resolution rule. Intervals are half-open [start, end); assign boundary events once. Support one-off occurrence, daily, weekly, monthly, quarterly, annual and explicit milestone/usage windows; advance or arrears, calendar or agreement anniversary. Resolve an unavailable day in a month to its last day, retaining original anchor for subsequent months. For nonexistent local time use first valid instant after the gap, for repeated time use earlier offset, unless the qualified agreement specifies a different explicit rule. Persist resolved boundaries and rule provenance; no retroactive change on time-zone database updates. Cutoff is the period end plus an authorised non-negative lag; advance charging uses agreed fixed obligations only, not unobserved usage. No unqualified time permits a new finalisation or deadline decision.

Rate each eligible source item against the effective Pricing decision/quote or separately authorised fixed agreement amount. Persist exact source and price revisions, quote expiry at commitment, tax/FX evidence and calculation steps. Split intervals at effective price, quantity, entitlement and agreement changes. Fixed recurring amounts prorate by actual eligible civil days over full period civil days for date-based obligations, or exact elapsed duration for time-based obligations; the agreement selects the basis before activation. Usage rates multiply exact quantity by qualified rate; tiered, volume, minimum, cap, included-quantity, discount and promotional rules use qualified Pricing semantics, with applicable allowance and discount ordering recorded. Do not independently reinterpret a promotion or mix incompatible units. Cancellation fees, setup charges, minimum commitments, late charges and back-billing require an explicit lawful, versioned commercial basis; no automatic penalty from lateness, retry or failed payment.

Use exact decimal arithmetic; money carries ISO 4217 currency, declared scale and rounding rule, quantity carries unit and precision. Bound inputs to 38 significant digits and 18 fractional digits (money output at qualified currency/price precision); reject overflow, invalid currency or incompatible units rather than truncate. Apply qualified Pricing rounding and tax decision at the defined line or batch boundary; retain intermediate precision and deterministic residual allocation (largest fractional remainder, then stable line ID). Record subtotal, discounts, net, tax components and gross, with net + tax = gross and explicit inclusive/exclusive treatment. Never default missing tax to zero or invent FX. A qualified exempt/out-of-scope or zero-rate determination differs from unknown. Currency conversion requires effective authoritative FX rate, source, target and rounding evidence; never aggregate unlike currencies. Preserve negative adjustments as signed deltas linked to positive originals; a negative standalone charge requires explicit approved credit authority.

### Charge and run lifecycle

| Function / state transition | Trigger and preconditions | Behaviour and invariants | Result and certainty |
|---|---|---|---|
| Arrangement draft → active → suspended/ended | Authorised command, valid revisions and applicable approval | Validate complete terms, effective scope, authority and source eligibility; no overlapping revision | Committed revision or held/rejected |
| Evidence received → accepted/held/rejected → superseded | Trusted source receipt or correction | Validate authority, applicability and revision; never erase original evidence | Durable receipt and eligibility status |
| Assessment proposed → calculated → held/rejected or approved | Explicit request or eligible occurrence | Select immutable input snapshot; explain amounts, period and missing evidence; preview has no financial effect | Versioned assessment or qualified exception |
| Approved → finalised | Current snapshot, applicable authority, procedure and evidence guarantee | Atomically reserve unique obligation keys, commit final charge and outbox; recheck versions, expiry and scope | Committed charge; no invoice/payment assertion |
| Draft/review → cancelled | Authorised cancellation before finalisation | Release reservations; preserve history | Cancelled, no charge |
| Run scheduled → collecting → calculating → reviewing/held → finalising → completed/partial/cancelled | Due or manual occurrence; explicit scope/cutoff | Freeze evidence checkpoint and policy; preview grouped charges; finalise bounded independently atomic charge sets; record skipped, failed and held items | Durable run result with counts and item references |
| Finalised → adjusted | Approved correction, waiver, credit, reversal or rebill | Commit linked signed delta; original immutable; re-rate against qualified correction basis; validate cumulative limits and prior adjustments | New final charge/delta and independent follow-up |
| Dispute open → investigating → decision pending → upheld/partly upheld/rejected → closed | Authorised affected party/operator; reason and evidence | Record contested line/amount, restrictions, deadline, investigator and decision; apply approved delta once; appeal opens linked review under applicable policy | Commercial decision; downstream remedies tracked separately |
| Handoff prepared → requested → accepted → confirmed/rejected/unknown | Finalised snapshot plus destination-specific authority | Persist stable intent; reconcile authoritative receipt against scope, version, amounts and operation identity | Qualified destination status, never inferred success |
| Reconciliation open → investigating → resolved/accepted exception | Missing, duplicate, unbilled, unmatched, inconsistent or overdue evidence | Compare expected coverage and current authorised source confirmations; request correction from owner; retain disposition and approvals | Explicit resolved or outstanding gap |

Use a unique logical obligation key per scope, arrangement, rated item, direction, period/occurrence and source allocation; exclude source revision from the uniqueness key so corrections cannot create another original. A separate adjustment key includes original charge, correction/decision identity and revision. Batch grouping requires same scope, direction, issuer, counterparty, currency and applicable document treatment. An approved assessment may result from a separately authorised automated policy decision for routine obligations where governing procedure permits it; record actor/service, qualified decision, policy and snapshot. Missing policy never creates automatic approval. Draft recalculation invalidates obsolete approval; require expected revision for mutable commands. Finalisation serialises competing reservations and checks snapshot, applicable constraints and approval binding. A run may complete with explicitly held or failed items, never hide them. Cancel only unfinished work, not committed items. Retry unresolved items with the original obligation/operation identity and current authority. Late evidence after cutoff produces a new assessment only for a missing obligation where back-billing is authorised, otherwise an adjustment against the original or a held exception; no silent reopening or overwrite.

Commercial credit and dispute policy defines permitted reasons, eligibility deadline, collection restrictions and maximum credit. Default full reversal cannot exceed unreversed original value per component; additional goodwill credit requires distinct explicit authority. Corrections preserve original price/tax provenance and qualified current correction treatment. A dispute is not a refund, payment reversal or automatically suspended entitlement. For unresolved material disputes mark affected amount and withhold new collection instructions where applicable policy requires; release only under a qualified resolution. Never suppress lawful remedy because a downstream provider is absent.

### Financial handoff, collections and reconciliation

Supply Invoice with finalised charge/batch revision, parties and permitted document facts, period, source references, net/tax/gross, adjustment lineage and unique intent. Invoice owns acceptance, issuance and correction documents; supplier invoice matching is a comparison, not inbound invoice capture. Accounting receives attributable charge facts and adjustment references with independently confirmed financial outcomes; it owns ledger and balance. Reconcile each destination separately, including partial confirmations, inconsistent or reversed outcomes. A committed commercial charge does not itself authorise payment. Where enabled and separately authorised, issue Payment Gateway a source-revision-bound intent with merchant/payee, payer authorisation reference, amount, currency and stable operation ID; cap collection to qualified outstanding amount supplied by the proper financial/payment authority and subtract reserved in-flight intents. Refund requires an approved commercial remedy, current eligible captured/refundable balance from the payment owner, destination authority and separate refund intent. No card/bank secrets or balance ledger. Do not repeat an uncertain external operation until verified read-back; lack of a response is not rejection. Preserve pending handoffs when a provider is absent; offer manual authorised reconciliation with verified owner evidence, never manual invention of a receipt.

Track notice intents for applicable charge, adjustment, dispute, missed deadline or change; Notifications supplies separate delivery evidence, not proof of legal service. Apply binding notice/approval constraints before the affected effect. No duplicate renewal initiator: Subscription requests the charge or registers an agreed Billing schedule, never both for the same obligation. Missing/duplicate usage, expected-versus-assessed periods, charge versus invoice, authorised collection versus provider status and authority coverage generate actionable exceptions. Billing does not reconcile bank or financial books.

### External authority

Native mode is the default. External mode is selected for an explicit non-overlapping scope, only when the approved provider can perform the relevant BIL-S01–06 business operations, supply versioned charge evidence, idempotent action or reliable read-back, scoped identity mapping, corrections, history and portable data. Record supported features and limitations. Native records in that scope represent intents, verified projections or historical native facts; they cannot compete with external decisions. A provider response is untrusted until authenticated and correlated to scope, amount, revision and operation. Unsupported operations fail explicitly; no failover to native charging.

Cutover requires staged migration: plan and approve scope, cutoff and mapping; stop new effects under the retiring authority; resolve or quarantine in-flight effects and verify receipts; export history and opening obligation coverage; reconcile periods/charges/adjustments and prove no gap or overlap; activate the new authority epoch atomically in Billing; reconcile first new period. Keep prior authority history and immutable mappings. Cancel before activation if safe; after activation only a new approved, reconciled cutover can reverse authority. Provider outage or unverified coverage leaves the scope held or read-only, with qualified last observation and recovery controls. Never resume old authority while external effects may still occur.

### Information model

Billing owns a private logical namespace billing. Identifiers are opaque owner-issued UUIDs; references include owner, kind, identifier, tenant/entity scope and revision where applicable. No cross-owner foreign keys or private-store joins. All stored records carry id, scope, controlling person/group, creator or service/initiator provenance, revision, recorded time, effective time/interval where relevant and classification. Scope, immutable source references and committed facts cannot be reassigned. Fields below are required unless marked optional (0..1) or repeated (0..n or 1..n); lists are bounded. Party and financial data are confidential; internal policy/evidence visibility is narrower than charge visibility.

| Field | Type | Required / cardinality | Meaning, authority and constraints |
|---|---|---|---|
| Arrangement: parties, direction, agreement, sourceItems | Scoped references, enum, 1..n item definitions | Required | Issuer, debtor/supplier, optional distinct payer and beneficiary, verified commercial authority; item has stable key, source kind, unit and rate reference |
| Arrangement: terms, validity, state | Revisioned rule values and interval, enum | Required | Currency, tax profile, cycle/anchor/zone, cutoff lag, proration, correction, collection, approval, notice and handoff rules; non-overlap |
| Period: arrangementRevision, start/end, cutoff, occurrence, state | Reference, instants, unique key, enum | Required | Resolved calendar provenance and expected obligation coverage; open/closed/exception |
| Evidence: source, interval, quantity, quality, correctionOf, receipt | Reference, interval, exact decimal/unit, enum, optional ref, receipt | Required except correctionOf | Source owner supplies truth; receipt stores validation result, source revision/digest, capture and restriction; raw attachments remain source-owned |
| Assessment: obligationKey, inputs, result, state, expiry | Key, immutable snapshot, calculation, enum, optional instant | Required except expiry | Source evidence refs, term/price/tax/FX/allowance revisions, calculation steps, warnings and missing facts; uncommitted |
| Charge: assessment, period, line, amount, finalisedAt, original | References, rated item, money breakdown, instant, optional reference | Required except original | Immutable final revision; original link for signed adjustment; direction and components, rounding, authority epoch and evidence receipt |
| Batch: chargeRefs, grouping, total, status | 1..n refs, scoped keys, money, enum | Required | Unique membership for each handoff purpose; totals equal components; no mixed currency or issuer |
| Run: trigger, cutoff, snapshot, state, counts, itemResults | Stable occurrence, instant, refs, enum, integers, 0..n results | Required | Per-item state, held reason and charge/assessment refs; checkpoint and progress; counts reconcile |
| Adjustment: original, reason, basis, requestedDelta, decision, result | References, reason enum, snapshot, money, optional decision/result | Required except decision/result | Correction, cancellation, waiver, goodwill, dispute; linked final charge only on approved effect |
| Dispute: chargeRefs, claimant, reason, contestedAmount, caseEvidence, status, decision, deadline, appealOf | 1..n refs, party/actor ref, reason, money, 0..n refs, enum, optional decision/instant/ref | Required except decision/deadline/appealOf | Investigator, restrictions, evidence, outcome and remedy links; access restricted |
| Handoff: batch/charge, destination, intent, status, externalRefs, observedAt, attempts | Reference, enum, unique id, enum, 0..n refs, optional instant, counter | Required except observedAt | Snapshot digest, independent permission, source receipt version and qualified outcome; no gateway secret |
| Authority: scope, mode, epoch, provider, features, mappings, state | Scoped selector, enum, revision, optional provider ref, set, 0..n refs, enum | Required except provider | Effective cutoff, approved change, coverage, mappings and last verified observation; no overlap |
| Exception: subject, kind, expected/observed, state, disposition | Scoped ref, enum, bounded facts, enum, optional resolution | Required except disposition | Missing/duplicate/late/unbilled, mismatch, failed/unknown, policy or provider; owner and deadlines |
| Operation: key, inputDigest, state, resultRef, attempts, deadline | Scoped key, digest, enum, optional ref, count, optional instant | Required except resultRef/deadline | Deduplication, pending evidence, jobs, retry and reconciliation; immutable completed outcome |
| Event and evidence relay: id, subject, version, type, timestamps, correlation, payload, delivery | UUID, ref, revision, code, instants, refs, bounded record, state | Required | Committed outbox, receipt/checkpoint, attempts and independent evidence status |

Arrangement has many revisions/periods; assessment belongs to one period or one-off occurrence and one obligation key, consuming one or more eligible evidence/qualified manual basis records. A final charge belongs to exactly one assessment or approved adjustment; original has zero or more linked deltas. Run has many item results; each charge can appear once in its applicable original batch, with corrections separately linked. Disputes can cover multiple charges of the same scope/currency, but each remedy maps to specific lines. Each handoff targets one destination and snapshot; each authority epoch controls only its declared scope/interval. External references are validated through public source authority, not by cross-schema constraints. Retain restricted provenance sufficient to reproduce historical charge calculations without exposing other owners' private information.

Use durable transactional persistence for records, unique keys, approval binding and outbox. Local effects and event records commit atomically; external effects remain separate. Reads expose revision and consistency point; stable keyset pagination prevents unbounded reads. Preserve original charge identity and corrections through migration, archive, restore and import. Archive closed cases subject to §4; do not delete an active obligation, unresolved dispute, pending handoff or protected evidence. Reconcile restored state against source and external checkpoints before enabling new effects. Imports are staged, validated for scope, schema, provenance, duplicate and authority coverage; preview differences, require approval, then apply resumably. No import replay causes charging, collection or notification unless separately authorised. Export preserves exact decimals, identifiers, versions, time semantics, source coverage and authority history in versioned JSON; bounded CSV for authorised tabular views, never credentials or unapproved evidence. Recheck disclosure on job execution and download; expire/revoke retained files under policy. Rendering or bytes storage does not own the export workflow.

## You will hit this

- Initialise only with all required applicable qualified providers; no operational fallback to a test double or ephemeral store. Optional modes are not implicit permission grants.
- A cancelled or timed-out request can have committed an effect; use the original operation identity and authorised status/read-back. AbortSignal stops only uncommitted work. A retry after unknown external result is blocked pending qualified confirmation. Retry corrected input with a new key.
- Public exports and event/model schema versions are compatible within major 1; future breaking changes need approved version/migration, preserve historic charge interpretation, and coordinated acceptance. Do not confuse package and contract version. Unknown event versions quarantine; unknown error codes remain safe by category.
- Test substitutes are accepted only with the explicit mode test in an isolated test runtime; throw at composition if operational configuration or real customer data is used. TestDoubleOptions seeds are validated using the same record schema and ownership rules and never bypass subsequent command authority. Fault counts apply to the next matching stage/operation, decrement only on that occurrence, and an after-commit-before-response fault exposes the original committed operation on read-back without a second effect. No database connection is required by a substitute, but it must faithfully model atomic local effects, reservation uniqueness, durable-style idempotency and outbox checkpoints for the duration of the isolated scenario. It never claims actual persistence or provider compatibility. Test doubles must exercise all 79 operations, permission/assurance and scope checks, revision and idempotency conflict, exact rating, period boundaries, immutable charge and adjustment, cancellation, partial run results, unknown remote effects and replay, coverage and redaction. Inject qualified dependencies and deterministic time, seed only synthetic data; denied/unavailable dependencies fail closed. Test doubles must expose the same contracts, not new production routes or privileged bypasses.
- Source-owned permission, event, message, help and setting declarations derive from the exact tables here. Validation schemas reject unknown fields and wrong discriminants, including unsupported operation names; limits and defaults are given above. For a record or event schema, use the declared types plus the lifecycle invariants. Bind each public operation to its exact permission and surface, and test both direct and HTTP invocation.


Apply G2 implementation completion, G3 independent artefact acceptance and G4 integrated application acceptance as defined in the development protocol. Assess supported native and enabled external/downstream, recurring and presentation modes separately; optional absence is a tested behaviour, not an exemption. Evidence belongs in the implementation/acceptance repository.

| Gate | Outcome / requirement reference | Acceptance condition |
|---|---|---|
| G2 | BIL-01–06 and BIL-S01–06; §§1–6 | Complete implemented typed contract, HTTP mapping, permissions, data model/migrations, settings, errors, events, help/messages, lifecycle and optional workspace agree with approved design; no stubs or private consumer responsibilities |
| G3 | Independent native consumption | Fresh minimal consumer from root CONTRACT.md alone creates arrangement, receives qualified evidence, previews, approves/finalises one-off, supplier and recurring usage charges, disputes and adjusts; no Invoice, Accounting, payment, GUI or external charge provider needed for independently authorised native charge |
| G3 | Rating and periods | Exact expected values for inclusive/exclusive qualified tax, discounts, included quantities, tiered pricing, FX, rounding/residual, zero/negative corrections, monthly anchor, leap year, DST gap/fold, boundary instants, mid-period changes, advance/arrears and late evidence; unresolved mandatory facts hold rather than fabricate |
| G3 | Integrity and concurrency | Duplicate/reordered source events, concurrent runs/commands, stale revisions, changed approvals, conflicting idempotency keys, cancellation and restart cannot duplicate original, adjustment, invoice intent or payment instruction; final history remains reproducible |
| G3 | Dispute and remedies | Own-party access, contested amount, independent decision, bounded credit, appeal, correction and closure; no implied invoice credit or refund, lawful remedy remains pending on unavailable provider |
| G3 | Handoff and external authority | Qualified independent confirmations, partial and unknown results, read-back and duplicate delivery, refund eligibility, provider outage/unsupported action, freeze/cutover with no gaps/overlap, rollback via new reconciled epoch; no fallback or invented receipts |
| G3 | IAM, privacy and procedures | Exercise every typed/HTTP permission, guest/representative, tenant/group and entity separation, revoked membership, scope/field restrictions, cross-tenant negative cases, direct API procedure bypass, step-up/dual approval, malicious input, export/hold/erasure and no secret leakage |
| G3 | Evidence and diagnostics | Standard/controlled/critical evidence guarantees, crash between prepare/receipt/commit, unavailable Audit/Logging/transport, replay and coverage gaps; no false receipt, no weakened critical control, diagnostic failure independent |
| G3 | Persistence and recovery | Real approved transactional store, migrations, role/RLS and cross-owner denial, restart and restore with reconciled checkpoints, archive/import portability, bounded jobs and DB-01; no fallback storage, no private schema joins |
| G3 | Operational limits | Measure §5 load, latency, run progress, saturation, queue lag, retry/backpressure and recovery targets with documented environment and dependency observations; preserve correctness at limits; verify settings precedence and upgrade compatibility |
| G3 | Reporting and disclosure | Native summaries reconcile to authorised charge facts by currency/direction and revisions, distinct draft/final/adjustment, coverage and freshness; optional report/search/cache absence or revocation never exposes stale/unauthorised records |
| G3 | Presentation completeness and state fidelity | Independently compose headless and enabled workspace and each embedding from the public contract. Every §6 screen, field, action, status and journey maps to §3/§4; no service-only command exposed as ordinary human action. Compare all amounts, counts, currency, interval, progress, source coverage and certainty against authoritative results; no invented success, duplicate effect or misleading zero. Exercise direct links, denied/stale/held/pending/unknown, correction, recovery and scope change. |
| G3 | Visual quality and adaptive presentation | Apply UX-01–12 and Presentation Standard §8 at 320/390/768/1024/1440/1920 CSS px, tablet orientations, narrow embedded containers, zoom/reflow, touch and keyboard, light/dark/high contrast and locale expansion/RTL. Record representative screenshots of every screen group, primary/recovery states and owner visual review against accepted Logging/Configuration references; verify token use, readable hierarchy, exact monetary alignment, labelled charts/tables and no clipped information, obscured focus or unintended page overflow. |
| G3 | Usability and accessibility | Observe representative first-time customer, billing operator, finance/approver and administrator completing the applicable §6 journeys using only inline guidance and optional native help. Require completion without facilitator instruction or critical navigation/action error for each scripted core task; every participant must distinguish preview from final charge and pending/unknown from confirmed downstream effect. Record assistance, backtracking, error recovery and friction; resolve material findings before acceptance. Keyboard and screen-reader completion, visible focus, target sizes, reduced motion and WCAG 2.2 AA; no serious/critical axe findings in light/dark; manual verification required. |
| G3 | Help, messages and protected presentation | Complete en-GB resources and enabled alternative locale/fallback, plural/parameter validation, audience-safe contextual help, essential inline instructions without Help, no private resource bundle. Verify anti-framing, no-store, referrer and safe render requirements, no personal detail in titles/URLs and reauthorisation of embedded/linked data. |
| G3 | Composition | One documented call, applicable ≤50 capability-specific host lines, framework-independent core, actual compatible provider declarations, no circular imports or private cross-owner interfaces |
| G4 | Integrated commerce | Real source owner → Billing → Invoice/Accounting and optionally Payment Gateway/Subscription/Checkout; separate confirmed charge, issued document, financial result, payment and entitlement; source corrections and interrupted workflow reconcile with no double charging |
| G4 | Composed visual and journey acceptance | Exercise Billing in actual host shell, shared theme and UI with genuine authorised source and destination interactions, including customer/guest, staff and approval journeys on desktop, tablet and mobile. Record manual visual/usability approval separately from automated accessibility/functional evidence; no duplicate host logic or weakened scope/authority. |
| G4 | Integrated governance and operations | Actual IAM, legal/privacy, settings, Clock, Audit, Logging, scheduler/transport and applicable notices, procedures, reporting and GUI bindings; end-to-end isolation, recovery, compatible upgrade and installation acceptance; upstream required infrastructure evidence and host composition measured |

No unresolved conceptual ownership or interface requirement is identified within the defined scope. The provider inputs, outputs, authority and absence behaviour in §§2–5 define the required conceptual integration boundaries; a provider's implementation or publication status does not alter these requirements. Compatible actual contracts and qualified operational providers are prerequisites for implementation and later acceptance of their affected modes, not additional conceptual design decisions. Tax and consumer-law qualification remains transaction/jurisdiction-specific, not an implementation agent's discretionary policy.

## UUID Generator dependency binding

Provider: `UUIDGenerator` contract version 1 (`1.0.0-target`), root package `@nuxt-layers/uuid-generator`; consult its root `CONTRACT.md`. This is a required dependency for owned identities. The published target is sufficient for implementation and isolated contract substitutes, not proof of installed or operational compatibility.

Use the synchronous `generate-uuid` operation, `generateUuid(7)`. Accept only `result.ok === true` with the requested supported version, RFC variant 2, canonical lowercase `result.value.text` and matching 16-octet bytes; project the text to any existing owner-local ID-only binding. 
Use the published `validate-uuid` operation, `validateUuid(input, 7)` for newly allocated v7 identifiers; use `validateUuid(input)` for existing supported v4/v7 identifiers, and accept only `ok: true, value: true`; use `formatUuid` for canonical conversion where needed. Reject malformed or inappropriate versions using the existing owner error contract. Do not change existing owner-local signatures or pass business context into the UUID library. No new host business service or provider API is implied.

Refuse the affected new allocation or admission using the owner's existing failure result; do not fabricate an identifier or silently fall back. Map `ok: false` or invalid provider output safely at the owner boundary without disclosing raw identifiers or provider exceptions. The record owner enforces scope and atomic uniqueness; retry a confirmed collision only within its bounded policy, never overwrite, and preserve an already allocated identifier on command replay or import. UUID validity does not grant access, prove existence, or establish trusted time. Test-only substitutes reproduce both successful and failed typed results; operational use requires independently accepted compatible revisions.


## Pricing compatibility v1 — additive target binding

The authoritative source is Pricing's root CONTRACT.md (target v1); use only its public types and typed service. This section coordinates the approved owner boundary; it is not a release, implementation or change to legacy public shapes. Reference resolution, scope, purpose, actor, deadline and permission are independently qualified before every call; no browser-supplied authority. No consumer price calculation, storage access, synchronous reverse dependency or speculative fallback. Unknown effect reconciles by the original operation identity and stable key; new keys must not be used to hide uncertainty.


The existing PriceDecision and TypedQualificationPort<'price-decision'|'quote'> remain unchanged for compatible sources that actually provide every rating field. Pricing owns rate selection, tiers, discounts, tax determination and rounding in native rated mode. Do not reverse-engineer rate, bands, rule application, tax percentage or FX from a completed amount.

```ts
export type PricingRatedPricePort = import('@nuxt-layers/pricing/contracts').CommercialPricingFacetV1.Service
export type PricingRatedEvidence = import('@nuxt-layers/pricing/contracts').CommercialPricingFacetV1.CommercialDecision
```

The additive Pricing binding sends seller, buyer, agreement and source offer from trusted commercial evidence, exact period aggregate quantity and unit, currency and applicable pinned Pricing revision, period service/pricing instant and qualified tax/eligibility/rate facts. Use recordPriceDecision with stable billing intent/component key and persist decision ref, digest, immutable revision, line identity and exact components; use getPriceDecision or getQuote plus verifyQuote for an existing pinned basis. Only complete line coverage, qualified tax and correct currency/quantity/revision permit a charge. For a single uniform published rate and source-supplied full rating metadata, an adapter may map to legacy PriceDecision unchanged; if the legacy rate/tier/tax structure is not supplied, use the exact rated evidence and do not manufacture fields. Billing owns period, proration, billable quantity, charge, direction, agreement/change authority, and invoice evidence; independent pricing cannot be substituted at charge time. If a proration/rating needs a newly priced quantity, submit that quantity to Pricing or use Pricing allocateAmounts for a qualified original line; do not independently reapply discount tiers or tax. Partial, unavailable or pending results hold affected assessment. A Pricing receipt does not establish charge or payment. Other rated-price providers retain their existing public interfaces.
