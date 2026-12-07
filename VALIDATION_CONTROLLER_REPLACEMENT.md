# Validation: Seven Keys controller replacement and WebAuthn custody policy

Date: 2026-12-07. Branch `claude/seven-keys-replacement-mvp` in `stir-backend`,
`stir-frontend`, `stir-main` and `stir-doc`, branched from GitHub `main`. Design:
`CREDENTIAL_RECOVERY.md` (controller replacement), `WEBAUTHN_HARDWARE_CUSTODY.md`
(custody policy), `SEVEN_KEYS_GOVERNANCE.md`. All heavy checks ran on the DEV VM in
an own directory and an own, isolated compose project (`stir-7k`, ports
58089/58096), torn down with `down -v` afterwards. No shared stack was touched and
no production host was contacted.

## What changed

- `REPLACE_CONTROLLER` no longer fails closed. Six other active seats sign the exact
  proposal; the Guardian (execution domain) and the new key (possession domain)
  start a 7-day public notice (`POST /proposals/{id}/replacement-notice`); the old,
  suspended credential may object in `STIR:MARKET:OBJECTION:V1`
  (`POST /proposals/{id}/objection`), cancelling it for good; after the notice,
  `POST /proposals/{id}/activate` re-checks everything and replaces controller and
  credential. Migration `V29__controller_replacement_notice.sql` adds the append-only
  `constitutional_replacement_notice` and `constitutional_replacement_objection`
  tables (governed-verifier writes only, RLS, governed-state audit `CONSTITUTION`).
  The Caddy governed-write route covers the two new POST paths.
- WebAuthn seats and Guardian: UP and UV always required, BE/BS refused at
  registration and at every assertion (`USER_PRESENCE_REQUIRED`,
  `USER_VERIFICATION_REQUIRED`, `SYNCED_CREDENTIAL_NOT_ALLOWED`).
- Governance screen: propose (new holder, evidence, 7-day notice), sign, start the
  notice, countdown, object with the old key, activate after the notice. New labels
  and error messages in all 12 locales.
- User manual (es/en): new chapter 18 "Las Siete Llaves y el Guardián, en palabras
  sencillas" / "The Seven Keys and the Guardian, in plain words".

## Results

| Check | Where | Result |
|---|---|---|
| `mvn -s .mvn/public-settings.xml clean verify` (stir-backend, Testcontainers) | DEV VM | **345 tests, 0 failures, 0 errors** |
| `ControllerReplacementPostgresTest` (in the above) | DEV VM | 10/10: positive path with controllable clock (activation 1 s before the end refused, at the end accepted, freeze ended, new key counts for 7-of-7), objection cancels for good, objection before notice accepted / after notice refused, wrong signer counts, Guardian cannot forge/alter/substitute/object, Guardian removed during notice stops activation, one replacement at a time, cross-domain and cross-proposal replay refused, proposal shape validation, ordinary roles cannot write the new tables (SQLSTATE 42501) and the verifier cannot update/delete them |
| `SevenKeysPostgresTest` | DEV VM | 10/10 (old client-claimed final-resolution shape now refused at proposal) |
| `WebAuthnCryptoTest` / `WebAuthnCredentialServicePostgresTest` / `WebAuthnSevenKeysPostgresTest` | DEV VM | 9/9, 9/9, 8/8 (UP/UV/BE/BS registration and assertion refusals with codes; a seat assertion without UV or backed up does not count) |
| Frontend `node --test`, `npm run i18n:validate`, `npm run build` | DEV VM | **103/103 tests**, 12 locales x 1109 keys, build OK |
| `tests/manual.test.mjs` (in the above) | DEV VM | pass: chapter present in both languages, every named label exists in the UI of that language |
| `market_integrity_e2e.py` (HTTP, real Ed25519) | `stir-7k` | PASS, including: final-resolution shape 400; notice refused with 5 seats (409); public view shows `NOTICE_PERIOD`, reason and `noticeEndsAt`, no payload; activation refused during notice; second replacement refused; Guardian key and constitution-domain signature cannot object (400); old key objects -> `OBJECTED`; activation refused afterwards |
| `controller_replacement_browser.py` (Edge, rendered UI) | `stir-7k` | PASS: suspension, proposal, 6 signatures, notice start, countdown, activation disabled, objection with the old key, cancelled |
| `webauthn_custody_policy_browser.py` (Edge, CDP virtual authenticators) | `stir-7k` | PASS: synced (BE+BS) refused with the translated message; a real no-UV registration refused with `USER_VERIFICATION_REQUIRED`; device-bound UV authenticator registered |
| `webauthn_hardware_custody_e2e.py`, `webauthn_hardware_custody_browser.py`, `governance_ui_browser.py`, `governed_boundary_e2e.py`, `smoke.py`, `manual_browser_check.py` | `stir-7k` | all PASS (regression) |

Fixed along the way (pre-existing, not caused by this increment): three HTTP
fixtures (`market_integrity_e2e.py`, `governed_boundary_e2e.py`,
`webauthn_hardware_custody_e2e.py`) still signed a schema-1 constitution digest
although bootstrap installs schema 2 since the credit-floor increment, so their
bootstrap failed with "Invalid constitutional signature".
`manual_browser_check.py` hard-coded 21 chapters.

## Not verified

- Activation after a real 7-day wait over HTTP or in a browser: it is proven only by
  `ControllerReplacementPostgresTest` with a controllable clock. There is
  deliberately no HTTP way to shorten the notice.
- WebAuthn custody policy with real physical authenticators (YubiKey, Windows Hello,
  Touch ID, a synced iCloud/Google passkey): only CDP virtual authenticators and
  constructed authenticator data were used. BE/BS/UV are what the authenticator
  reports; with attestation `"none"` a lying authenticator is not detected.
- A WebAuthn-backed *objection* and a WebAuthn incoming credential for a replacement
  were not exercised end to end (the code paths are the same `verify()` as rotation;
  the Ed25519 paths are proven).
- The audit-verifier module adds no new rule for the two new tables (structure-only,
  like every other CONSTITUTION table except `market_constitution`).
- Real-world identity of the new controller: STIR does not verify it; the six
  signatures attest it.
