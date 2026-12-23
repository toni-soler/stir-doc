# Validation: identity verification

## Second pass: red team, hardening and OpenBao

2026-12-23, on a new isolated stack, with a disposable OpenBao 2.7.4 (TLS, raft, audit) that already kept a pretend neighbour application. **No real
OpenBao or host was touched.** What was attacked and found: [red team](docs/security/kyc-red-team.md).

| Gate | Result |
|---|---|
| Baseline before any change | `stir-backend` green; of the 14 new attack tests, 10 worked against it, and the two worst were followed to an IA3 credential in the wrong hands |
| `stir-backend` `mvn verify`, with real PostgreSQL and OpenBao | 427 tests, 0 failures (399 before): 14 attacks, 9 on the key service, 5 of the whole flow with OpenBao |
| `identity-engine`, unprivileged, read-only, without network | 16 of 16 |
| `stir-frontend` `npm test`, `i18n:validate` | 111 tests; 12 locales, 1337 keys each |
| `test_identity_keys.py` | 3 of 3 |
| `openbao_kyc_e2e.py` | Pass, also inside a namespace |
| `identity_e2e.py` | Pass with a keyring, and with OpenBao after a hand-over |
| `identity_redteam_e2e.py` | Pass with a keyring, and with OpenBao not answering, sealed, unreachable, rotated and retired |
| `identity_browser.py` | Pass, with OpenBao |
| Regression E2E on that stack: smoke, multitenant, marketplace, economic exchange, ordinary governance, essential needs, credit floor, platform admin refusal, community authority, governed boundary, agreement cases, manual, screenshots | Pass (13 of 13), with OpenBao |

**`audit-verifier`, compared under the same conditions.** `main` does not start its container with Testcontainers 1.20.6 on Docker 29, so
`main` was run with only that version changed to 1.21.4, as the branch has. The same 43 tests; the same 21 fail (2 failures, 19 errors),
one by one. 19 have the same message. The other two expect migration 19 to be the last and find 30 on `main` and 31 on the branch
(32 after this pass). They come from V20, which withdrew the grants the tests use. Not a regression.

Still not validated: everything in "Not validated" below, plus a real OpenBao with its network, firewall and backups, more than one `stir`
instance sharing it, and an attack by somebody who did not write the code.

## First pass

2026-12-23, on an isolated Compose project built from this branch, with the real engine (Tesseract,
YuNet, SFace) and PostgreSQL 17. Design: `IDENTITY_VERIFICATION.md`.

| Gate | Result |
|---|---|
| `stir-backend` `mvn verify` | 399 tests, 0 failures: 20 unit and 28 PostgreSQL tests are new for identity, one for its governance proposal |
| `identity-engine` tests, as its unprivileged user, read-only and without network | 10 of 10 |
| `stir-frontend` `npm test`, `i18n:validate`, `build` | 111 tests; 12 locales, 1336 keys each |
| `identity_e2e.py` (HTTP) | Pass, before and after rotating the three key families |
| `identity_browser.py` | Pass |
| `test_identity_keys.py` | 2 of 2 |
| Regression E2E: smoke, multitenant, marketplace, economic exchange, ordinary governance, essential needs, credit floor, platform admin refusal, community authority, governed boundary, agreement cases, manual | Pass |
| Audit verifier on that stack | `CLEAR`, no open incidents |
| `audit-verifier` `mvn verify` | 21 of 43 fail (2 failures, 19 errors), **the same counts as on `main`**: tests pinned to V19 and to grants V20 removed. Not caused or fixed here |

## What the E2E demonstrates

- From start to an IA3 credential with documents read by OCR and faces compared by the model; the files
  and their keys gone when the result appears.
- SVG, PDF, a 3.6-gigapixel PNG header, a broken JPEG and an oversized body are refused; a selfie sent
  twice is refused, on the same account and on another.
- Another person's face and an expired document are rejected, with no internal reason shown.
- The same document on a second account waits for a person. The reviewer gets no picture before taking it
  and none after deciding; the administrator, the subject and the platform superuser get none at all.
- With the engine stopped, the verification waits and finishes when it returns.
- A requirement blocks publishing, activating credit and signing; revoking blocks a signature that would
  otherwise be accepted. A compromised provider loses its credentials and no other's.
- **The whole `stir`, `stir_audit`, `ostris` and `idax_ledger` schemas and the logs of `stir`, the engine,
  the proxy and PostgreSQL were searched for the names, numbers and birth date on the documents, and for a
  session token: not found.**
- A backup made with `backup.py`'s options contains no evidence or upload-slot row.
- From inside the engine, a connection to the internet fails.

## Measured, on synthetic specimens

Machine-readable zone read in 51 of 51 random cards after reading at three sizes (19 of 20 before). Same
person in two photographs taken years apart: 0.81–0.92; different people: 0.06–0.15; thresholds 0.42 and
0.25. Four to ten seconds per verification. **These are specimens in good light and three faces.** They show
that the chain works, not how often it is right with real people.

## Not validated

- Real documents, real phones, real lighting; error rates across age, sex and skin tone.
- Attacks with prepared video, masks or injected cameras: assumed to succeed against the head turn.
- Any real external provider, eID or NFC; the only external one is a simulator.
- Load, and more than one `stir` instance.
- A penetration test, a DPIA and a legal review. **Needed before real people use it.**
- `--prod` deployment with the overlay: the compose files were checked, no production host was touched.
