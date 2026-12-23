# Identity verification: what is kept, and for how long

| Data | Kept | Setting (`stir.identity.retention.*`) |
|---|---|---|
| Pictures, being collected or processed | At most 2 hours; destroyed with the result | `evidence` |
| Pictures of a rejected verification | Destroyed at once | `failed-evidence` |
| Pictures waiting for a reviewer | At most 3 days | `manual-review` |
| Record that a picture existed, with its keyed digest | 180 days (to notice a replay) | `replay` |
| Credential | Valid 365 days, or until the document expires | `credentials` |
| Ended credential | 730 days | `ended-credentials` |
| Fingerprint, verified person | While the subject exists | — |
| Fingerprint, rejected verification | 90 days | `failed-fingerprint` |
| Fingerprint after erasure | 180 days, unlinked from the account | `erased-fingerprint` |
| Verification result, steps, signals | While the subject exists; without attributes after erasure | — |
| Audit trail | 730 days; the database refuses to delete anything under a year | `audit` |

Lengthen these only with a written reason. `KycEvidencePurgeJob` applies them every minute, for every
community, also while verification is switched off.

## How destruction works

1. The result and "these pictures must go" (`PURGE_PENDING`) are one transaction: a crash cannot keep
   them.
2. The file is deleted and the wrapped key set to null. `PURGED` with a key present is impossible (a
   `CHECK`), and a purged row cannot come back (a trigger).
3. Whatever a row says, any file older than the longest period plus an hour is deleted by age alone.

`GET …/identity/v1/security/retention-status` answers `healthy: false` if anything outlived its period.
Monitor it.

A deleted wrapped key stays in PostgreSQL's dead rows and write-ahead log for a while. With the keys in OpenBao, rotating and
retiring the evidence key makes every such copy useless
([cryptographic erasure](../../OPENBAO_KYC_INTEGRATION.md#cryptographic-erasure)). It adds to deleting the file; it does not replace it.

## Backups

Deleting from production and keeping a copy for ever is not deleting. So:

- `scripts/backup.py` does not archive the `identity_evidence` volume, and leaves the rows holding
  wrapped keys and upload slots out of the dump.
- **Exclude that volume from host-level snapshots and filesystem backups.** A snapshot of the whole host
  within the hours a picture lives contains the ciphertext and its wrapped key, and the keyring too if there is one.
  This is the operator's part and STIR cannot check it.
- Store the keyring apart from the backups. Together, they allow guessing the document numbers behind
  the fingerprints.
- **Restoring an old backup undoes erasures and revocations made since.** Repeat them: compare the audit
  trail before restoring, or force reverification afterwards.
- A verification that was waiting at the time of the backup comes back without pictures. It cannot be
  approved; the person starts again.

## Erasure

*Erase my verified identity* destroys pictures, credential and claims, removes type and country from past
results, deletes the identity notices, and cuts the link from the account to the subject. What remains hangs from a random id with no
way back to the account: outcomes, signals, and for 180 days the fingerprint, so that an exclusion is not
undone by erasing and returning. The person's marketplace and economic records never depended on it.
Whether those 180 days are justified is a question for the legal review.
