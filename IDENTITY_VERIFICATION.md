# Identity verification

STIR can check that there is a real person behind an account, keep only the result, and destroy the
pictures. The rule everything here follows: **a document and a selfie are processing material, never a
record.** Whoever steals the whole database and the evidence volume tomorrow finds opaque ids, a level,
a country, keyed fingerprints and wrapped keys; not a document, a face, a name or a number.

**Before real people use it:** the [production checklist](docs/security/kyc-production-checklist.md).

Decision record: [ADR-001](docs/adr/ADR-001-kyc-privacy-preserving-architecture.md). Security:
[data flow](docs/security/kyc-data-flow.md), [threat model](docs/security/kyc-threat-model.md),
[retention](docs/security/kyc-data-retention.md), [incident response](docs/security/kyc-incident-response.md),
[key rotation](docs/security/kyc-key-rotation.md), [red team](docs/security/kyc-red-team.md). Keys in OpenBao:
[OPENBAO_KYC_INTEGRATION](OPENBAO_KYC_INTEGRATION.md). Evidence:
[validation](VALIDATION_IDENTITY_VERIFICATION.md).

**It is not certified KYC.** It does not satisfy an anti-money-laundering obligation, and processing
biometric data needs a legal basis and an impact assessment (DPIA) before real people use it.

## What a verification means

| Level | Meaning in STIR | Who can issue it today |
|---|---|---|
| `IA0` | An account. | — |
| `IA1` | Control of an email or phone. | Nobody: reserved. The Shell owns contact data and exposes no such proof. |
| `IA2` | A document was checked. | `INTERNAL` |
| `IA3` | Document, matching face, head turned as asked. | `INTERNAL` |
| `IA4` | Chip, eID, supervised video or a qualified provider. | Nobody: needs such a provider. |

These are STIR's labels for osTRIS's assurance vocabulary (`IDENTITY_ASSURANCE.md` there). osTRIS's
`identity_assurance_claim`/`risk_subject` are untouched: STIR does not write to them, and nothing here
feeds reputation, credit, cases or sanctions. A level says someone checked an identity. It never says
the person is honest.

## Using it from another module

Modules never read `stir.identity_*`. They ask `org.stir.identity.IdentityService`, by opaque subject:

```java
UUID subject = identityService.subjectOf(userId).orElse(null);
identityService.isVerified(subject);                                     // IA2 or more
identityService.hasAssurance(subject, AssuranceLevel.IA3);
identityService.getVerifiedClaims(subject);                              // {identityVerified, ageOver18}
identityService.requireAssurance(subject, AssuranceLevel.IA3);           // 403 IDENTITY_ASSURANCE_REQUIRED
identityService.requireRecentAssurance(subject, AssuranceLevel.IA3, Duration.ofDays(30));
```

To let the community decide, annotate the service method with `@RequiresIdentity(Operation.X)`.

### Requirements are community policy

`stir.identity_requirement_policy` (append-only, with a reason and a review date) says which operations
need which level: `LISTING_PUBLISH`, `OFFER_MAKE`, `ECONOMIC_ACTIVATION`, `TRADE_SIGN`,
`HIGH_VALUE_TRADE` (from an amount), optionally "verified in the last N days". **None by default.** The
community authority sets it while ordinary governance is off; afterwards only an approved
`IDENTITY_REQUIREMENT_CHANGE` proposal does. A level nobody can reach is refused, so a community cannot
lock itself out by typing. Requirements fail closed: switching verification off does not lift them.

## The pieces

```
account ─► IdentitySubject ─► IdentityVerification ─► evidence (temporary) ─► result ─► signed credential
            random UUID           steps, signals        encrypted, destroyed     level       IA2 / IA3
```

| Piece | Where |
|---|---|
| Tables, RLS, guards | `V31__identity_verification.sql`, `V32__identity_hardening.sql` |
| Person's flow, slots, erasure | `IdentityVerificationService`, `IdentityController` |
| Processing | `IdentityProcessor` (no transaction held), `IdentityResultService` |
| Rules | `IdentityVerificationDecisionEngine` |
| Review, operation | `IdentityReviewService`, `IdentityAdminService`, `IdentityOperationsController` |
| Destruction | `IdentityPurgeService`, `KycEvidencePurgeJob` (every minute) |
| Keys | `KeyManagementService` → `OpenBaoKeyManagementService` (recommended) or `LocalKeyManagementService` (a mounted file) |
| Credential | `CredentialIssuer`, `CredentialVerifier` |
| Ledger door, closed | `IdentityProofPublisher` |
| Pictures | `stir-backend/identity-engine` (isolated container) |

**The engine** is the only place a picture is decoded. It runs one short-lived, resource-limited process
per job and kills whatever that job leaves behind, in a container with no route out (not even to its host),
no database, nowhere to write and no capability. It uses
Tesseract for text and two OpenCV Zoo models, YuNet (MIT) and SFace (Apache-2.0). InsightFace's published
weights were rejected because their licence is for research only. It returns readings and similarity
numbers; face features never leave the process.

**The decision** weighs findings in one place. Blocking signals reject (expired or unreadable document,
no single clear face, similarity under 0.25). Signals worth a look go to a person (0.25–0.42, a reused
document, wrong country or type, head not turned, many attempts, a replayed file). The rest is verified,
or goes to a person too, if the community wants every result confirmed, **which is the default**.

**The credential** is Ed25519-signed RFC 8785 JSON with issuer, subject, level, claims, validity and a
random nonce; its fields map onto a W3C Verifiable Credential. STIR trusts the signature, not the row:
a credential inserted by SQL is worth nothing without the signing key. It also names, as a digest, the account
it was issued to, so moving a verified subject to another account in the database moves nothing.

## Who may do what

The permission string only says "a member of this community". The real gate is STIR's own roster,
`stir.identity_operator`, named by the community authority and visible to everyone.

| | Pictures | Decide | Configure, revoke | Watch | Incident switches |
|---|---|---|---|---|---|
| Reviewer | of the verification they took, until they decide | yes | | | |
| Administrator | | | yes | yes | |
| Security | | | revoke | yes, and the audit | yes |
| Community authority | | | names the three | | |
| Platform administrator | no access at all: the database role has no grant | | | | |

Nobody reviews themselves, **nobody names themselves reviewer, and a reviewer holds no other role**. The database, not only the code, limits a reviewer to the verification they
hold. Reasons are codes: there is no free text to type a name into.

## API

`/api/stir/tenants/{tenantId}/identity/v1`. Everything not yours is `404 IDENTITY_NOT_FOUND`.

| | |
|---|---|
| `GET /me`, `DELETE /me` | State; erase my identity |
| `POST /verifications` | Start: returns the session token once, the pictures needed and the side to turn to |
| `POST /verifications/{id}/uploads` · `PUT …/uploads/{uploadId}` | One-use, five-minute slot; then the raw JPEG or PNG |
| `POST /verifications/{id}/submit` · `/cancel` · `GET /verifications/{id}` | |
| `GET /participants/{userId}` | `{"verified": true}` and nothing else |
| `GET`/`PUT /requirements` | |
| `GET /operators` · `PUT /operators/{userId}` | |
| `GET /reviews` · `POST /reviews/{id}/take` · `GET …/pictures/{pictureId}` · `POST …/decision` | |
| `GET`/`PUT /admin/settings` · `GET /admin/verifications` · `POST /admin/credentials/{id}/revoke` | |
| `GET /security/dashboard` · `/security/retention-status` · `/security/audit` | |
| `PUT /security/providers/{p}` · `POST /security/invalidate-sessions` · `/force-reverification` · `/purge-evidence` · `/fingerprints/{v}/retire` | |

## Running it

Off unless installed, and then off in each community until it is switched on.

1. `python scripts/initialize.py` creates the keyring and the engine token (kept afterwards). Copy
   `.local/secrets/identity_keyring` off the host, **apart from the backups**.
   For real people keep the keys in [OpenBao](OPENBAO_KYC_INTEGRATION.md) instead: with a keyring, whoever
   takes the host has the pictures in flight and the keys that open them.
2. `touch .local/identity`, then deploy as usual (`deploy.py`, `update.py`), or add
   `-f deploy/compose.identity.yml` by hand. The engine needs about 1.5 GB of memory while it works.
3. The community authority names a reviewer, an administrator and a security person in
   *My profile → Open identity verification → Manage*.
4. The administrator switches it on. Leave automatic approval off unless the community accepts that the
   checks cannot tell a good forgery.

Settings, all optional, in `.env`: `STIR_IDENTITY_RETENTION_EVIDENCE` (2h), `_FAILED_EVIDENCE` (0s),
`_MANUAL_REVIEW` (3d), `_AUDIT` (730d, never under 365), `_CREDENTIALS` (365d).

### Manual review

A review is held for 30 minutes; after that, anyone else can take it. Compare the portrait with both
selfies, look at the document as an object (edges, print, reflections: the machine does not), and read
the signals listed. *Same document as another account* may be fraud or the same person returning after
erasing their identity: ask before approving. Undecided for three days, it expires and the pictures go.

### Adding a provider

Implement `IdentityVerificationProvider` as a Spring bean. `descriptor()` must declare honestly what the
company keeps and for how long: administrators see it before choosing. Return a `ProviderOutcome`;
answer `null` from `processEvidence` and implement `getResult` if it replies later; throw `Unavailable`
when it does not answer. The provider never decides: its outcome goes through the same engine and
review. An eID, NFC or video provider is the way to `IA4`: declare the level and extend
`IdentityVerificationDecisionEngine.supported`. `SimulatedExternalProvider` is a working example, and
STIR refuses to start with it when production checks are on.

### When something looks wrong

| Symptom | Cause |
|---|---|
| "Not available" for everyone | Overlay not running, the community has it off, or its provider is stopped. See *Settings*. |
| `stir` does not start, "identity keyring" | `identity_keyring` missing or damaged. Restore the copy; a new one invalidates every credential. |
| Verifications stay "in progress" | Engine down (dashboard says so). Retried each minute, three times; then the person is asked to try again. |
| Document never readable | Photo of a screen, glare, cropped lines. Only ICAO documents with a machine-readable zone work: no driving licences. |
| "Pictures should have been deleted already" | The purge job is not running or cannot write. Treat it as an incident. |
| Everything "not available", dashboard `keys.service` not `UP` | OpenBao. See [OPENBAO_KYC_INTEGRATION](OPENBAO_KYC_INTEGRATION.md#when-it-does-not-work). Nobody loses anything meanwhile. |
| Everyone lost verification after a restore | The keyring is not the one that signed them. |

## Known limits

- Check digits prove a reading, not a document. No chip is read and no security feature is examined.
- **There is no strong liveness**, only a pose asked for. It makes one copied photograph harder to use. Two
  photographs, a prepared video, a mask or an injected camera can satisfy it (no ISO 30107-3 evaluation).
- A replayed picture is recognised by its pixels, whatever bytes surround them. Photographed again or saved
  again with loss it is a new one; the session, the one-use slots and the random side remain.
- SFace was not evaluated here for bias across age, sex or skin tone. This is another reason for the
  human default.
- Rate limits live in memory, per instance, like the rest of STIR's.
- Fingerprints are per community on purpose: the same document in two communities is not noticed.
