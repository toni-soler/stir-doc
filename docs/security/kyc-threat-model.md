# Identity verification: threat model

Premise: the attacker eventually gets in. The aim is not that it cannot be hacked, but that a compromise
**does not automatically become a database of reusable identity documents and faces**. STRIDE letters in
brackets: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation.

Attacked on 2026-12-23: [red team](kyc-red-team.md), with what worked, what was fixed and what was not.

## Assets, by what they are worth to a thief

1. Pictures in flight (minutes; up to three days under review).
2. The keys (a keyring on the host, or STIR's access to OpenBao): with the database, it opens pictures in flight, allows guessing document numbers from
   fingerprints, and signs credentials.
3. The link between an account and "verified, IA3, ES, identity card".
4. The integrity of results: a false "verified" is worth money to a fraudster.

## Threats

| Attack | Impact | Controls | Residual risk |
|---|---|---|---|
| **Database stolen** [I] | Who is verified, at what level, from which country | No personal columns; fingerprints are HMACs; pictures are elsewhere; wrapped keys need the keyring | Account-to-country link is exposed |
| **Database written to** [T,E] | Forged verification | The signature covers level, subject **and holder**; the link subject–account can only be cut; ended credentials cannot be revived, deleted or inserted again; tamper-evident chain (domain `IDENTITY`) | SQL can destroy or revoke, and can change the roster, the settings or a verification so that the application itself issues one (`AUD-012`). The database's owner can restore a revoked credential of the same person, unnoticed |
| **Evidence volume stolen** [I] | Ciphertext of what is in flight | One key per picture, kept in the database; names are random; files closed to other users | None without the database and the wrapping key |
| **Old copies of wrapped keys** (write-ahead log, snapshots) [I] | With a copy of the file, a deleted picture | Rotate, rewrap and retire in OpenBao: useless for ever | With a keyring, until the log and the snapshots go |
| **`stir` server compromised** [all] | Sees pictures passing, uses every key, forges credentials, guesses numbers from fingerprints | Short life of evidence; no archive to take; decoding happens elsewhere | **High and real.** Bounded to pictures present during the intrusion. With OpenBao no key can be taken, the rate is limited, a stolen token lasts 15 minutes and access is cut in one command. No swap, core or heap dump |
| **Engine compromised by a malicious file** [E,I] | Sees pictures being processed; can lie about readings | One limited process per job, whose leftovers are killed; no way out, not even to its host; no disk, secrets or database; bounded, field-by-field reading of its answers; a person confirms by default | A lying engine can cause false results until noticed |
| **Provider breached** [I,S] | Its own archive; forged outcomes | Declared retention shown before use; `COMPROMISED` stops it and ends its credentials from our own records | What the provider kept is out of our hands |
| **Provider API key leaked** [S] | Forged calls to the provider | No real external provider ships; an adapter must keep its key as a mounted secret and pull results rather than trust callbacks | Depends on the adapter |
| **Operator account stolen** [E,I] | A reviewer's: pictures under review. An administrator's: automatic approval, revocations | Separate roles; pictures only of a review taken, 30 minutes at a time, rate-limited and recorded; two-step sign-in (Shell) | The queue can be read one review at a time until noticed |
| **Community authority as reviewer** [E,I] | Opens documents by giving themselves the role | Nobody names themselves reviewer; a reviewer holds no other role; public roster | Two people who agree. With ordinary governance on, any voter can name another person |
| **Platform administrator** [E,I] | Would see everything elsewhere in STIR | No database grant; roster checked in the service; cannot name themselves | A platform admin able to change tenant ownership could become the authority and name operators: visible in the public roster and the audit |
| **Insider with host access** [all] | As a compromised server | As above | Accepted: infrastructure is trusted, for as short a time as possible |
| **Tenant breakout** [I,E] | Another community's data | Forced RLS on every table, also under the system scope; tenant mixed into encryption context and fingerprints | A database superuser |
| **Another member's verification** (IDOR) [I] | State of someone's verification | Random ids; row scope limited to one's own subject even if a query forgets to filter; same 404 for "not yours" and "not there" | — |
| **Backup leaked** [I] | As a stolen database | No pictures and no picture keys in backups; keyring apart | Host-level snapshots, if the operator does not exclude the volume |
| **Logs leaked** [I] | Opaque ids and codes | No content, token or exception message is logged; the E2E searches the logs | — |
| **Session stolen** [S] | Finish someone's verification with one's own pictures | Needs the account too; 20 minutes; single use; only a digest is stored; can be ended for everyone | An attacker inside the account itself |
| **Stolen document** [S] | Verify as its owner | Face match, head turn, reuse signal | Someone who looks alike. Document-only (IA2) is not protected from this |
| **Stolen selfie, replay** [S] | Pass the face check | Random side per session; one-use slots; pixels seen before are refused and flagged | **Weak by nature:** a photograph taken again, or two photographs and a guess between two sides. No certified liveness; a person confirms by default |
| **Forged document** [S] | A false identity | Check digits, printed against coded data, human confirmation by default | **A good forgery passes.** Only a chip or a registry check solves this |
| **Hostile upload** [D,E] | Crash or code execution | JPEG and PNG only, by content; size and dimensions from the header; redrawn before storage; raw body, never spooled to disk; no user-given name is read | A decoder zero-day, inside the engine |
| **Text in the document as an attack** [T] | Injection | No LLM is used. Text is matched against fixed patterns and check digits and is never executed, stored or shown | — |
| **Exhaustion** [D] | Verification stops | Rate limits, attempts per day, queue bounds, engine memory limits; STIR runs without it | Limits are per instance |
| **Reputation of others by probing** [I] | Learn whether a document is registered here | The person is told "being reviewed", never "reused" | A review instead of an automatic pass is itself a hint |
| **Supply chain** [T] | Malicious library or model | Wheels and models pinned by digest; no new Java dependency; engine isolated | Base images follow their tags, as in the rest of STIR |
| **"I did not approve that"** [R] | Denied actions | Append-only audit with actor and code, inside the tamper-evident chain | Whoever controls both the database owner and the auditor |

## With OpenBao

| Threat | Impact | Controls | Residual risk |
|---|---|---|---|
| **OpenBao VM compromised** | Sealed: names of keys. Running and unsealed: as its administrator | Private network, patching, no other service on it | As "root" below |
| **OpenBao token stolen** | STIR's three operations | 15 minutes, bound to STIR's address, no batch, 50 a second, audit; `disable` ends it | Credentials signed meanwhile: retire the signing version |
| **AppRole SecretID stolen** | New tokens like that | Bound to address, 90 days, `revoke-credentials`; travels wrapped, opened once | Whoever is on STIR's host |
| **Root token stolen** | **Every application on the instance** | No root token kept alive; unseal keys apart | Total. See the [blast radius](../../OPENBAO_KYC_INTEGRATION.md#one-instance-for-this-and-for-other-applications) |
| **Transit key misused** (guessing numbers, signing) | A number confirmed, a false credential | One guess per request; audit; alert on rate | Slow guessing by whoever controls STIR and has the database |
| **TLS intercepted** | Data keys and tokens | STIR trusts one CA and checks the name; no option to skip; not retried | That CA's key |
| **Another application's policy reaches STIR, by mistake** | STIR's operations in other hands | Own mounts; namespace; reviewed before opening | A `*` written later. Repeat the check after each change |
| **STIR's policy reaches another application, by mistake** | A public web application near others' secrets | Exact paths, no `default`, `check` with the others' paths; the operator cannot write policies | As above |
| **Sealed or unavailable** | No new verification | Fail closed, breaker, waiting without blame; deletion goes on | Delay |
| **Backup compromised** | With its unseal keys, every key on it, retired ones included | Kept apart, and no longer than pictures would be | Whoever keeps both together |
| **Malicious operator** | STIR's: rotate, retire and cut STIR off. An administrator: everything | Separate policy that cannot escalate; audit | Destroying keys: everybody verifies again |

## Checked and not applicable

CSRF: requests carry a bearer token, no cookie. CORS: unchanged, same origin. SSRF: the engine address
is configuration and redirects are refused. Mass assignment: unknown JSON fields are rejected. Insecure
deserialisation: JSON into fixed records only. XSS: no value from a document is ever shown.

## Security invariants, each with a test

| Invariant | Test |
|---|---|
| No evidence outlives its period | `noEvidenceOutlivesItsPeriodWhateverHappened`, `ageAloneRemovesAFile` |
| No table could hold a document or a face | `noTableCouldHoldADocumentOrAFace` |
| Nothing personal reaches a ledger | `onlyDigestsCanLeaveForALedger` |
| No community reaches another | `oneCommunityNeverReachesAnother` |
| No person reaches another's verification | `onePersonNeverReachesAnotherEvenIfAQueryForgetsToFilter` |
| No assurance without a completed verification | `noCredentialWithoutACompletedVerificationNorWithoutTheKey` |
| A verified subject serves only the account it was issued to | `movingAVerifiedSubjectToAnotherAccountIsWorthNothing` |
| Without its keys nothing is improvised | `whileItDoesNotAnswerNothingIsImprovisedAndNobodyWaitsLong`, `anOutagePausesAndNeitherRejectsNorApprovesNorKeepsPictures` |
| STIR and other applications on the instance do not reach each other | `openbao_kyc_e2e.py` |
| An erased person stays erased | `anErasedPersonCannotBeFoundAgainFromTheAuditChain` |
| A revoked credential authorises nothing | `aCredentialEndsWhenRevokedOrExpiredAndNeverComesBack`, `identity_e2e.py` |
