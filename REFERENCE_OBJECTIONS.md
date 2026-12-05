# Reference objections: "why this band?"

*El valor en común* asks that questioning a reference be a route, not a complaint lost in a chat (R3):
a participant can object to a reference, its category or its eligibility, and gets a reasoned answer.
STIR already had two neighbouring mechanisms, and neither is this one:

- **Market integrity** (`MARKET_INTEGRITY.md`) is about manipulation: a signal about an observation,
  reviewed into a finding that changes which evidence is eligible.
- **Ordinary governance** (`ORDINARY_GOVERNANCE.md`) is a vote on a decision.

An objection asks for **reasons**. It changes nothing by itself.

## Model

`stir.reference_objection` (V26): the reference definition, the published reference it was raised
against (if any), the **ground**, a statement (10–4000 characters), the objector, and a lifecycle:
`OPEN` → `ANSWERED` or `WITHDRAWN`. Only `status` and `closed_at` are updatable.

| Ground | Means |
|---|---|
| `VALUE` | The value looks wrong. |
| `BAND` | The band looks wrong (too wide, too narrow, misplaced). |
| `CATEGORY` | What the definition covers is wrong or too broad/narrow. |
| `ELIGIBILITY` | Evidence that should not count was counted, or the reverse. |
| `OTHER` | Anything else about the reference. |

`stir.reference_objection_answer`: one per objection, append-only. The **outcome** is `UPHELD`,
`PARTLY_UPHELD` or `NOT_UPHELD`; the **reasoning** is required (10–4000 characters); the
**follow-up** says what will be reviewed (`POLICY_REVIEW`, `REFERENCE_REVIEW`, `CATEGORY_REVIEW`), and
must not be `NONE` unless the objection is not upheld.

Both tables are tenant-isolated by RLS, covered by the governed-state audit (domain `REFERENCE`), and
`idax_app` has no update on the answer.

## Rules

- **Who objects:** any person who can read references (`stir.references.read`). A service principal
  cannot. At most three open objections per person and reference.
- **Who answers:** only the community authority (`ReferenceService.requireCommunityAuthority`:
  tenant owner/admin while ordinary governance is off, an electorate member once it is on). Never the
  objector, and never the platform superuser by virtue of being one.
- **Who sees what:** every reader sees every objection, its statement and its answer. Who objected is
  visible only to the objector and to the community authority.
- **What an answer does:** nothing to the reference. A follow-up happens through the existing governed
  paths (a new reference proposal, a policy change, a definition review, a vote when ordinary
  governance is on). This keeps the reference history append-only and keeps an objection from becoming
  a back door around governance.
- The objector is notified (`OBJECTION_ANSWERED`, reference type `REFERENCE`); the notification opens
  `/stir/references?definition=<id>`.
- The objector may withdraw an open objection; an answered one stays.

## API

| Method | Path (under `/api/stir/tenants/{t}/references`) | Permission |
|---|---|---|
| GET | `/{definitionId}/objections` | `stir.references.read` |
| GET | `/{definitionId}/objections/summary` (open and answered counts) | `stir.references.read` |
| POST | `/{definitionId}/objections` `{ground, statement}` | `stir.references.read` |
| POST | `/objections/{id}/withdraw` | `stir.references.read` (the objector) |
| POST | `/objections/{id}/answer` `{outcome, reasoning, followUp}` | `stir.references.publish` or `stir.governance.vote`, then the community authority check |

Refusals carry a code: `OBJECTION_GROUND_INVALID`, `OBJECTION_STATEMENT_REQUIRED`, `OBJECTION_LIMIT`,
`OBJECTION_CLOSED`, `OBJECTION_OWN`, `OBJECTION_ANSWER_INVALID`, `OBJECTION_FOLLOW_UP_REQUIRED`,
`OBJECTION_REASONING_REQUIRED`.

## Validation

- `ReferenceObjectionPostgresTest`: any reader objects, only the authority answers with reasons,
  upheld needs a follow-up, answered once, append-only answer, identity hidden from other readers,
  own objection answered by someone else, withdrawal by the objector only, the three-open limit,
  tenant isolation.
- `reference-objections.test.mjs`, the manual tests.
- `stir-main/scripts/reference_objections_e2e.py` (HTTP) and `reference_objections_browser.py`.
