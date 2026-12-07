# WebAuthn / hardware-backed Seven Keys credentials

A Seven Keys seat or the Guardian may be backed by a real WebAuthn/hardware
credential (a security key or a platform authenticator) as an alternative to
the original same-device SOFTWARE_ED25519 test ceremony
(`SEVEN_KEYS_GOVERNANCE.md`). This never replaces 7-of-7, Guardian
separation, or any other constitutional invariant; it changes only how a
credential proves it signed an exact payload. `CredentialEnvelope`
generalizes that proof across both types - a plain Ed25519 signature string
for SOFTWARE_ED25519, or a three-part WebAuthn assertion
(signature/clientDataJson/authenticatorData) for WEBAUTHN. Every new field
this adds is additive: a request that omits `credentialType`/`algorithm`/an
envelope resolves to SOFTWARE_ED25519/Ed25519, byte-for-byte the same
behavior as before this capability existed.

`WebAuthnCrypto` is a minimal, purpose-built registration/assertion
verifier, not a general WebAuthn relying-party library: it parses exactly
the CBOR/binary structures this codebase checks (clientDataJSON,
authenticatorData, a COSE_Key public key) and verifies a signature over
them. Supported algorithms are ES256, RS256 and EdDSA (RFC 8152 §8 -2557
-8/-257). Attestation is deliberately fixed to format `"none"`: no
attestation trust chain, no certificate verification, no metadata service,
no AAGUID allowlist. A clear security benefit was never shown for requiring
attestation here, and requiring it would add a real operational burden
(vetting authenticator models) with no corresponding gain, since STIR's own
constitutional signature verification is what actually protects governance
authority.

Registration (`navigator.credentials.create()`) is a two-step ceremony
owned by `WebAuthnCredentialService`, which never itself grants authority -
a verified credential only becomes constitutionally meaningful once its
resulting public key is submitted through the existing bootstrap/proposal
flow, exactly like a locally-generated Ed25519 key today.
`beginRegistration` issues a single-use, expiring (5-minute), actor/
authority/context-bound challenge; `context` (e.g. `"seat-3"`, `"guardian"`,
`"seat-3-incoming"` during a pending rotation) is purely an anti-mixup label
the caller must echo back unchanged, never itself constitutional authority.
`finishRegistration` verifies the attestation, then persists the WebAuthn
material (credential id, COSE key, initial sign_count, whether user
verification was required) in `stir.constitutional_webauthn_credential`,
separate from `stir.constitutional_seat`'s generic `public_key` column.

Assertion verification (`navigator.credentials.get()`) binds to an exact
governance payload the same way Ed25519 does, but through the WebAuthn
challenge rather than a raw signed message: `challenge =
base64url(SHA-256(domain || 0x00 || the exact domain-separated JCS
payload))` - the same bytes `SevenKeysCrypto.message()` already builds for
Ed25519, just hashed once more before becoming the WebAuthn challenge. A
different proposal, community, tenant, constitution version or seat
produces a different payload, hence a different digest, hence a
`clientDataJSON.challenge` mismatch - a captured assertion cannot be
replayed for anything else. Origin and RP ID are checked against
`stir.webauthn.allowed-origins`/`stir.webauthn.rp-id`
(`STIR_WEBAUTHN_ALLOWED_ORIGINS`/`STIR_WEBAUTHN_RP_ID`, defaulting to
`http://localhost:8089`/`localhost` for local development - a real
deployment must override both to its real public origin/hostname). A
cross-origin assertion is rejected outright.

The authenticator's own `sign_count` provides native clone/replay
detection, independent of and in addition to STIR's own "seat already
signed this proposal" dedup: once a credential's stored counter has ever
been nonzero, every later assertion must report a strictly greater value,
including a drop back to a lower or equal value - the spec's own signal of
a possibly cloned authenticator. This means a literal replay of the exact
same captured assertion for a second submission is rejected as
`400 Invalid constitutional signature` by the sign-counter check, one layer
before STIR's own `409 Seat already signed` dedup ever runs - a stronger
property than Ed25519's plain-signature replay handling, not a weaker one.
Proving the app-level dedup independently therefore needs a genuinely
fresh, validly-signed envelope for an already-signed proposal, not a raw
replay (`VALIDATION_WEBAUTHN_HARDWARE_CUSTODY.md` has the concrete case).
An authenticator whose counter has never left zero (many platform
authenticators with resident keys) is exempt from this check by
construction.

## Custody policy: user verification and device-bound credentials only (2026-12-07)

A seat or Guardian credential is high-stakes enough that two rules now hold
for **every** WebAuthn registration and assertion, enforced server-side in
`WebAuthnCrypto.requireCustodyFlags()` regardless of what the client asked
for (the server never trusts the client's own claim):

1. **User presence and user verification.** The authenticator data must have
   UP (bit 0) and UV (bit 2) set. A stolen security key without its PIN or
   biometric is useless. Refusal codes: `USER_PRESENCE_REQUIRED`,
   `USER_VERIFICATION_REQUIRED`. The former opt-out (`requireUserVerification`
   client-side, `user_verification_required` per credential) is gone: the
   column is now always written `true` and no longer read.
2. **No synced passkeys.** A credential whose Backup Eligible (BE, bit 3) or
   Backup State (BS, bit 4) flag is set is refused at registration with
   `SYNCED_CREDENTIAL_NOT_ALLOWED`: a multi-device passkey (iCloud Keychain,
   Google Password Manager, a password manager) can be copied to devices its
   custodian never registered, and sometimes shared with another person, so
   it cannot stand for "only this custodian holds this seat". Both flags are
   re-checked at every assertion, so a credential that later reports itself
   backed up stops counting immediately.

Still allowed: hardware security keys (YubiKey, TrustKey T110 and other FIDO2
keys with a PIN or fingerprint) and device-bound platform authenticators
(Windows Hello/TPM, Touch ID/Secure Enclave, Android device-bound keys), as
long as they verify the user. The client asks for
`authenticatorSelection: { residentKey: "discouraged", userVerification:
"required" }` and every assertion for `userVerification: "required"`; it does
not restrict `authenticatorAttachment` to cross-platform. The refusal codes
reach the screen as translated messages (`errorUSER_VERIFICATION_REQUIRED`,
`errorSYNCED_CREDENTIAL_NOT_ALLOWED`, `errorUSER_PRESENCE_REQUIRED`).

Honest limits: BE/BS and UV are what the authenticator reports; with
attestation `"none"` there is no trust chain, so a malicious or buggy
authenticator could misreport them. The policy stops ordinary synced
passkeys and PIN-less use, not a deliberately lying device. The software
same-device Ed25519 test credential is unaffected (it has no such flags and
remains a dev/E2E/demo fixture only). Purchase from the manufacturer or an
authorised reseller, an intact seal, a custodian-chosen PIN and
self-registration at the ceremony are custody duties the manual's checklist
asks for; STIR cannot verify them.

Tests: `WebAuthnCryptoTest` (registration refused without UP, without UV,
with BE, with BE+BS, with BS; assertion refused without UP, without UV, with
BE and/or BS), `WebAuthnCredentialServicePostgresTest.registrationRefusesUnverifiedOrSyncedCredentials`,
`WebAuthnSevenKeysPostgresTest.aWebauthnSeatSignatureWithoutUserVerificationOrBackedUpDoesNotCount`,
`stir-frontend/tests/webauthn-signer.test.mjs` (ceremony options), and the
browser proof `stir-main/scripts/webauthn_custody_policy_browser.py` (CDP
virtual authenticators: synced refused in the UI, a real no-UV registration
refused by the server, a device-bound UV authenticator accepted).

Non-extractable WebCrypto/WebAuthn key material means the private key
cannot be exported off the device holding it - real, but it does not mean
the key can't be misused in place by a compromised client (a malicious
extension, a compromised dependency/OS could still ask the credential to
sign an attacker-chosen challenge while unlocked). WebAuthn is a stronger
guarantee than governance-signer.js's own non-extractable WebCrypto Ed25519
keys (the key material truly never touches this origin's JavaScript at
all, unlike a WebCrypto `CryptoKey` which at least theoretically could be
exposed if the API allowed it), not an absolute one - never phrase either
as "cannot be used by an attacker."

## Migration (V16)

`public_key` (seat/history/authority) and `signature_base64url`
(constitutional_signature) widen from fixed-size `varchar` to `text`: a raw
32-byte Ed25519 key/64-byte signature fit the old sizing, but a COSE EC2/
P-256 key (~120 base64url chars) or an RSA-2048 assertion signature
(~342 chars) do not. `credential_type`/`algorithm` are added to
`constitutional_seat`, `constitutional_credential_history` and
`constitutional_authority` (as `guardian_credential_type`/
`guardian_algorithm`), defaulting to `SOFTWARE_ED25519`/`Ed25519` so every
existing row is unaffected. `constitutional_signature` gains
`client_data_json`/`authenticator_data`, both `NULL` for an Ed25519 row - a
stored WEBAUTHN signature must be independently re-verifiable at activation
time exactly like Ed25519 already is, which needs the full assertion
envelope, not just the raw signature bytes (those alone cannot be
re-verified without the challenge-binding clientDataJSON/authenticatorData
they were computed over).

Two new tables, both RLS-enforced the same way every other `stir.*` table
is: `constitutional_webauthn_credential` (id, tenant, authority, the
seat/guardian's `credential_id`, the WebAuthn `webauthn_credential_id`,
`rp_id`, `sign_count`, `user_verification_required`) and
`constitutional_webauthn_challenge` (registration-ceremony challenges
only - signing/assertion "challenges" need no separate table at all, since
they are deterministic digests of an already-unique, already
domain-separated governance payload, inheriting single-use from the
payload's own uniqueness plus the pre-existing
`constitutional_signature(proposal_id, seat_ordinal)` constraint).
`authority_id` on the credential table is not a foreign key: a credential
is registered and verified before the authority row exists during
bootstrap, exactly like `credentialId`/`controllerId` are already
client-generated UUIDs before bootstrap submits them. No attestation
statement, transport list or AAGUID is stored - none are needed for
verification (attestation is deliberately not required), and storing them
would be gratuitous authenticator fingerprinting.

## Frontend

`webauthn-signer.js` wraps the real `navigator.credentials.create()`/
`get()` calls and shapes their output into the wire payloads the backend
expects, mirroring `governance-signer.js`'s own per-`(authorityId, role)`
IndexedDB convention (`rememberCredential`/`recalledCredential`) so a later
signing action on this same device can find which physical credential
handles a role - a WebAuthn credential can only ever be invoked again from
the device/browser that registered it, WebAuthn's own model, not a STIR
limitation. `challengeFor(messageBytes)` computes
`base64url(SHA-256(messageBytes))`, the same digest construction
`WebAuthnCrypto` verifies server-side.

`governance.jsx`'s `CredentialRegistrar` component lets any seat/Guardian
registration point (bootstrap's `SeatRow`, `APPOINT_GUARDIAN`, and the
`ROTATE_CREDENTIAL`/`REPLACE_CONTROLLER` incoming-credential picker) choose
between the original same-device test ceremony (now explicitly labeled
"TEST CEREMONY / NOT DISTRIBUTED CUSTODY", not distributed custody) and a
real WebAuthn/hardware-backed credential. Registering a credential here
never itself grants authority, mirroring the backend guarantee.

**Known gap, not fixed in this increment:** `CredentialRegistrar` replaced
`ProposeForm`'s old plain "paste a public key" input for the
`ROTATE_CREDENTIAL`/`REPLACE_CONTROLLER` incoming-credential picker with a
generate-or-register-only choice. This means a public key genuinely
obtained on a different device (via the cross-device signing tool's
INVITATION/CONTRIBUTION paste flow, still fully intact for bootstrap's
`SeatRow`) can no longer be typed into that specific rotation form - the
operator must generate/register the incoming credential on the same device
running the rotation proposal UI. This is a real, narrowed capability for
that one form, found while fixing `governance_ui_browser.py`'s regression
(`VALIDATION_WEBAUTHN_HARDWARE_CUSTODY.md`), not something this increment
was scoped to redesign. If genuine cross-device rotation of a seat's
incoming credential becomes a real requirement, `CredentialRegistrar` needs
a third, explicit "I already have a public key" input path, not a silent
workaround.

## Real bug found only by running the real HTTP E2E

`SevenKeysService.verify()` originally read `webauthn.rpId` as a bare field
access from another class. `WebAuthnCredentialService` is `@Transactional`,
so Spring hands callers a CGLIB subclass proxy; CGLIB intercepts *method*
calls and correctly delegates them to the real target (why
`webauthn.allowedOrigins()`, `webauthn.credentialFor()` and the
controller's own `beginRegistration()`/`finishRegistration()` calls all
worked), but a raw *field* read on the proxy reference resolves against the
proxy object's own never-injected field slot, not the target's - silently
returning `null` instead of the `@Value`-injected value. Every WebAuthn
bootstrap/signature verification threw `NullPointerException:
"expectedRpId is null"` as a result. No Postgres/JUnit test caught this,
because `WebAuthnSevenKeysPostgresTest` (and every other `*PostgresTest` in
this codebase) constructs `SevenKeysService`/`WebAuthnCredentialService`
directly via `new`, bypassing Spring's container and therefore its
proxying entirely - only a real, running Spring Boot application driven
over real HTTP exercises the genuine, proxied wiring. Fixed by adding a
package-private `rpId()` accessor method, mirroring the pre-existing
`allowedOrigins()` method. See `VALIDATION_WEBAUTHN_HARDWARE_CUSTODY.md`
for the exact failure and fix.
