# Who decides what: the community charter

*El valor en común* asks that authority be describable (R14): a community must be able to show who can
decide what (scope, ordinary governance, constitutional seats, recovery, review, appeal), and a
technical role is never a vote. It also asks that a community can start without history (R15): it
states what it accounts for and what it deliberately does not, chooses an initial convention (fiat
orientation, time, a basket, or no number at all), and shows what is known, proposed and pending
before its first agreement.

STIR now has both halves.

## The statement (stored, governed)

`stir.community_charter` (V27), one row per version and community, append-only, audited (domain
`ORDINARY`):

| Field | Meaning |
|---|---|
| `scope` | What the community accounts for (10–2000 characters). |
| `exclusions` | What it deliberately does not account for (10–2000). |
| `initial_convention` | `FIAT_ORIENTATION`, `TIME`, `BASKET` or `NO_NUMBER`: where it starts from without history. |
| `convention_note` | Free text about that convention (up to 2000). |
| `review_by` | Within the next 730 days. |
| `proposed_by`, `decided_via`, `ordinary_proposal_id` | Who proposed it and how it was decided. |
| `canonical_json`, `digest_sha256` | The decision, canonicalised (`STIR-COMMUNITY-CHARTER-1`). |

It is decided exactly like the credit floor (`CREDIT_FLOOR_POLICY.md`): directly by the community
authority while ordinary governance is off (`PUT /api/stir/tenants/{t}/charter/statement`,
`stir.governance.manage`, 409 once governance is on), or by an approved `COMMUNITY_CHARTER_CHANGE`
ordinary proposal (`POST .../references/governance/ordinary/proposals/community/{c}/charter`), which
goes stale if another statement lands first.

The initial convention is a statement, not a number: it is never fed to a reference or an
observation. A community that wants a number publishes a seed or a reference through their own
governed paths.

## The overview (computed, never stored)

`GET /api/stir/tenants/{t}/charter` (`stir.references.read`) answers, at read time:

- **who decides day to day:** `WORKSPACE_OWNERS_AND_ADMINS` while ordinary governance is off,
  `ELECTORATE` (with its size and voting policy) once it is on;
- **the rules of the game:** whether the seven keys are set up, how many seats are active, the
  guardian's status, and the constitution's version and schema;
- the **credit floor** policy, the **retention** policy and **case review** (reviewers and
  threshold), or that they are not decided yet;
- **known:** references and seeds in force, described definitions, whether the statement and the
  credit floor exist;
- **proposed:** unpublished reference proposals, open votes;
- **pending:** open objections, approved decisions not yet executed, and every review date
  (statement, credit floor) with whether it is overdue;
- `readyForFirstAgreement`: a statement exists, and the community has a reference or a seed in force
  or chose `NO_NUMBER`.

No names are shown: the overview says which kind of authority decides, never that a technical role
(platform administrator, guardian, seat holder) carries a vote.

## Validation

- `OrdinaryGovernancePostgresTest.theCharterStatementIsDecidedLikeTheCreditFloorAndTheOverviewSaysWhoDecidesWhat`.
- `charter.test.mjs`, the manual tests.
- `stir-main/scripts/community_charter_e2e.py` (HTTP) and `community_charter_browser.py`.
