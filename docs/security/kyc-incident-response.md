# Identity verification: incident response

The switches are in *Manage identity verification → Security → If something goes wrong*, for the
community's security role. Each acts on one community; repeat it in every one. All are recorded.

**First, always:** write down when it started. What was exposed is what was in flight in that window, and
the audit trail (`GET …/security/audit`) says which verifications those were.

| Need | Do |
|---|---|
| Revoke one credential | *Verifications → Revoke* |
| Stop everything, this community | Administrator: switch off *Offer identity verification* |
| Stop everything, this installation | Remove `.local/identity` and redeploy. **Purge first:** without the overlay `stir` no longer mounts the evidence volume, so nothing cleans it |
| End verifications being started | *End verifications being started* |
| Destroy every picture | *Delete every picture now* |
| Stop one provider | *Stop* next to it. Its credentials stay valid |
| A provider was breached | *Mark as compromised*: it stops and every credential from it ends |
| Everyone verifies again | *Ask everyone to verify again* |
| Rotate or remove a key | [Key rotation](kyc-key-rotation.md) |

With the keys in OpenBao, its operator has switches of their own, which act on STIR alone and at once
([list](../../OPENBAO_KYC_INTEGRATION.md#incidents)): `disable evidence|signing|fingerprint|all`, `revoke-credentials`, `rotate`, `retire`.

## By scenario

**A token or SecretID of OpenBao stolen.** `revoke-credentials`. Read OpenBao's audit trail for what that role did and from where. If
it signed, `rotate signing`, `retire signing`, and ask everyone to verify again. If it computed many fingerprints, treat document
numbers as guessed. Other applications on the instance are not affected: that role reaches nothing of theirs.

**OpenBao itself, its root token or its unseal keys.** It is an incident of **every application on the instance**: their owners
replace what it kept. For STIR, set up a new instance, ask everyone to verify again and delete every picture. Do not reuse any key.

**OpenBao down or sealed.** Not a breach. Verifications wait and pictures are still deleted on time. Do not put a keyring in its
place: new work would be signed with a key that is not protected.

**Server or keyring compromised.** With OpenBao, `revoke-credentials` first: from then on a copy of the disk opens nothing. Delete every picture. Take the host offline and rebuild it. Replace all
three key families and retire the old versions; retire the fingerprints of the old version; ask everyone
to verify again. Pictures in flight during the intrusion must be assumed seen: those people are to be
told.

**Database leaked, keyring safe.** No picture or number is exposed. The link between accounts, level and
country is. Rotate the fingerprint key as a precaution.

**Database and fingerprint key leaked.** Treat document numbers as guessable. Rotate the fingerprint key
and retire the old version's fingerprints.

**Signing key leaked.** Rotate and retire the old version: every credential it signed stops working at
once. Ask everyone to verify again, so that records match.

**External provider breached.** Mark it as compromised. The people affected are those whose
verifications name that provider; no document is needed to find them. They receive a notification.

**Operator account stolen.** The community authority removes the person's roles, which acts at once.
Search the audit for `EVIDENCE_VIEWED`, `REVIEW_APPROVED` and `CONFIGURATION_CHANGED` by that person;
revoke what they approved.

**Pictures past their deadline.** `retention-status` says `healthy: false`. Check that `stir` is running
and can write to its evidence volume, then delete every picture by hand. If they were exposed meanwhile,
it is a breach.

## Afterwards

A breach of personal data may have to be notified to the authority within 72 hours and to the people
affected (GDPR arts. 33 and 34). That decision belongs to the controller of the installation, not to this
document.
