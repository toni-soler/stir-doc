# ADR-001: KYC privacy-preserving architecture

Status: accepted for implementation, 2026-12-23. Legal review and a DPIA are required before production
use with real people.

## Context

STIR needs to make fake and duplicate accounts harder and to let a community ask for a verified person
behind some operations. The usual answer is a provider that keeps documents and faces for years, which
turns any breach into a stock of reusable identities. There was no earlier KYC in STIR to migrate.
osTRIS already specifies a provider abstraction and minimal claims (its ADR-008) and a private risk
continuity separate from identity (its ADR-009); this follows both.

The question asked of every choice: what happens *when* this component is compromised?

## Decisions

**Documents and selfies are not stored.** Pictures live encrypted for as long as they are being checked
and are destroyed with the result. Encrypting and keeping them was rejected: an encrypted archive is
still an archive, one key away from being read. Destruction is doubled: the file is deleted and its own
key erased, so a surviving copy is unreadable.

**Ciphertext and keys are kept apart.** The picture is a file on a volume outside every backup; its key
is wrapped in a database row that is excluded from dumps; the wrapping key is a mounted secret. Any one
of the three alone reveals nothing. Object storage (MinIO) was rejected because it is archived daily.

**No biometric template is stored.** The engine returns a similarity number. Deduplicating by face would
need a biometric database, a far worse loss than the fraud it prevents.

**Deduplication uses HMAC-SHA256, never a plain hash.** There are about 10⁸ DNI numbers: a plain hash is
reversed in seconds. The key is not in the database, is versioned, and is mixed with the tenant. Per
community rather than global: communities are separate economies, osTRIS forbids a portable identifier,
and a global one would let one community learn about another. The cost is accepted: one document can be
verified once in each community.

**Nothing personal reaches a ledger.** Hashes of personal data on an immutable ledger are personal data
for ever. The only door takes digests of documents that carry a 256-bit nonce, and it is closed by
default. Verification never waits for it.

**The rest of STIR sees an assurance level.** A level and two claims answer every question the
marketplace has. The date of birth is reduced to "adult or not" in memory.

**Providers are replaceable.** They return findings; STIR decides. Which provider issued what is
recorded, so a provider's breach can be answered without going back to a document.

**Identity is separate from risk.** Signals stay with the verification. A verified person can behave
badly and an unverified one well; mixing the two would turn an identity check into a score.

**Pictures are decoded in a cage.** Image parsers are where hostile files win. Only the engine decodes,
with nothing worth stealing around it.

**A person confirms by default.** The automatic checks cannot tell a good forgery. Automatic approval
exists and is a community's explicit choice.

**STIR's roster grants access, not platform roles.** The platform superuser passes every permission check
in IDAX Core, so permissions cannot be the boundary. `idax_admin` has no grant on these tables.

**Keys that cannot be exported** (added 2026-12-23, after the red team). The three families can live in OpenBao's Transit engine. The
mode is chosen by configuration; there is no fallback, because a key invented during an outage is worse than the outage. Signatures
are verified in STIR with public keys, so an outage stops new verifications and not the people already verified. `encrypt` with a
key made in STIR was preferred to `datakey`, which ignores the context that ties a key to its row. Sharing an instance with
other applications is accepted under conditions ([OPENBAO_KYC_INTEGRATION](../../OPENBAO_KYC_INTEGRATION.md)).

**The credential names its holder.** An opaque subject was not enough: the link from subject to account is a column, and whoever
writes in the database could move it. The holder is a digest with the credential's nonce, and goes when the person is erased.

## Consequences

- A breach of STIR's identity verification is not, by itself, a database of reusable documents and faces.
- Disputes cannot be settled by looking at the document again: it is gone. The person verifies again.
- Rotating the fingerprint key cannot recompute old fingerprints; old key versions stay until theirs
  expire or are retired.
- Whoever controls the running STIR process can use its keys and see the pictures passing through. That
  risk is reduced in time, not removed. With OpenBao they can use the keys while they are there, slowly and
  leaving a trace, and take none away.
