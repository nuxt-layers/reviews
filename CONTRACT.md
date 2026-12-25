# Reviews public contract

| Item | Definition |
|---|---|
| Artefact | Reviews — platform capability, service subtype; framework-independent TypeScript core with optional Nuxt adapter and presentation |
| Package | `@nuxt-layers/reviews` |
| Contract | Reviews **1.0.0-target**, compatibility 1 |
| Status | Target contract and declarations only. No implementation, package release, runtime exports, tests or independent conformance verification exist. Not an accepted operational dependency. |

Reviews lets customers describe and rate genuine experiences with identifiable products, services, sellers and venues. It collects feedback fairly, assesses claims against source evidence, screens submissions, publishes and corrects them accountably, handles merchant replies and disputes, and supplies review lists and explainable rating summaries. This document is the complete consumer interface: a consumer can compose it, mock it and implement against it without reading Reviews source or design documents. Governing documents are named by entry in [RESOURCES.md](RESOURCES.md).

The words MUST, MUST NOT and MAY state requirements.

## Responsibility boundary

Reviews owns: review eligibility rules applied to source facts; submissions and immutable revisions; verification assessments; invitation redemption; disclosure; publication and withdrawal; merchant replies; lifecycle receipts; flags and referrals; review aggregates; external source synchronisation; its events, store, permissions, errors, settings, tasks, screens, help and messages. It does not attest product quality or the truth of an opinion.

| Outside Reviews | Owner |
|---|---|
| Subject definition, availability, ownership, visibility; purchases, fulfilment and issue of experience codes | Product, Marketplace, Publisher, Order, Booking or the accountable service owner. Invoice may display an issuer's code |
| Identity, guest sessions, memberships, representation, access decisions | IAM suite through IAM Integration and Authentication |
| Independent evidence findings; content safety detection; serious fraud, abuse and appeals | Verification; Content Security; Moderation |
| Legal duties, rights requests, holds, governed policy and procedures | Legal Compliance, Privacy, Policy, Workflow |
| Discussions, complaint resolution, quality assurance, recommendation | Comments Engine, the service owner, Quality, the host |
| External connectors and credentials, discovery, SEO, saved multi-source reports | Integrations, Search, SEO or Publisher, Reporting |
| Time, identifiers, settings, audit custody, diagnostics, message transport, notices | Clock, UUID Generator, Configuration, Audit, Logging, Message Queue, Notifications |

A host MUST NOT implement review rules, stores, adapters, relays or permission mapping.

## Install

Declare `"@nuxt-layers/reviews": "github:nuxt-layers/reviews#master"` once an accepted revision exists, and let the lockfile resolve it. ESM, compiled JavaScript with declarations, Node server core with no Nuxt dependency. No installation scripts. Do not import internal paths or read the Reviews schema.

| Public entry point | Exports |
|---|---|
| `@nuxt-layers/reviews` | `composeReviews`, `ReviewsRuntime`, `ReviewsBindings`, `ReviewsService`, all contract types |
| `@nuxt-layers/reviews/contracts` | Browser-safe types, `REVIEWS_PERMISSIONS`, `REVIEWS_EVENT_TYPES`, `REVIEWS_ERROR_CATALOGUE`, `reviewsSettings`, input schemas; no server code |
| `@nuxt-layers/reviews/nuxt` | Optional Nuxt layer: HTTP routes, `useReviews()`, screens and embed, help and messages; `provideReviewsRuntime(runtime)` |
| `@nuxt-layers/reviews/testing` | `createReviewsDouble` and provider substitutes; refused outside test configuration |

```ts
import { composeReviews, type ReviewsBindings } from '@nuxt-layers/reviews'

export async function startReviews<E>(bindings: ReviewsBindings<E>) {
  const runtime = composeReviews(bindings, { http: true, presentation: true })
  const ready = await runtime.initialise()
  if (!ready.ok) throw new Error(ready.error.code)
  return runtime
}
```

With Nuxt, add `extends: ['@nuxt-layers/reviews/nuxt']` with the accepted UI and Theme Manager layers, then call `provideReviewsRuntime(runtime)` once on the server. Registering the same instance again has no effect; a different instance is refused. The complete artefact-specific host setup MUST stay within 50 non-blank lines.

```ts
export declare function composeReviews<E>(bindings: ReviewsBindings<E>,
  options?: ReviewsOptions): ReviewsRuntime<E>

export interface ReviewsOptions {
  http?: boolean                 // default false
  presentation?: false | true | { routeBase?: string; screens?: readonly ScreenKey[] }  // default false; requires http
  mode?: 'operational' | 'test'  // default 'operational'; test substitutes are refused when operational
}
export interface ReviewsRuntime<E> {
  readonly service: ReviewsService<E>
  readonly permissions: readonly PermissionDefinition[]
  readonly tasks: readonly ReviewsTask[]
  readonly inspection: { registration: SourceRegistration; port: SourceInspectionPort }  // for Content Security
  acceptScreeningEvent(event: ContentSecurityEvent): Promise<Result<{ outcome: 'accepted' | 'duplicate' }>>
  initialise(): Promise<Result<Health>>   // validate, migrate check, reconcile, then accept work
  relay(limit?: number): Promise<Result<RelayReport>>   // 1–100, default 100
  shutdown(deadline: Instant): Promise<void>            // stop intake, drain, release leases
}
export interface ReviewsTask { name: 'reviews.due-work' | 'reviews.daily' | 'reviews.outbox'
  every: '5m' | '24h' | '1m'; run(): Promise<WorkReport> }
export interface RelayReport { handedOff: number; pending: number; unknown: number }
```

`composeReviews` performs no input or output. `initialise` is idempotent and MUST succeed before any other call; earlier calls fail with `reviews.dependency_unavailable`. `shutdown` closes only resources Reviews opened.

## Settings

Reviews reads no environment variables and holds no secrets. It registers `reviewsSettings` with Configuration; the host adds that array to its one Configuration catalogue. Keys below carry the `reviews.` prefix. Installation values use Configuration `platform` scope. Where subject-kind variation is allowed it is a map inside the value, keyed by subject kind. Precedence is subject-kind entry, tenant, installation, default. A narrower value never weakens a legal or security floor.

| Key | Type and default | Scope and bounds | Effect |
|---|---|---|---|
| `enabled` | boolean, `true` | platform, tenant | `false` refuses new submissions and claims; reading, withdrawal and rights work continue |
| `rating-profiles` | list of `RatingProfile`; default one profile with no dimensions | tenant, subject kind; 0–8 dimensions | Applies to future revisions |
| `max-review-chars` / `max-reply-chars` | integer 4000 / 2000 | tenant; 1–4000 / 1–2000 | Applies prospectively |
| `page-size` | integer 20 | tenant; 1–100 | Default page size |
| `cohort-minimum` | integer 5 | tenant; 5–100 | Public aggregate suppression; a legal floor may raise it |
| `claim-failure-limit` / `submit-hourly-limit` | integer 5 / 10 | tenant; 1–5 per 15 minutes / 1–10 per hour | Rate limits |
| `verification-max-age-hours` / `provider-max-age-hours` | integer 24 / 24 | tenant; 1–24 | Older evidence displays as unknown or stale |
| `provider-mode` / `invited-guest-mode` | boolean `false` / `false` | tenant | Enabling requires a ready provider and applicable policy, otherwise the change is refused |
| `worker-batch` / `export-rows` | integer 100 / 10000 | platform, tenant; 1–100 / 1–10000 | Work and export bounds |
| `cache-seconds` | integer 60 | tenant; 0–60 | 0 disables caching |
| `retention-profile` | durations in *Data protection and retention* | platform, tenant | Qualified legal constraints override; no unbounded hold |

```ts
export interface RatingProfile { id: string; version: number; subjectKinds?: readonly SubjectKind[]
  dimensions: readonly { key: string; labelKey: string }[] }  // 0–8; a changed meaning needs a new key
```

Governed rules are not settings. Eligible experience kinds, verified-only publication, guest and unverified modes, the review window (default 365 days), incentive and conflict rules, visibility and appeals, legal suppression and required procedures come from Policy. Defaults where Policy positively states no applicable policy: signed-in unverified reviews allowed; invited guests only with an issuer; 365-day window; no incentives unless qualified lawful and disclosed; independent publication after qualified screening. An unavailable or uncertain policy refuses the affected action.

## Host passes

The host supplies already composed providers. Reviews owns every mapping from them.

```ts
export interface ReviewsBindings<E> {
  pool: PgPool                       // PostgreSQL 18, Reviews migration and runtime roles
  iam: AccessPort<E>                 // IAM Integration scoped facet
  workload: () => Promise<E>         // trusted Reviews service event for background work
  configuration: ConfigurationPort
  clock: ClockPort & { readAssurance(): Promise<TimeAssurance> }
  contentSecurity: () => ContentSecurityBinding<E>   // resolved by initialise
  inspectionSource: { installationId: Id; authorityRef: Ref; materialFormat: Code }
  audit: AuditIntakePort<E>
  logging: LoggingPort
  privacy: PrivacyPort<E>
  legal: LegalConstraintPort<E>
  policy: PolicyPort<E>
  subjects: readonly SubjectSource[]        // at least one
  experiences?: readonly ExperienceSource[] // purchase, booking or invitation modes
  workflow?: WorkflowPort<E>
  moderation?: ModerationPort
  verification?: VerificationPort
  provider?: ProviderPort
  guest?: GuestAuthenticationPort           // required for invited-guest mode
  authorNames?: AuthorNamePort              // consented display names
  messageQueue?: MessageQueuePort
  cache?: CachePort
}
export type PgPool = { connect(): Promise<{ query(sql: string, values?: unknown[]):
  Promise<{ rows: unknown[]; rowCount: number | null }>; release(): void }> }
export interface ClockPort { now(): string }
export interface TimeAssurance { assured: boolean; observedAt: Instant; validUntil: Instant }
```

Reviews imports these libraries directly and takes no binding for them: UUID Generator (`generateUuid` version 7 for owned identifiers, `validateUuid` for supplied ones; a failure refuses the creation) and Error Normalisation (`normaliseError` with `REVIEWS_ERROR_CATALOGUE`).

### Providers with published interfaces

Each port is the named subset of the provider's public interface, with its own types and failure behaviour.

| Port | Definition | Behaviour when unavailable |
|---|---|---|
| `AccessPort<E>` | IAM Integration `ScopedIAM<E>`: `resolveScopedCaller(event)`, `decideScoped(event, input)`, using the caller, decision input and decision types that contract publishes | Every protected operation refuses; unavailable is never treated as unauthenticated |
| `ConfigurationPort` | Configuration's `resolveScopeEffective` server function, passed in by the host with a trusted service subject | Affected operations refuse; no silent default replaces a configured value |
| `ContentSecurityBinding<E>` | Content Security `requestAssessment`, `getAssessment`, `getEligibility`, `listInvalidations` and source notices; see *Content screening* | Nothing new is admitted or published |
| `AuditIntakePort<E>` | Audit `submit(event, assertion)` | Ordinary evidence stays pending and is retried; critical actions are held |
| `LoggingPort` | Logging `submit`, `submitDurable` | Committed work stands; a local health counter records the gap |
| `PrivacyPort<E>` | Privacy `resolveDisclosure`, `resolveRetention` | Affected disclosure or disposal refuses |
| `LegalConstraintPort<E>` | Legal Compliance `getQualifiedConstraints` | Affected action or disposal refuses |
| `PolicyPort<E>` | Policy `registerDefinitions`, `evaluatePolicy`, `qualifyEvaluation` | Affected action refuses |
| `MessageQueuePort` | Message Queue `handoff(context, claim, source)`; Reviews implements the source claim | Events stay in the outbox; no delivery is claimed |

```ts
import type { ScopedIAM, ScopedIAMPermission } from '@nuxt-layers/iam-integration'
import type { ConfigurationSubject, ScopeContext, ScopeEffectiveAnswer } from '@nuxt-layers/configuration/contracts'
import type { Code, Ref, ContentSecurityService, SourceRegistration, SourceInspectionPort,
  SourceNotice, ContentSecurityEvent } from '@nuxt-layers/content-security/contracts'
import type { Cooperation } from '@nuxt-layers/content-security/core'
import type { Audit } from '@nuxt-layers/audit'
import type { LoggingService } from '@nuxt-layers/logging'
import type { PrivacyService } from '@nuxt-layers/privacy'
import type { LegalCompliance } from '@nuxt-layers/legal-compliance'
import type { PolicyService } from '@nuxt-layers/policy'
import type { MqService } from '@nuxt-layers/message-queue/server'

export type PermissionDefinition = ScopedIAMPermission
export type AccessPort<E> = ScopedIAM<E>
export interface ConfigurationPort {
  subject(): Promise<ConfigurationSubject>            // the Reviews service identity
  resolveScopeEffective(caller: ConfigurationSubject, input: { context: ScopeContext;
    keys: readonly string[]; atomicRequired: true }): Promise<ScopeEffectiveAnswer>
}
export interface ContentSecurityBinding<E> {
  service: Pick<ContentSecurityService<E>, 'requestAssessment' | 'getAssessment' | 'getEligibility' | 'listInvalidations'>
  cooperation: Cooperation<E>                         // acceptNotice(context, SourceNotice)
}
export type AuditIntakePort<E> = Pick<Audit<E>, 'submit'>                          // Audit
export type LoggingPort = Pick<LoggingService, 'submit' | 'submitDurable'>         // Logging
export type PrivacyPort<E> = Pick<PrivacyService<E>, 'resolveDisclosure' | 'resolveRetention'>
export type LegalConstraintPort<E> = Pick<LegalCompliance<E>, 'getQualifiedConstraints'>
export type PolicyPort<E> = Pick<PolicyService<E>, 'registerDefinitions' | 'evaluatePolicy' | 'qualifyEvaluation'>
export type MessageQueuePort = Pick<MqService<unknown>, 'handoff'>                       // Message Queue
```

The imported names are those in each owner's published target contract. No provider package has a release yet, so an implementation confirms each export against the revision its lockfile resolves and keeps the operation signatures.

### Content screening

Reviews is a Content Security source. The host composes Reviews first (which performs no input or output), passes `runtime.inspection` into Content Security's `inspection` list, then calls `initialise`. The Reviews service identity needs Content Security's `assess` and `read` permissions.

- **Registration:** `owner: 'reviews'`, installation partition from `inspectionSource`, resource types `review-revision` and `reply-revision`, one material format: the code Content Security's effective coverage declares for UTF-8 plain text. Without that coverage, submission refuses.
- **Material:** every user-authored string that can be published, as parts `title`, `body` and `disclosure` (the incentive or conflict description), in that order, absent ones omitted. `revision` is the content revision number as text; the SHA-256 digest and byte count cover the parts' UTF-8 bytes concatenated in order; each part carries its own. A rating with no text is still assessed, as empty material.
- **Access:** requests use a `reference` grant. `open` returns only the exact quarantined or current revision for the bound recipient, purpose, digest and deadline; `release` confirms that the temporary access ended.
- **Stages:** `admission` before a revision is stored as ordinary data; `exposure` at publication and again at disclosure when the qualification has expired. Audience is `public` for a public subject, otherwise `restricted`.
- **Result:** `clean` only when `getEligibility` answers `outcome: 'satisfied'`, `complete`, `validity: 'current'`, no `indicator` and unexpired, for the exact material. An indicator from the `malware`, `active-content`, `link-threat` or `text-threat` check is `unsafe`; any other indicator is `flagged`; everything else is `unknown`.
- **Change:** Reviews sends `material-changed`, `material-deleted` or `permission-revoked` notices with a gap-free sequence per partition, reads `listInvalidations` in due work, and restricts a published item whose evidence is revoked, stale or superseded. Content Security events delivered to `acceptScreeningEvent` are deduplicated by event identifier and only prompt an earlier re-read; they never establish clearance, and a lost event is recovered through `listInvalidations`.

Reviews calls `decideScoped` with `permission` from *Permissions* and a resource `{ owner: 'reviews', type: 'reviews', id, scope }` whose declared facts are `recordKind`, `authorPrincipalId`, `subjectKind` and `representedByCaller`. `deny`, `step-up` and `unavailable` are refusals.

### Reviews-owned ports

A provider satisfies these when it publishes matching operations; Reviews ships the mapping. Until then the mode that needs the port is unavailable. Every reply is qualified:

```ts
export type SourceReply<T> =
  | { outcome: 'verified'; value: T; revision: string; observedAt: Instant; validUntil: Instant; receiptRef: string }
  | { outcome: 'refused' | 'pending' | 'unknown'; reason?: string; reference?: string }
export interface SourceRequest { tenantId: Id; requestId: Id; correlationId: Id; purpose: string; deadline: Instant }

export interface SubjectSource {
  owner: string; kinds: readonly SubjectKind[]
  resolveSubject(c: SourceRequest, subject: SubjectRef): Promise<SourceReply<SubjectFacts>>
  resolveRepresentation(c: SourceRequest, input: { subject: SubjectRef; principalId: Id }):
    Promise<SourceReply<{ represents: boolean }>>
}
export interface SubjectFacts { exists: boolean; visibility: 'public' | 'restricted' | 'retired'
  owningGroupId: Id; experienceKinds: readonly ('purchase' | 'service' | 'visit' | 'use')[]; labelKey?: string; label?: string }

export interface ExperienceSource {
  issuer: string
  getExperience(c: SourceRequest, input: { subject: SubjectRef; experienceRef: ExperienceRef; principalId: Id }):
    Promise<SourceReply<ExperienceEvidence>>
  qualifyInvitation?(c: SourceRequest, input: { token: string; use: 'redeem' | 'guest-access' }):
    Promise<SourceReply<QualifiedInvitation>>   // never consumes the token
}
export interface ExperienceEvidence { subject: SubjectRef; principalId: Id; kind: 'purchase' | 'service'
  state: 'completed' | 'cancelled' | 'reversed' | 'incomplete'; occurredAt?: Instant; evidenceRef: string }
export interface QualifiedInvitation {
  entitlementRef: string; subject: SubjectRef; experienceRef: ExperienceRef
  recipient: { kind: 'principal'; principalId: Id } | { kind: 'guest'; deliveryTarget: string }
  expiresAt: Instant; sourceSequence: number; revoked: boolean; evidenceRef: string
}

export interface WorkflowPort<E> {
  requestApproval(c: E, input: { binding: ProcedureSourceBinding; requirementRef: string; operationKey: Id }):
    Promise<SourceReply<{ caseRef: string }>>
  getOutcome(c: E, input: { caseRef: string; binding: ProcedureSourceBinding }):
    Promise<SourceReply<{ qualification: 'current' | 'invalid' | 'pending'; approved: boolean }>>
}
export interface ProcedureSourceBinding { action: string; resourceId: Id; revision: Revision
  proposalDigest: string; actorId: Id }

export interface ModerationPort {
  referCase(c: SourceRequest, input: ModerationReferral): Promise<SourceReply<{ caseRef: string;
    state: 'pending' | 'accepted' | 'declined' }>>
  getDecision(c: SourceRequest, input: { decisionRef: string }): Promise<SourceReply<ModerationDecision>>
}
export interface ModerationReferral { target: ResourceTarget; category: FlagReason; note?: string; decisionRef?: string }
export interface ResourceTarget { owner: 'reviews'; type: 'review-revision'; reviewId: Id; revision: Revision }
export interface ModerationDecision { decisionRef: string; caseRef: string; target: ResourceTarget
  effect: 'none' | 'suspend' | 'withhold' | 'reject' | 'restore' }

export interface VerificationPort {   // supplements source evidence; never manufactures fulfilment
  getFinding(c: SourceRequest, input: { principalId: Id; evidenceRef: string }):
    Promise<SourceReply<{ finding: 'supports' | 'contradicts' | 'inconclusive' }>>
}
export interface ProviderPort {   // Integrations
  submitOperation(c: SourceRequest, input: { connectionRef: string; action: 'pull' | 'reply'; checkpoint?: string;
    reply?: { remoteId: string; body: string; locale: string } }): Promise<SourceReply<{ operationRef: string }>>
  getAttempt(c: SourceRequest, input: { operationRef: string }):
    Promise<SourceReply<{ state: 'pending' | 'confirmed' | 'refused' | 'unknown' }>>
}
export interface GuestAuthenticationPort {   // Authentication guest-authentication
  issueGuestChallenge(input: { source: 'reviews'; eligibility: GuestEligibility; deliveryTarget: string }): Promise<unknown>
  revokeGuestGrant(input: { source: 'reviews'; eligibilityRef: string; sourceSequence: number; reason: string }): Promise<unknown>
}
export interface GuestEligibility { eligibilityRef: string; sourceRevision: string; sourceSequence: number
  installationId: string; tenantId: string; owningGroupId: string; purpose: 'review'
  resourceRef: string; permittedOperations: readonly PermissionName[]; expiresAt: string }
export interface AuthorNamePort {   // called only with recorded consent and lawful disclosure
  resolveDisplayName(c: SourceRequest, input: { principalId: Id }): Promise<SourceReply<{ displayName: string }>>
}
export interface CachePort { get(key: string): Promise<string | null>; set(key: string, value: string, ttlSeconds: number): Promise<void>
  invalidate(prefix: string): Promise<void> }
```

### Consumer obligations

- A subject or experience source MUST return current facts for the exact tenant and reference, and `unknown` rather than a guess. Reviews treats `unknown` as neither denial nor permission.
- An invitation token MUST hold at least 128 bits of randomness, be opaque, single purpose, scoped to tenant, subject, experience and recipient, expire and be revocable, and encode no private facts. The issuer keeps no redemption state; Reviews redeems.
- A source whose facts change (cancellation, reversal, retirement) SHOULD answer the next read with the new revision; Reviews re-reads at least every `verification-max-age-hours`.
- A port implementation MUST honour `deadline` (at most 30 seconds) and be idempotent for a repeated `requestId`.

## Client and server functions

### Calling conventions

```ts
export type Id = string            // canonical lowercase UUID
export type Instant = string       // UTC ISO 8601 with milliseconds
export type LocalDate = string     // YYYY-MM-DD
export type Revision = number      // positive integer
export type Result<T> = { ok: true; value: T } | { ok: false; error: ReviewsError }
export interface Command { requestId: Id; correlationId?: Id }
export interface Change extends Command { expectedRevision: Revision }
export interface PageRequest { cursor?: string; limit?: number }   // 1–100, default page-size
export interface Page<T> { items: readonly T[]; nextCursor?: string; asOf: Instant; checkpoint: string
  completeness: 'complete' | 'partial' }
export type Outcome = 'committed' | 'rejected' | 'not-committed' | 'pending' | 'cancelled' | 'uncertain' | 'unknown' | 'duplicate'
export interface Receipt {
  requestId: Id; outcome: Outcome; originalOutcome?: Exclude<Outcome, 'duplicate'>
  resourceRef?: { type: 'review' | 'reply' | 'claim' | 'flag' | 'referral' | 'export' | 'task'; id: Id }
  revision?: Revision; state?: string; nextAction?: string; taskId?: Id; observedAt: Instant; errorCode?: ReviewsErrorCode
}
```

Every method takes the host's server event first. The caller, tenant and owning group come from `iam`; a body never supplies identity or scope; an unauthenticated request carries the `public` caller assertion with the tenant the host has bound. Unknown input fields are refused. A command body is at most 32 KiB. A query returns safe projections only; absent and not disclosable are indistinguishable; empty differs from unavailable, which is an error.

### Shared types

```ts
export type SubjectKind = string   // ^[a-z][a-z0-9-]{0,39}$
export interface SubjectRef { owner: string; kind: SubjectKind; id: string }
export interface ExperienceRef { issuer: string; id: string }
export type Rating = 1 | 2 | 3 | 4 | 5
export type VerificationClass = 'unverified' | 'pending' | 'verified-purchase' | 'verified-service' | 'revoked' | 'unknown'
export type RevisionState = 'pending' | 'withheld' | 'rejected' | 'published' | 'superseded' | 'withdrawn'
export type Lifecycle = 'active' | 'withdrawn' | 'erased'
export type ScreeningOutcome = 'clean' | 'flagged' | 'unsafe' | 'unknown'
export type FlagReason = 'spam' | 'authenticity' | 'conflict' | 'privacy' | 'abuse' | 'other'
export interface Disclosure { conflict: 'none' | 'declared'; incentive: 'none' | 'declared'; description?: string }  // ≤500

export interface ReviewContent {
  rating: Rating                       // never preselected
  title?: string                       // ≤120 code points, plain text
  body?: string                        // ≤max-review-chars, plain text
  locale: string                       // BCP 47 language of the original
  experienceOn: LocalDate | 'unknown'
  dimensions?: Readonly<Record<string, Rating>>   // keys of the named profile only
  profile: { id: string; version: number }
  disclosure: Disclosure               // description required when anything is declared
  displayChoice: 'pseudonym' | 'consented-name'
  nameConsent?: true                   // required for consented-name
}
export interface PublicReview {
  id: Id; subject: SubjectRef; revision: Revision; rating: Rating; dimensions: Readonly<Record<string, Rating>>
  profile: { id: string; version: number }; title?: string; body?: string; locale: string
  author: { kind: 'pseudonym' | 'name'; label: string }
  publishedAt: Instant; experienceOn: LocalDate | 'unknown'
  source: { kind: 'native' } | { kind: 'external'; label: string; method: string }
  verification: VerificationClass; disclosure: Disclosure; reply?: PublicReply
}
export interface PublicReply { body: string; locale: string; publishedAt: Instant; revision: Revision }
export interface RevisionView { number: Revision; state: RevisionState; content?: ReviewContent
  screening?: ScreeningOutcome; reason?: string; createdAt: Instant }
export interface OwnReview { id: Id; subject: SubjectRef; lifecycle: Lifecycle; recordRevision: Revision
  current: RevisionView; visible?: RevisionView; verification: VerificationClass; reply?: PublicReply
  actions: readonly ('edit' | 'resubmit' | 'withdraw' | 'refer')[] }
export interface OperatorReview extends Omit<OwnReview, 'actions'> { flags: number; referrals: number; ageSeconds: number
  actions: readonly ('publish' | 'withhold' | 'reject' | 'suspend' | 'restore' | 'refer')[] }
export interface ReplyView { reviewId: Id; recordRevision: Revision; current: { number: Revision; state: RevisionState;
  body?: string; locale: string; screening?: ScreeningOutcome; reason?: string }; visible?: PublicReply }
```

A pseudonym is a stable random label per author and tenant that cannot be reversed to a principal. A record's `recordRevision` is what `expectedRevision` compares; a content revision number identifies one immutable candidate. No public projection carries a principal identifier.

### Service

```ts
export interface ReviewsService<E> {
  getReviewInvitationEligibility(e: E, q: { subject: SubjectRef; experienceRef?: ExperienceRef }): Promise<Result<Eligibility>>
  requestGuestReviewAccess(e: E, c: Command & { issuer: string; token: string }): Promise<Result<{ accepted: true }>>
  redeemReviewInvitation(e: E, c: Command & { issuer: string; token: string }): Promise<Result<Receipt & { claimRef?: Id; expiresAt?: Instant }>>
  submitReview(e: E, c: Command & { subject: SubjectRef; claimRef?: Id; experienceRef?: ExperienceRef; content: ReviewContent }): Promise<Result<Receipt>>
  editReview(e: E, c: Change & { reviewId: Id; content: ReviewContent; resubmit?: true }): Promise<Result<Receipt>>
  withdrawReview(e: E, c: Change & { reviewId: Id; reason: string }): Promise<Result<Receipt>>
  screenReview(e: E, c: Command & { target: MaterialRef; assessmentId: string }): Promise<Result<Receipt>>
  requestReviewVisibilityChange(e: E, c: Change & { reviewId: Id; revision: Revision; reason: string;
    action: 'publish' | 'withhold' | 'reject' | 'suspend' | 'restore'; caseRef?: string }): Promise<Result<Receipt>>
  reassessVerification(e: E, c: Command & { reviewId: Id; sourceHint?: ExperienceRef }): Promise<Result<Receipt>>
  getReview(e: E, q: { reviewId: Id }): Promise<Result<PublicReview | OwnReview | OperatorReview>>
  listReviewsForResource(e: E, q: PageRequest & { subject: SubjectRef; rating?: Rating; source?: 'native' | 'external';
    verification?: 'all' | 'verified'; order?: 'newest' | 'oldest' | 'highest' | 'lowest' }): Promise<Result<Page<PublicReview>>>
  listMyReviews(e: E, q: PageRequest & { state?: RevisionState | Lifecycle }): Promise<Result<Page<OwnReview>>>
  listReviewQueue(e: E, q: PageRequest & { subject?: SubjectRef; state?: RevisionState; olderThanSeconds?: number;
    source?: 'native' | 'external'; flagged?: boolean }): Promise<Result<Page<OperatorReview>>>
  getReviewHistory(e: E, q: PageRequest & { reviewId: Id }): Promise<Result<Page<HistoryEntry>>>
  getVerificationProvenance(e: E, q: { reviewId: Id }): Promise<Result<Assessment>>
  submitReply(e: E, c: Command & { reviewId: Id; reviewRevision: Revision; expectedRevision?: Revision; body: string; locale: string }): Promise<Result<Receipt>>
  publishReply(e: E, c: Change & { reviewId: Id; replyRevision: Revision; caseRef?: string }): Promise<Result<Receipt>>
  withdrawReply(e: E, c: Change & { reviewId: Id; reason: string }): Promise<Result<Receipt>>
  listReplies(e: E, q: PageRequest & { subject: SubjectRef; state?: RevisionState }): Promise<Result<Page<ReplyView>>>
  flagReview(e: E, c: Command & { reviewId: Id; revision: Revision; reason: FlagReason; note?: string }): Promise<Result<Receipt>>
  resolveFlag(e: E, c: Change & { flagId: Id; disposition: 'upheld' | 'not-upheld' | 'referred'; reason: string }): Promise<Result<Receipt>>
  referReviewDispute(e: E, c: Command & { reviewId: Id; flagOrDecisionRef: Id; reason: FlagReason; note?: string }): Promise<Result<Receipt>>
  listDisputes(e: E, q: PageRequest & { subject?: SubjectRef; status?: ReferralState }): Promise<Result<Page<Referral>>>
  applyQualifiedModerationDecision(e: E, c: Change & { reviewId: Id; decisionRef: string }): Promise<Result<Receipt>>
  getReputationSummary(e: E, q: SummaryQuery): Promise<Result<RatingSummary>>
  recomputeAggregate(e: E, c: Command & { subject: SubjectRef }): Promise<Result<Receipt>>
  reconcileExternalReview(e: E, c: Command & ProviderBatch): Promise<Result<ProviderBatchResult>>
  requestProviderSync(e: E, c: Command & { connectionRef: string; action: 'pull' | 'reply'; reviewId?: Id; checkpoint?: string }): Promise<Result<Receipt>>
  getProviderReconciliation(e: E, q: PageRequest & { connectionRef?: string; subject?: SubjectRef; status?: ProviderSyncState }): Promise<Result<Page<ProviderStatus>>>
  requestExport(e: E, c: Command & ExportRequest): Promise<Result<Receipt>>
  getExport(e: E, q: { exportId: Id; purpose: string }): Promise<Result<ExportStatus>>
  getReportSource(e: E, q: ReportQuery): Promise<Result<ReportSlice>>
  getDiscoveryProjection(e: E, q: { checkpoint?: string; limit?: number; purpose: 'search' | 'seo' }): Promise<Result<DiscoverySlice>>
  getSettings(e: E, q: { subjectKind?: SubjectKind }): Promise<Result<EffectiveSettings>>
  getReceipt(e: E, q: { requestId: Id }): Promise<Result<Receipt>>
  listTasks(e: E, q: PageRequest & { state?: TaskState; type?: TaskType }): Promise<Result<Page<TaskView>>>
  controlTask(e: E, c: Change & { taskId: Id; action: 'retry' | 'cancel'; reason: string }): Promise<Result<Receipt>>
  runDueWork(e: E, c: { maxBatch?: number; deadline: Instant }): Promise<Result<WorkReport>>
  applyRightsDisposition(e: E, c: Command & RightsInstruction): Promise<Result<RightsResult>>
  getReviewHealth(e: E, q: Record<string, never>): Promise<Result<Health>>
}

export interface MaterialRef { type: 'review-revision' | 'reply-revision'; id: Id; revision: Revision; sha256: string; size: number }
export interface Eligibility { eligible: boolean; reasons: readonly string[]; profile?: RatingProfile
  submitBy?: Instant; policyRevision: string; existingReviewId?: Id; guestRequired?: boolean }
export interface HistoryEntry { revision: Revision; state: RevisionState; at: Instant; reason?: string; content?: ReviewContent }
export interface Assessment { reviewId: Id; number: Revision; class: VerificationClass; checkedAt: Instant
  validUntil?: Instant; reasonCode: string; sourceVersion?: string; evidenceRef?: string }
export type ReferralState = 'pending' | 'accepted' | 'declined' | 'unknown'
export interface Referral { id: Id; reviewId: Id; referralState: ReferralState
  enforcementState: 'not-requested' | 'applied' | 'refused' | 'unknown'; caseRef?: string; decisionRef?: string; createdAt: Instant }

export type Period = { kind: 'all' } | { kind: 'year'; year: number } | { kind: 'quarter'; year: number; quarter: 1 | 2 | 3 | 4 }
  | { kind: 'month'; year: number; month: number } | { kind: 'range'; from: Instant; to: Instant }
export interface SummaryQuery { subject: SubjectRef; period?: Period; source?: 'native' | { connectionRef: string }
  profile?: { id: string; version: number }; verification?: 'all' | 'verified' }
export interface RatingSummary {
  subject: SubjectRef; period: Period; source: 'native' | { connectionRef: string; label: string; method: string }
  profile: { id: string; version: number }; state: 'reported' | 'zero' | 'suppressed' | 'partial'
  count?: number; sum?: number; mean?: string                 // one decimal place, round half up
  distribution?: Readonly<Record<'1' | '2' | '3' | '4' | '5', number>>
  verifiedCount?: number; notVerifiedCount?: number
  dimensions?: readonly { key: string; count: number; sum: number; mean: string }[]
  methodRevision: string; asOf: Instant; checkpoint: string; rules: { eligible: readonly string[]; excluded: readonly string[] }
}

export interface ProviderBatch { connectionRef: string; previousCheckpoint?: string; nextCheckpoint: string
  evidenceRef: string; records: readonly ProviderRecord[] }   // ≤100 records, ≤1 MiB
export type ProviderRecord = { remoteId: string; sourceRevision: string
  rights: { display: boolean; reply: boolean; expiresAt?: Instant } } & (
  | { kind: 'review'; subject?: SubjectRef; rating: Rating; title?: string; body?: string; locale: string; publishedAt: Instant; authorLabel: string }
  | { kind: 'aggregate'; subject?: SubjectRef; count: number; mean: string; method: string; asOf: Instant }
  | { kind: 'deletion' })
export interface ProviderBatchResult { nextCheckpoint: string; records: readonly { remoteId: string
  disposition: 'accepted' | 'rejected' | 'duplicate' | 'pending' | 'unknown'; reason?: string }[] }
export type ProviderSyncState = 'current' | 'pending' | 'stale' | 'diverged' | 'suspended' | 'unknown'
export interface ProviderStatus { connectionRef: string; subject?: SubjectRef; state: ProviderSyncState
  checkpoint?: string; observedAt: Instant }

export interface ExportRequest { purpose: string; projection: 'published-reviews' | 'review-records' | 'aggregates'
  format: 'csv' | 'json'; subject?: SubjectRef; period?: Period }
export interface ExportStatus { exportId: Id; state: TaskState; asOf?: Instant; checkpoint?: string; rowCount?: number
  completeness?: 'complete'; expiresAt?: Instant
  download?: { contentType: string; byteLength: number; stream: ReadableStream<Uint8Array> } }

export interface ReportQuery { projection: 'review-facts' | 'aggregate-facts'; subject?: SubjectRef; period?: Period
  checkpoint?: string; limit?: number }
export interface ReportSlice { facts: readonly ReportFact[]; checkpoint: string; asOf: Instant; complete: boolean }
export interface ReportFact { factId: Id; revision: Revision; subject: SubjectRef; source: 'native' | 'external'
  status: RevisionState | Lifecycle; rating?: Rating; profileVersion?: number; verification: VerificationClass
  occurredAt: Instant; replied: boolean; respondedAt?: Instant; flagged: boolean; disputed: boolean; moderated: boolean; withdrawn: boolean }
export interface DiscoverySlice { checkpoint: string; complete: boolean; changes: readonly (
  | { kind: 'upsert'; review: PublicReview } | { kind: 'withdraw'; reviewId: Id; revision: Revision })[] }

export interface EffectiveSettings { revision: string; values: Readonly<Record<string, unknown>>
  provenance: Readonly<Record<string, 'default' | 'installation' | 'tenant' | 'subject-kind'>> }
export type TaskType = 'screening' | 'verification' | 'provider-sync' | 'referral' | 'aggregate-repair' | 'outbox'
  | 'expiry' | 'rights' | 'export' | 'guest-revocation'
export type TaskState = 'queued' | 'running' | 'waiting' | 'completed' | 'failed' | 'cancelled' | 'unknown'
export interface TaskView { id: Id; type: TaskType; state: TaskState; recordRevision: Revision; attempts: number
  nextDue?: Instant; deadline?: Instant; reason?: string; progress?: { done: number; total?: number } }
export interface WorkReport { claimed: number; completed: number; waiting: number; failed: number; unknown: number; nextDue?: Instant }
export interface RightsInstruction { authority: 'privacy' | 'legal-compliance'; instructionRef: string; instructionRevision: string
  action: 'restrict' | 'correct' | 'erase' | 'hold' | 'release-hold'
  targets: readonly { reviewId: Id; expectedRevision: Revision }[]; correction?: Partial<ReviewContent> }  // ≤100
export interface RightsResult { results: readonly { reviewId: Id; disposition: 'applied' | 'refused' | 'pending'; reason?: string }[] }
export interface Health { ready: boolean; observedAt: Instant
  modes: Readonly<Record<'native' | 'guest' | 'provider' | 'moderation' | 'procedures' | 'presentation', 'ready' | 'degraded' | 'off'>>
  backlog: { due: number; oldestDueSeconds: number; outbox: number; auditPending: number; unknown: number }
  constraints: readonly string[] }
```

### HTTP interface

Optional, under `/api/reviews/v1`, JSON UTF-8. The path identifier is authoritative and a conflicting body identifier is refused. No secrets in query strings; tokens travel in the body. Cross-site request forgery protection applies to every state change. `requestId` travels in the body. Every HTTP call applies the same checks as the typed call.

| Operation | Method and path | Permission |
|---|---|---|
| getReviewInvitationEligibility | GET /subjects/:subjectId/eligibility | reviews:submit |
| requestGuestReviewAccess | POST /claims/guest-access | none; rate limited |
| redeemReviewInvitation | POST /claims/redeem | reviews:redeem |
| submitReview | POST /reviews | reviews:submit |
| editReview | PATCH /reviews/:id | reviews:edit |
| withdrawReview | POST /reviews/:id/withdraw | reviews:withdraw |
| requestReviewVisibilityChange | POST /reviews/:id/visibility | reviews:publish |
| reassessVerification | POST /reviews/:id/verification/reassess | reviews:verify |
| getReview | GET /reviews/:id | public, or reviews:view |
| listReviewsForResource | GET /subjects/:subjectId/reviews | public, or reviews:view |
| listMyReviews | GET /me/reviews | reviews:view |
| listReviewQueue | GET /queue | reviews:operate |
| getReviewHistory | GET /reviews/:id/history | reviews:history |
| getVerificationProvenance | GET /reviews/:id/verification | reviews:verify_view |
| submitReply | POST /reviews/:id/reply | reviews:reply |
| publishReply | POST /reviews/:id/reply/publish | reviews:publish |
| withdrawReply | POST /reviews/:id/reply/withdraw | reviews:reply |
| listReplies | GET /replies | reviews:reply_view |
| flagReview | POST /reviews/:id/flags | reviews:flag |
| resolveFlag | POST /flags/:id/resolve | reviews:operate |
| referReviewDispute | POST /reviews/:id/referrals | reviews:refer |
| listDisputes | GET /referrals | reviews:dispute_view |
| getReputationSummary | GET /subjects/:subjectId/summary | public, or reviews:view |
| recomputeAggregate | POST /subjects/:subjectId/summary/recompute | reviews:maintain |
| requestProviderSync | POST /providers/:id/sync | reviews:sync |
| getProviderReconciliation | GET /providers | reviews:sync_view |
| requestExport / getExport | POST /exports; GET /exports/:id | reviews:export |
| getSettings | GET /settings | reviews:settings_view |
| getReceipt | GET /receipts/:id | reviews:view, or the original operation's permission |
| listTasks | GET /tasks | reviews:maintain |
| controlTask | POST /tasks/:id/control | reviews:maintain |
| getReviewHealth | GET /health | reviews:health |

`:subjectId` is the URL-safe encoding of `owner:kind:id`, each part percent-encoded. There is no HTTP route for `screenReview`, `applyQualifiedModerationDecision`, `reconcileExternalReview`, `getReportSource`, `getDiscoveryProjection`, `runDueWork` or `applyRightsDisposition`; only trusted typed service calls reach them. Settings are changed only through Configuration's own operations.

Status codes: 200 query or committed; 201 created; 202 durable pending with receipt; 400 invalid; 401 unauthenticated; 403 forbidden where existence may be disclosed, otherwise 404; 409 stale or conflicting; 413 oversized; 429 with `Retry-After`; 503 unavailable; 500 unexpected. Errors use RFC 9457 `application/problem+json` with members `type` (`urn:reviews:error:<code>`), `title` (message key), `status`, `code`, `outcome`, `correlationId` and, where disclosable, `receipt`.

### Operation behaviour

**Eligibility and claims.** A subject must resolve through its registered source before any submission or disclosure. Only an identified person or a guest with an established restricted session may submit. `redeemReviewInvitation` qualifies the token with its issuer, checks the recipient binding against the caller, then atomically consumes the local claim and reserves the experience; an uncertain qualification leaves it unconsumed. Only the token's keyed digest and an opaque entitlement reference are stored. A repeated request returns the same receipt; a competing claim cannot succeed. Redemption proves entitlement, not a completed experience or identity. Failures return `reviews.invalid_claim` without saying why. Claim states are `reserved`, `redeemed`, `expired`, `revoked` and `unknown`.

**Invited guests.** `requestGuestReviewAccess` qualifies the token without consuming it, then passes the eligibility facts and the issuer's delivery target to Authentication `issueGuestChallenge`. `source` and `purpose` are `reviews` and `review`; `resourceRef` is the Reviews-owned claim identifier, allocated once per token digest, and is the resource of every later guest access decision. The target is never stored or logged. It always answers `{ accepted: true }` for a well-formed request, revealing nothing. The guest completes Authentication's challenge, then redeems and submits. Reviews checks its own claim on every guest operation; a guest session alone grants nothing. When a claim lapses, Reviews records the withdrawal in the same commit and repeats `revokeGuestGrant` until acknowledged. `permittedOperations` is a subset of `reviews:redeem`, `reviews:submit`, `reviews:edit`, `reviews:withdraw` and `reviews:view`.

**Submission and editing.** Validation precedes storage: eligibility, subject, experience within the window, claim, disclosure and existing review identity. One native review exists per subject, author and experience, and per source entitlement even across principals. Without an experience identifier, one active unverified review per author and subject. A rejected submission is not stored. An accepted one is an isolated quarantined revision with state `pending` and a committed receipt; it is never previewed or published before qualified admission. An edit creates a new candidate; the published revision stays visible unless restricted, unsafe or withdrawn. A withdrawn review is resubmitted with `resubmit: true` and fresh eligibility; an erased one never returns.

**Screening.** Content Security eligibility for the exact revision, digest, stage and policy is required before ordinary storage, publication and, when the qualification has expired, disclosure (see *Content screening*). `screenReview` records a service's verified assessment by identifier. `flagged`, `unsafe` or `unknown` never admits. `clean` permits a publication decision but grants no authority. A published item that loses its qualification is restricted until reassessed.

**Visibility.** Publication is an independent decision on the exact screened revision, never based on sentiment. A caller cannot decide their own review or one about a subject they represent. Where Policy requires a procedure, `caseRef` must hold current approved proof bound to the action, revision and actor, otherwise `reviews.procedure_required`. Withdrawal by the author removes the review, reply and aggregate contribution at once and retains bounded history.

| From | Event | To |
|---|---|---|
| — | submit or edit admitted | `pending` |
| `pending` | publish | `published` (previous published revision `superseded`) |
| `pending` | withhold / reject | `withheld` / `rejected` |
| `published` | suspend or withhold, safety invalidation, rights restriction | `withheld` |
| `withheld` | restore with current subject, safety, rights and eligibility checks | `published` |
| any | author withdrawal | `withdrawn`; lifecycle `withdrawn` |
| any | qualified erasure | content removed; lifecycle `erased` |

At most one revision is visible. Lifecycle, verification, reply, dispute and synchronisation states are independent.

**Verification.** Classes come only from current source evidence bound to the exact principal, subject and completed experience; a code, badge or started purchase is not proof. Cancellation, reversal or expiry removes the verified label and its contribution atomically; the experience may remain unverified. A refund alone does not disprove experience, and negative reviews are never suppressed automatically. Evidence older than the setting displays as `unknown` even before the worker runs. Under a verified-only policy, `pending`, `revoked` and `unknown` reviews are hidden.

**Replies.** One current reply per review and subject, by a current representative, plain text up to `max-reply-chars`, screened and published independently. It names the review revision it answers. No reply shows on a hidden review, and a representative cannot change review text or rating.

**Flags, referrals and decisions.** A flag is private, unique per reporter, revision and reason, with an optional note up to 500 characters; it changes no visibility. `resolveFlag` records a disposition only. Serious contested fraud or abuse, contested removals and appeals go to Moderation as a minimised, idempotent referral, once per decision revision. `applyQualifiedModerationDecision` re-reads the decision from Moderation and checks provenance, target revision, scope, procedure and policy before effect; a closed case is not enforcement. Without Moderation, contested items stay `pending` and proportionate documented safety restrictions remain under periodic review.

**Moderation source facet.** Reviews registers as source `{ owner: 'reviews', type: 'review-revision', contractVersion: '1', categories: FlagReason[], effects: ['none','suspend','withhold','reject','restore'] }`; it supplies the referred revision's current facts through `getReview`, applies qualified decisions as above and returns the receipt as enforcement evidence.

**Aggregation.** Includes current visible native revisions of an active eligible subject within `[from, to)`, one per review. Every rating counts once with no weighting; a dimension's denominator is only the responses to it under the same profile version. Distribution counts sum to `count`. Provider aggregates are never blended. `verifiedCount` covers the verified classes; all others count as not verified. Public queries allow only `all`, calendar periods and no dimension drill-down; `range` needs `reviews:view`. Public results with `0 < count < cohort-minimum` are `suppressed` with no counts, and subdivisions that would allow differencing are suppressed too. `zero` is returned only where lawful; incomplete coverage returns `partial` or an error, never a complete-looking total. Aggregates change in the same transaction as the visibility change.

**Lists.** Public order defaults to newest published then identifier. Filters apply only to individually public records and are disclosed to the reader. Cursors bind scope, filters and order and expire after 15 minutes; a stale or altered cursor fails with `reviews.invalid_input` (field `cursor`).

**External providers.** Records stay separately attributed and keyed by connection and remote identifier. A batch must carry authenticated provider evidence, current display rights and ordered revisions. Stale revisions are refused, repeats are `duplicate`, conflicting content at one revision is quarantined, deletion withdraws visibility and an unmapped subject is `pending`. Provider verification never becomes local verification. Aggregate-only rights show a source-labelled score and count without invented reviews. Outbound replies need connector support and rights; a timed-out write is reconciled by its operation reference, never repeated. Stale data older than `provider-max-age-hours` or with uncertain rights is suspended. Native publication is unaffected.

**Exports and source projections.** CSV is UTF-8 with a header, RFC 4180 quoting and neutralised formula prefixes; JSON carries a schema version and the same authorised values. Both record the snapshot scope, filters, checkpoint, `asOf`, counts and limitations, stop at `export-rows` or 20 MiB with `reviews.limit_exceeded` rather than truncating, expire after 24 hours and recheck authority, holds and changes before download. No codes, identities or private notes are exported. `getDiscoveryProjection` returns only published public text, labels, ratings and withdrawals; consumers MUST apply withdrawals before further display.

**Rights.** Only a qualified Privacy or Legal Compliance instruction, re-verified with its owner, is executed. Restriction withdraws public content immediately. A hold preserves restricted minimal evidence and blocks destruction, never publication. Erasure removes identity, text, evidence and contributions, leaving a non-identifying tombstone, and is reapplied after any restore. Each target returns its own disposition.

**Tasks.** Screening, verification, synchronisation, referral, repair, outbox, expiry, export, guest revocation and rights work is durable. An accepted task is not completed. Each attempt takes a single claim with a lease, allows 30 seconds per external call, and retries at 1, 5, 15, 60 and 240 minutes, then reports `failed` or `unknown` for operators; it never publishes silently. Only queued or waiting discretionary work can be cancelled; rights, retraction, outbox and safety work cannot. At most 5 concurrent tasks per tenant and 20 per installation. Missed runs resume overdue work.

### Idempotency, concurrency and recovery

- A repeated `requestId` with the same input returns the original outcome; different input fails with `reviews.idempotency_conflict`. Receipts are kept at least 30 days.
- A change with a stale `expectedRevision` fails with `reviews.stale_revision`. Experience, entitlement, token digest and remote identity are unique. Publication, withdrawal and rights changes on one review serialise.
- One transaction commits the record, claim consumption, visibility, aggregate contribution, event, receipt and audit intent.
- A timeout does not mean rollback. Call `getReceipt` with the same `requestId`; never retry an uncertain command with a new one.
- Cross-owner work uses independent receipts and reconciliation, never a distributed transaction.
- After restore Reviews stays closed to disclosure until checkpoints, access, rights and holds, expiry, deduplication, tombstones and aggregates are reconciled. A withdrawn publication is never restored.

### Errors

```ts
export type ReviewsErrorCode = `reviews.${'invalid_input' | 'invalid_rating' | 'invalid_locale' | 'invalid_disclosure' | 'invalid_claim'
  | 'unauthenticated' | 'denied' | 'assurance_required' | 'procedure_required' | 'not_disclosable' | 'ineligible'
  | 'duplicate_review' | 'stale_revision' | 'idempotency_conflict' | 'invalid_transition' | 'source_conflict'
  | 'screening_pending' | 'proof_unknown' | 'policy_unknown' | 'provider_unknown' | 'audit_required'
  | 'dependency_unavailable' | 'time_unavailable' | 'limit_exceeded' | 'throttled' | 'outcome_unknown' | 'internal'}`
export interface ReviewsError { code: ReviewsErrorCode; category: 'invalid' | 'unauthenticated' | 'forbidden' | 'not_found'
  | 'conflict' | 'throttled' | 'unavailable' | 'internal'; outcome: Outcome; messageKey: ReviewsErrorCode
  field?: string; limit?: number; retryAfterSeconds?: number; correlationId: Id; receiptRef?: Id }
```

| Code (prefix `reviews.`) | Category, HTTP | Outcome and retry |
|---|---|---|
| invalid_input, invalid_rating, invalid_locale, invalid_disclosure | invalid, 400 | rejected; correct the named field |
| invalid_claim | invalid, 400 | rejected; obtain a new invitation; no reason given |
| unauthenticated | unauthenticated, 401 | rejected; sign in |
| denied, assurance_required, procedure_required | forbidden, 403 | rejected; obtain the authority |
| not_disclosable | not_found, 404 | rejected; no inference possible |
| ineligible, duplicate_review, stale_revision, idempotency_conflict, invalid_transition, source_conflict | conflict, 409 | rejected or quarantined; refresh or reconcile |
| screening_pending, proof_unknown, policy_unknown, provider_unknown, audit_required, dependency_unavailable, time_unavailable | unavailable, 503 | pending if durably admitted, otherwise rejected; retry after reconciliation |
| limit_exceeded | invalid, 413 | rejected; narrow the input |
| throttled | throttled, 429 | rejected; wait `retryAfterSeconds` |
| outcome_unknown | unavailable, 503 | uncertain; query the receipt |
| internal | internal, 500 | unknown until verified |

Errors never carry provider text, personal data or raw exceptions. Unrecognised provider failures map to `reviews.internal`.

### Events

```ts
export interface ReviewsEvent { eventId: Id; source: 'reviews'; type: ReviewsEventType; schemaVersion: 1
  resource: { type: 'review' | 'reply' | 'subject' | 'flag' | 'referral'; id: string; tenantId: Id }; revision: Revision
  sequence: number; committedAt: Instant; effectiveAt: Instant; correlationId: Id; causationId?: Id
  payload: { subject: SubjectRef; status?: string; verification?: VerificationClass; reason?: string; checkpoint: string } }
export type ReviewsEventType = 'ReviewSubmitted' | 'ReviewEdited' | 'ReviewPublished' | 'ReviewWithheld' | 'ReviewWithdrawn'
  | 'VerificationChanged' | 'ReplyPublished' | 'ReplyWithdrawn' | 'AggregateRecomputed' | 'ProviderReconciliationRequired'
  | 'ReviewFlagged' | 'DisputeReferred' | 'ModerationApplied' | 'RightsDispositionApplied'
```

Events are committed with the change they describe and delivered at least once through the outbox and Message Queue. Consumers MUST deduplicate by `eventId` and `revision`, apply withdrawals first and recover a `sequence` gap from `getDiscoveryProjection` or `getReportSource`; an older event never restores content. Payloads carry no text, token, identity or receipt. Notifications owns any notice to authors.

### Audit and diagnostics

Reviews registers audit definitions `reviews.submission`, `revision`, `publication`, `withdrawal`, `verification`, `reply`, `flag_referral`, `moderation`, `claim_redemption`, `policy_application`, `rights_disposition`, `protected_export`, `privileged_read`, `privileged_denial`, `recovery_override` and `evidence_failure` (each prefixed `reviews.`), recording actor, action, target and revision, scope, time, correlation, decision reference and actual outcome without raw content. Rights actions, overrides and export disclosure wait for independently confirmed evidence or an approved hold; otherwise `reviews.audit_required`.

Diagnostics (prefix `reviews.`): `admission`, `transition` (info); `claim_denied`, `scan_unavailable`, `evidence_stale`, `permission_denied`, `provider_conflict`, `task_retry`, `queue_lag` (warning); `storage_failure`, `outbox_lag` (error); `audit_gap`, `integrity_mismatch` (critical); `readiness_changed`. No text, identity, token or provider secret is logged. A logging failure never undoes a commit.

### Data protection and retention

Text and identities are personal data; evidence, claims, notes and diagnostics are restricted. Authors appear under a pseudonym unless they consent to their current name. No marketing or profile inference. No real customer data in development.

| Data | Default retention |
|---|---|
| Unredeemed claim | expiry + 30 days; the non-redeemable marker while a review or claim can exist |
| Private notes and evidence references | 180 days after resolution |
| Unpublished or withdrawn content | 365 days from closure |
| Published review | while lawful and the subject is active; annual review |
| Superseded revisions | 365 days |
| Confirmed outbox entries | 30 days |
| Export files | 24 hours |

A hold or approved legal requirement overrides; due data is purged on release.

### Limits and service levels

Title 120, body 4000, reply 2000, note 500 and incentive description 500 characters; 8 dimensions; page 100; command 32 KiB; provider batch 100 records or 1 MiB; export 10,000 rows or 20 MiB; worker batch 100. Baseline per installation: 1 million reviews, 100,000 per subject, 100 concurrent users, 50 reads and 10 commands a second on PostgreSQL 18 with 4 vCPU and 8 GB: p95 list or summary at most 500 ms, local command at most 1 s. Submission and redemption limits apply by tenant, actor, claim digest and coarse connection signals, never a durable fingerprint. Over-limit work receives 413 or 429, never silent truncation. Recovery point at most 24 hours, recovery time at most 4 hours, subject to the verified host backup profile; restart at most 5 minutes.

## Permissions

`PermissionName` is the union of the names below. `runtime.permissions` supplies `PermissionDefinition` records, `owner: 'reviews'`, tenant scope, no role inheritance and no implicit merchant or administrator grant. High risk requires AAL2; critical requires phishing-resistant AAL2 within 900 seconds. Service callers never receive high or critical permissions.

| Permission | Risk, effect | Holder | Authority |
|---|---|---|---|
| reviews:view | low, view | author (including guest), explicit reader | own or granted records and receipts |
| reviews:submit | medium, change | person, guest | eligibility and submission |
| reviews:redeem | medium, change | person, guest | bound recipient |
| reviews:edit | medium, change | person, guest | own review only |
| reviews:withdraw | medium, change | person, guest | own review only |
| reviews:screen | high, change | restricted operator | exact candidate with scan evidence |
| reviews:screen_receive | medium, change | service | records verified Content Security evidence; no visibility decision |
| reviews:publish | high, change | independent operator | visibility of reviews and replies |
| reviews:verify | high, change | operator | request reassessment |
| reviews:verify_view | high, view | operator | restricted provenance |
| reviews:history | medium, view | author, independent operator | revision history |
| reviews:reply | medium, change | current representative | replies for the subject |
| reviews:reply_view | medium, view | representative, operator | reply lists |
| reviews:flag | medium, change | person | report a visible review |
| reviews:operate | high, change | independent operator | queue and flag resolution |
| reviews:refer | medium, change | affected party, operator | dispute referral |
| reviews:dispute_view | medium, view | party, independent operator | referral views |
| reviews:enforce | high, change | operator | apply a verified decision |
| reviews:enforce_delivery | medium, change | service | apply exactly an independently verified decision |
| reviews:maintain | high, change | operator | aggregate repair and tasks |
| reviews:sync | high, change | operator | provider synchronisation |
| reviews:sync_receive | medium, change | service | authenticated provider ingress; no new outbound command |
| reviews:sync_view | medium, view | operator | provider status |
| reviews:export | critical, view | person with explicit grant | scoped export with durable audit |
| reviews:report | medium, view | service | reporting facts within purpose |
| reviews:discover | medium, view | service | public discovery projection |
| reviews:settings_view | medium, view | administrator | effective settings |
| reviews:rights | critical, change | person | qualified rights or hold instruction |
| reviews:rights_execute | medium, change | service | execute exactly a verified instruction |
| reviews:worker | medium, change | service | bounded due work; each item re-authorised |
| reviews:health | medium, view | operator | redacted health |

`submit`, `redeem`, `edit`, `withdraw` and `view` are declared `guestEligible`; no other permission is, and none is `publicEligible`, delegable or owner-delegable. A guest decision uses the guest caller assertion IAM Integration resolves from Authentication: its eligibility reference, resource and permissions MUST match the Reviews claim, and the permission must be listed. Public reads of source-approved published projections need no grant. Both the source's authority and an IAM decision are required for protected work. Nothing hidden can be inferred from counts, search, timing, export, cursors or errors.

## Screens

Optional; `presentation: false` leaves every typed and HTTP operation unchanged. Screens need HTTP, Theme Manager's effective theme and the shared UI components; without them presentation is reported unavailable and headless use continues. Routes are under `routeBase` (default `/reviews`).

```ts
export type ScreenKey = 'write' | 'redeem' | 'mine' | 'overview' | 'queue' | 'detail' | 'replies' | 'disputes'
  | 'verification' | 'ratings' | 'providers' | 'settings' | 'tasks' | 'exports'
```

The embed `<ReviewsResource :subject="SubjectRef" />` shows the public score, five labelled distribution bars with counts, method and source, coverage, filters, newest-first cards with verification and disclosure labels and merchant reply, external results in a separate panel, a write action when eligible and reporting.

| Screen | Default path | Content and actions |
|---|---|---|
| write | /write/:subjectId | Eligibility, unselected star radio group, dimensions, text, date, disclosure, display choice, unsent preview, explicit submit, receipt |
| redeem | /redeem | Code or link entry, explicit redeem, guest sign-in, safe result |
| mine | /mine | Own reviews by state, current and public revisions, edit, withdraw, resubmit, refer |
| overview | / | Summary, queue preview, permitted links, task and provider health |
| queue | /queue | Candidates with age, screening and flags; publish, withhold, reject, suspend, restore, resolve, refer |
| detail | /:id | Public against candidate revision, history, reply, proof and referral panels by permission |
| replies | /replies | Reviews with current and candidate reply; submit, withdraw, publish separately |
| disputes | /disputes | Referral and enforcement states shown separately; refer; link to Moderation when permitted |
| verification | /verification | Classes, validity, reassess |
| ratings | /ratings | Scoped summaries, comparable period views, recompute, export |
| providers | /providers | Source-specific freshness, checkpoint and discrepancies; permitted pull or reply sync |
| settings | /settings | Effective values and provenance; change through Configuration controls |
| tasks | /tasks | State, attempts and due times; permitted retry or cancel |
| exports | /exports | Purpose, projection, format, limits, status, download when ready |

Screen requirements: UI and Theme Manager roles only, no private palette; reflow at 320 CSS pixels with no lost information; WCAG 2.2 AA in light, dark and high contrast; labelled native radio stars with a numeric value; zero, suppressed, partial, unavailable, stale, pending and unknown each shown distinctly; success shown only from a confirmed receipt, never optimistically; unsent drafts held only in memory and discarded on scope change or sign-out; claim tokens never in URLs, titles or storage, and an incoming token removed from the address immediately; user text rendered as escaped plain text; a hidden control never replaces server enforcement.

Help contexts: `reviews.overview`, `reviews.write`, `reviews.redeem`, `reviews.mine`, `reviews.reply`, `reviews.queue`, `reviews.disputes`, `reviews.verification`, `reviews.ratings`, `reviews.exports`, `reviews.providers`, `reviews.settings`, `reviews.tasks`. Message namespace `reviews` with en-GB catalogue and approved fallback: `screen.<key>.title|description|empty|unavailable`, `action.<operation>.label|confirm|success|pending|failure`, `field.<name>.label|hint|invalid`, `state.<value>`, `rating.star.<1..5>`, `rating.summary|method|suppressed|distribution|comparability`, `disclosure.<value>`, `source.native|external`, `pagination.*`, `filter.<field>.label|active|reset`, `revision.current|candidate|visible|compare`, `feedback.loading|partial|stale|unknown|refresh|conflict|discard`, `verification.explain.<class>`, `accessibility.<name>` and every error code. Customer text is never silently translated.

## Headless surface

Any consumer interface MUST:

- never preselect or coerce a score, invite only satisfied customers or ask for suppression in return for a remedy;
- show verification class, source, disclosure, count, period and method beside any score;
- never present unknown, pending, suppressed or partial as zero, published or verified;
- treat a receipt's `pending` as not yet effective and query the receipt after uncertainty;
- apply withdrawals and restrictions before further display, and keep private content out of caches, logs and URLs.

### Degraded operation

| Missing or failing | Effect |
|---|---|
| Database, access, clock assurance, configuration | Affected operations refuse; no in-memory or local-time fallback |
| Subject source for a kind | That kind refuses; others continue |
| Experience source | Native unverified reviews continue where allowed; no proof label or codes from that issuer |
| Content Security | Nothing new is admitted or published; expired qualifications restrict |
| Policy, Privacy, Legal Compliance | Affected action or disclosure refuses |
| Audit | Ordinary work retries evidence; critical actions are held |
| Authentication | Guest mode unavailable; signed-in use continues |
| Workflow | Actions needing a procedure refuse |
| Moderation | Ordinary enforcement continues; contested items stay pending |
| Integrations | Native only; external records stale then suspended |
| Message Queue | Events accumulate in the outbox |
| Scheduler | The host runs `runtime.tasks`; correctness does not depend on timeliness |
| Cache, Verification, author names | Direct query; no supplementary finding; pseudonyms |

`getReviewHealth` reports each mode separately and alerts apply when the oldest due task exceeds 15 minutes, audit or outbox backlog exceeds 5 minutes, or readiness fails.

### Test substitutes

`createReviewsDouble(seed?)` returns a `ReviewsService` over memory, with a controllable clock and controllable caller. It MUST honour this contract's inputs, projections, permissions, state transitions, suppression, idempotency, stale-revision and error behaviour, and MUST let a test force `pending`, `unknown` and `dependency_unavailable` outcomes. Substitutes for every port in *Host passes* reproduce `verified`, `refused`, `pending`, `unknown`, timeout and repeat behaviour. All are refused when `mode` is `operational`, and none is evidence of integration.

## You will hit this

- Identifiers are lowercase UUIDs; `requestId` is new per intent, reused only to repeat it.
- A submission is not a publication: without a publication decision by someone other than the author and the subject's representative, nothing appears. A single-operator installation needs a second person.
- Publishing, verification, queue and maintenance work needs AAL2; export and person-made rights changes need recent phishing-resistant authentication.
- A summary under `cohort-minimum` is suppressed even though individual reviews may be readable.
- Purchase and booking labels, invitation codes and guest access stay unavailable until their owners publish the interfaces below.
- Unverified signed-in reviews are on by default; Policy can restrict publication to verified ones.

## Versioning

Compatible changes add optional members, operations, event types and error codes; consumers MUST tolerate unknown additions in results and events. Removing or changing meaning needs a new compatibility number and a coordinated migration. Event `schemaVersion` and export schema versions change with their shapes. Unknown major versions are refused.

## Outstanding reconciliation

These limit integrated activation, not independent implementation. No provider interface is assumed published.

| Owner | Needed |
|---|---|
| Marketplace, Publisher | Subject facts and representation matching `SubjectSource` |
| Order | Publish invitation issue, revoke and qualify, and fulfilment and reversal evidence matching `ExperienceSource` |
| Booking | Publish invitation qualification; only entitlement and outcome evidence are published, so booking codes are unavailable |
| Content Security | Declare the material format code for UTF-8 plain text in its coverage |
| Authentication, Authorisation, IAM Integration | Accept the `reviews` guest source, eligibility and claim resource described above (ADR-0023); the published interfaces exist, their combined behaviour is unproven |
| Profile, IAM | Display-name resolution usable for anonymous readers; until then pseudonyms only |
| Moderation | A Reviews binding (only a Comments Engine binding is published): source registration, referral intake and decision query matching `ModerationPort` |
| Workflow | A Reviews source binding for approval request and outcome; published facets are bound to other sources |
| Verification | A qualified finding query matching `VerificationPort`; only a Comments Engine binding is published |
| Integrations | A review operation over its published provider-operation facet, matching `ProviderPort` |
| Caching | Mapping of its published interface to `CachePort` |

A host adapts Product (compatibility 1) to `SubjectSource` with `getItem`: `visibility` is `public` for an item readable without sign-in, `retired` for a retired item and otherwise `restricted`; `owningGroupId` is the item's owning group; the label is its name; `experienceKinds` is `service` for services and otherwise `purchase` and `use`; a principal represents the item when permitted `product.items:edit` in that group.

## Acceptance

An implementation is accepted only when: every operation, type, permission, event, error, setting and screen above behaves as written; an independent consumer built from this document alone passes against it and against the double; signed-in and guest journeys, competing and replayed claims, screening, publication, correction, withdrawal, reply, dispute, verification reversal, aggregation and suppression, provider absence and reconciliation, rights and restore are demonstrated against real PostgreSQL and IAM; tenant and subject isolation and no-disclosure are demonstrated; capacity, recovery and accessibility levels above are measured; the composition stays within 50 lines; and integrated provider evidence is accepted separately. Test substitutes never establish operational acceptance.
