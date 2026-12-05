# Essential needs

*El valor en común* (R13): essential needs are named by the community, with reasons, scope and review;
priority, turns, reserves and provisional responses are policies with a cost and an author; proving a
need must not mean public exposure.

## The policy (governed)

`stir.essential_needs_policy` (V28): one version per decision, append-only, audited (domain
`ORDINARY`). It holds 1–20 categories, each with:

| Field | Meaning |
|---|---|
| `code` | `A-Z`, `0-9`, `_`; unique in the policy. |
| `name` | 3–80 characters. |
| `reason` | Why it is essential (10–500). |
| `scope` | What it covers (up to 500). |
| `access` | `PRIORITY`, `TURNS`, `RESERVE` or `PROVISIONAL`. |
| `accessNote` | How access works in practice (up to 500). |
| `cost` | The cost it puts on everyone else, stated plainly (10–500). Required. |

plus a review date (within 730 days). It is decided like the charter (`COMMUNITY_CHARTER.md`) and
the credit floor: `PUT /api/stir/tenants/{t}/essential-needs/policy` by the community authority while
ordinary governance is off (409 once on), or an approved `ESSENTIAL_NEEDS_POLICY_CHANGE` proposal
(`POST .../references/governance/ordinary/proposals/community/{c}/essential-needs`), stale if another
policy lands first.

**Declared, not automated.** STIR shows the access policy next to verified needs. It never allocates,
ranks, reserves or refuses anything by itself: the community acts on what it declared. Automating an
allocation would turn a policy into an imposed effect, which the book reserves for governed paths.

## Claims (private verification)

`stir.essential_need_claim` (V28, JPA entity `EssentialNeedClaim`), audited (domain
`ESSENTIAL_NEEDS`):

- **Who claims:** the owner of an `ACTIVE` `WANTED` listing, under a category of the policy in force,
  with a private statement (10–2000 characters). One live claim (pending or verified) per listing.
- **Who reads the statement:** the claimant and the community authority, nobody else.
- **Who decides:** only the community authority (`requireCommunityAuthority`), never the claimant.
  `VERIFIED` or `DECLINED`; a decline needs a note (only the claimant reads it). The claimant is
  notified (`ESSENTIAL_CLAIM_DECIDED`, reference type `LISTING`).
- **What everyone else sees:** for a verified claim only, the category's name, its declared access,
  its note and cost, and the policy version. Nothing while pending, nothing after a decline, never the
  statement or who decided.
- The claimant may withdraw a pending or verified claim.

## API (under `/api/stir/tenants/{t}/essential-needs`)

| Method | Path | Permission |
|---|---|---|
| GET | `/policy` | `stir.listings.read` |
| PUT | `/policy` | `stir.governance.manage` + community authority |
| POST | `/claims` `{listingId, categoryCode, statement}` | `stir.listings.create` (the owner) |
| GET | `/claims/mine` | `stir.listings.read` |
| GET | `/claims/pending` | `stir.references.publish` or `stir.governance.vote` + community authority |
| POST | `/claims/{id}/withdraw` | `stir.listings.read` (the claimant) |
| POST | `/claims/{id}/decision` `{decision, note}` | as pending |
| GET | `/listings/{listingId}`, `/listings?ids=...` | `stir.listings.read`: the public status |

`GET /charter` counts named categories (`known.essentialCategories`), pending claims
(`pending.essentialClaims`) and the policy's review date.

## Validation

- `OrdinaryGovernancePostgresTest.theEssentialNeedsPolicyIsDecidedLikeTheCharter`.
- `EssentialNeedClaimServiceTest` (claim rules; the public view never carries the statement).
- `essential-needs.test.mjs`, the manual tests.
- `stir-main/scripts/essential_needs_e2e.py` (HTTP, real PostgreSQL, RLS and the authority check) and
  `essential_needs_browser.py`.
