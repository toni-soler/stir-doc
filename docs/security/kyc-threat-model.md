# Identity verification: threat model

Premise: the attacker eventually gets in. The aim is not that it cannot be hacked, but that a compromise
**does not automatically become a database of reusable identity documents and faces**. STRIDE letters in
brackets: Spoofing, Tampering, Repudiation, Information disclosure, Denial of service, Elevation.

## Assets, by what they are worth to a thief

1. Pictures in flight (minutes; up to three days under review).
2. The keyring: with the database, it opens pictures in flight, allows guessing document numbers from
   fingerprints, and signs credentials.
3. The link between an account and "verified, IA3, ES, identity card".
4. The integrity of results: a false "verified" is worth money to a fraudster.

## Threats

| Attack | Impact | Controls | Residual risk |
|---|---|---|---|
| **Database stolen** [I] | Who is verified, at what level, from which country | No personal columns; fingerprints are HMACs; pictures are elsewhere; wrapped keys need the keyring | Account-to-country link is exposed |
| **Database written to** [T,E] | Forged verification | Credential must rest on a VERIFIED row (trigger) and carry an Ed25519 signature; ended credentials cannot revive; tamper-evident chain (domain `IDENTITY`) | SQL can still destroy or revoke; detected, not prevented (`AUD-012`) |
| **Evidence volume stolen** [I] | Ciphertext of what is in flight | One key per picture, kept in the database; names are random | None without the database and the keyring |
| **`stir` server compromised** [all] | Sees pictures passing, uses every key, forges credentials, guesses numbers from fingerprints | Short life of evidence; no archive to take; decoding happens elsewhere | **High and real.** Bounded to pictures present during the intrusion. A KMS/HSM with a rate-limited MAC narrows it |
| **Engine compromised by a malicious file** [E,I] | Sees pictures being processed; can lie about readings | One limited process per job; no network route, disk, secrets or database; bounded, field-by-field reading of its answers; a person confirms by default | A lying engine can cause false results until noticed |
| **Provider breached** [I,S] | Its own archive; forged outcomes | Declared retention shown before use; `COMPROMISED` stops it and ends its credentials from our own records | What the provider kept is out of our hands |
| **Provider API key leaked** [S] | Forged calls to the provider | No real external provider ships; an adapter must keep its key as a mounted secret and pull results rather than trust callbacks | Depends on the adapter |
| **Operator account stolen** [E,I] | A reviewer's: pictures under review. An administrator's: automatic approval, revocations | Separate roles; pictures only of a review taken, 30 minutes at a time, rate-limited and recorded; two-step sign-in (Shell) | The queue can be read one review at a time until noticed |
| **Platform administrator** [E,I] | Would see everything elsewhere in STIR | No database grant; roster checked in the service; cannot name themselves | A platform admin able to change tenant ownership could become the authority and name operators: visible in the public roster and the audit |
| **Insider with host access** [all] | As a compromised server | As above | Accepted: infrastructure is trusted, for as short a time as possible |
| **Tenant breakout** [I,E] | Another community's data | Forced RLS on every table, also under the system scope; tenant mixed into encryption context and fingerprints | A database superuser |
| **Another member's verification** (IDOR) [I] | State of someone's verification | Random ids; row scope limited to one's own subject even if a query forgets to filter; same 404 for "not yours" and "not there" | — |
| **Backup leaked** [I] | As a stolen database | No pictures and no picture keys in backups; keyring apart | Host-level snapshots, if the operator does not exclude the volume |
| **Logs leaked** [I] | Opaque ids and codes | No content, token or exception message is logged; the E2E searches the logs | — |
| **Session stolen** [S] | Finish someone's verification with one's own pictures | Needs the account too; 20 minutes; single use; only a digest is stored; can be ended for everyone | An attacker inside the account itself |
| **Stolen document** [S] | Verify as its owner | Face match, head turn, reuse signal | Someone who looks alike. Document-only (IA2) is not protected from this |
| **Stolen selfie, replay** [S] | Pass the face check | Random side per session; one-use slots; a file seen before is refused and flagged | Same photo re-encoded, plus a generated turn. No certified liveness |
| **Forged document** [S] | A false identity | Check digits, printed against coded data, human confirmation by default | **A good forgery passes.** Only a chip or a registry check solves this |
| **Hostile upload** [D,E] | Crash or code execution | JPEG and PNG only, by content; size and dimensions from the header; redrawn before storage; raw body, never spooled to disk; no user-given name is read | A decoder zero-day, inside the engine |
| **Text in the document as an attack** [T] | Injection | No LLM is used. Text is matched against fixed patterns and check digits and is never executed, stored or shown | — |
| **Exhaustion** [D] | Verification stops | Rate limits, attempts per day, queue bounds, engine memory limits; STIR runs without it | Limits are per instance |
| **Reputation of others by probing** [I] | Learn whether a document is registered here | The person is told "being reviewed", never "reused" | A review instead of an automatic pass is itself a hint |
| **Supply chain** [T] | Malicious library or model | Wheels and models pinned by digest; no new Java dependency; engine isolated | Base images follow their tags, as in the rest of STIR |
| **"I did not approve that"** [R] | Denied actions | Append-only audit with actor and code, inside the tamper-evident chain | Whoever controls both the database owner and the auditor |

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
| A revoked credential authorises nothing | `aCredentialEndsWhenRevokedOrExpiredAndNeverComesBack`, `identity_e2e.py` |
