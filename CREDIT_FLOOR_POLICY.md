# Governed credit floor

The credit floor is how far below zero a participant account may go. Until this increment it was a
number osTRIS fixed when an account was activated (`-100000` minor units by default), with no author
and no way to review it. *El valor en común* asks for the opposite (R10): the floor is policy, with an
author and a review procedure, and a refusal for exceeding it is a limit that worked, never a
judgement on a price.

This document describes the two-level design STIR now implements, and the osTRIS operation that
applies it. It contains nothing specific to FreeFolk Market, fiat money or fees: a floor is a generic
mutual-credit concept that osTRIS already enforced.

## Two levels

| Level | Who | What | How |
|---|---|---|---|
| Constitution | Seven keys, 7-of-7 | The **bounds**: the lowest floor allowed (`creditFloorLowestAllowedMinor`) and the longest a policy may go unreviewed (`creditFloorReviewMaxDays`, 30–1095 days). | `AMEND_CONSTITUTION` (`SEVEN_KEYS_GOVERNANCE.md`). |
| Ordinary policy | The community | The **value** inside those bounds, with a review date and a reason. | Directly by the community authority while ordinary governance is off; only by an approved `CREDIT_FLOOR_POLICY_CHANGE` once it is on. |

Signing every adjustment 7-of-7 would let one absent or dissenting key freeze a number the community
must revisit periodically. The constitution therefore holds the bounds, which change rarely, and the
community decides the value, which is reviewed.

### Constitution schema 2

`STIR-MARKET-CONSTITUTION-2` is schema 1 plus the two bounds. A new authority is bootstrapped with
schema 2 (`-100000`, `365`); the golden vector shared by `SevenKeysCryptoTest` and
`governance-signer.test.mjs` is
`7de530bbc47c93a853d784170dd57106c173e96461d4501beffb3110880c1cb6`.

A schema-1 constitution stays valid. Until the seven keys amend it to schema 2 (an ordinary
amendment: `schema` and the two new fields are its affected fields), the bounds are the defaults
above, and every screen says they are defaults, not a constitutional decision. A constitution can
never go back from schema 2 to schema 1, and can never mix the two key sets.

Validation of the bounds: `creditFloorLowestAllowedMinor` is a string holding `0` or a negative
integer of at most 30 digits; `creditFloorReviewMaxDays` is an integer from 30 to 1095.

## Ordinary policy

`stir.credit_floor_policy` (V25) holds one row per version, per community. It is append-only
(`reject_reference_mutation`), tenant-isolated by RLS, covered by the governed-state audit (domain
`ORDINARY`), and `idax_app` may only `SELECT, INSERT` it.

A policy is valid only if:

- the floor is `0` or a negative whole number of minor units, and not below the constitutional bound;
- the review date is in the future and within `creditFloorReviewMaxDays` of today (UTC);
- it has a reason (1–2000 characters).

These checks run when a proposal is made and again when it is executed, because the seven keys may
change the bounds while a vote is open.

Each row keeps the author (`proposed_by`), how it was decided (`decided_via`:
`COMMUNITY_AUTHORITY` or `ORDINARY_GOVERNANCE`, with the proposal id in the second case), who
executed it, the constitution version it was checked against, the canonical JSON of the decision
(`STIR-CREDIT-FLOOR-POLICY-1`) and its SHA-256 digest, and the osTRIS policy version and number of
accounts it changed.

### Direct path

`PUT /api/stir/tenants/{t}/credit-floor` (`stir.governance.manage`) requires the community authority
(`ReferenceService.requireCommunityAuthority`: tenant owner/admin while ordinary governance is off)
and is refused with 409 once ordinary governance is on, exactly like a reference policy.

### Ordinary proposal

`POST /api/stir/tenants/{t}/references/governance/ordinary/proposals/community/{c}/credit-floor`
(`stir.governance.vote`) freezes the electorate and the current credit floor policy version. If
another credit floor policy lands before it is executed, the proposal is stale and cannot be
executed: it was voted against a policy no longer in force.

### Reading

`GET /api/stir/tenants/{t}/credit-floor` (`stir.economic.read`) returns the floor in force, the
policy with its provenance (or `governed: false` and the osTRIS default), `reviewOverdue`, the bounds
(`fromConstitution` says whether they come from a schema-2 constitution) and whether ordinary
governance is on. `GET .../credit-floor/history` lists every version.

## Application in osTRIS

STIR applies a policy through `PUT /api/ostris/communities/{c}/units/{u}/credit-floor`
(`OSTRIS_COMMUNITY_MANAGE`, osTRIS V9), naming the decision by `policyReference`
(`STIR credit floor policy v{n}`) and `policyDigest` (the STIR digest). osTRIS:

- sets the floor of every `INDIVIDUAL` account of the unit, through the locked account entities, and
  makes it the floor of every later activation in that unit;
- keeps an append-only history of policies, each with the decision digest and the number of
  accounts it changed;
- is idempotent per decision digest, so STIR may retry: STIR calls osTRIS before storing its own row,
  and a failure after osTRIS succeeded is repaired by retrying the same decision.

The person executing the decision needs `OSTRIS_COMMUNITY_MANAGE` (the same permission that bound the
marketplace to its community).

## What a new floor never does

- It never moves a balance and is never retroactive.
- A wider floor can be used at once.
- A tighter floor never forces anyone to pay back: osTRIS now accepts any **incoming** amount even for
  an account below its floor, and refuses only a debit that would end below it. Before V9 an account
  could not be below its floor, so this changes nothing for existing ledgers.

## Validation

- osTRIS: `CreditFloorPolicyPostgresTest` (applies to accounts and later activations; idempotent per
  decision; refusals; append-only; a raised floor stops payments but never receipts).
- STIR backend: `OrdinaryGovernancePostgresTest` (bounds, direct path, refusal once governance is on,
  vote and execution, staleness, append-only) and `SevenKeysCryptoTest` (schemas and bounds).
- STIR frontend: `credit-floor.test.mjs`, `governance-signer.test.mjs`, the manual tests.
- End to end: `stir-main/scripts/credit_floor_e2e.py` on an isolated stack.

### Results (2026-12-05)

| Gate | Result |
|---|---|
| osTRIS `mvn verify` (PostgreSQL 17, DEV VM) | 275 tests; the only failures are the 5 already failing on `main` (4 `ProtocolProofOutboxPostgresTest`, 1 unowned-controller case in `ProvisioningAndDiscoveryPostgresTest`). `CreditFloorPolicyPostgresTest` validates the schema like production (`ddl-auto=validate`), which caught a `char(64)` mapping a real stack refused. |
| STIR backend `mvn verify` | 322/322. |
| STIR frontend | `npm test` 85/85, `npm run build`, `npm run i18n:validate` (12 locales). |
| HTTP E2E, isolated stack | `credit_floor_e2e.py` PASS; regressions `smoke`, `economic_exchange_e2e`, `ordinary_governance_e2e`, `agreement_fulfilment_e2e`, `community_value_governance_e2e`, `consent_retention_e2e` PASS. |
| Browser | `credit_floor_browser.py` PASS (including a reload of the route); `governance_ui_browser.py` PASS (bootstrap with schema 2, 7-of-7 amendment, suspension, rotation). |
| Manual | Both copies updated; screenshots retaken with `manual_screenshots.py` (economic profile, new credit limit screen). |

Found and fixed on the way: the controller resolved the community outside a transaction, where STIR
does not set the tenant for RLS (403); a community without seven keys reported its default bounds as
constitutional.
