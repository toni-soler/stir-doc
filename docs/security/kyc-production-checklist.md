# Identity verification: before real people use it

Every line needs a name and a date. One missing is a reason not to open.

```
Legal
[ ] DPIA completed
[ ] legal review completed (legal basis for biometric data, consent text, the 180 days after erasure, breach notification)

OpenBao (OPENBAO_KYC_INTEGRATION.md)
[ ] version supported and up to date
[ ] OpenBao TLS verified: STIR has the right CA, and `check` runs against the final name
[ ] OpenBao audit enabled, on a disk with watched space
[ ] KYC policy reviewed (stir-backend/openbao/*.hcl) by whoever administers the instance
[ ] the other applications' policies reviewed: none reaches transit-stir-kyc/, approle-stir-kyc/ or *
[ ] Transit keys created
[ ] exportable=false and allow_plaintext_backup=false on the three (`status`)
[ ] STIR AppRole created, bound to STIR's address (`--bound-cidrs`)
[ ] token TTL configured: 15 minutes; SecretID: 90 days, with its renewal in a calendar
[ ] isolation from other applications tested: `check` with BAO_CHECK_FORBIDDEN set to their real paths, and the reverse with their roles
[ ] administrator's token revoked; no root token alive
[ ] OpenBao backups kept apart from its unseal keys and from STIR's backups

Host
[ ] firewall rules applied: 8200 only from STIR, no public address
[ ] evidence volume excluded from backup and from host snapshots
[ ] swap/core dumps reviewed: containers with the overlay's limits; the host's disk encrypted, swap included
[ ] kernel.yama.ptrace_scope at least 1
[ ] identity_keyring moved off the host after hand-over
[ ] any proxy in front of Caddy does not write request bodies to disk (nginx does by default: proxy_request_buffering off)

Drills, on a copy
[ ] incident switches tested (`disable`, `enable`, `revoke-credentials`; provider, purge and sessions in STIR)
[ ] key rotation tested, and retirement of the old version
[ ] purge tested: retention-status healthy and watched
[ ] OpenBao stopped and sealed: identity verification pauses, the rest goes on
[ ] a backup restored

Outside eyes
[ ] penetration test completed by somebody who did not build it
[ ] thresholds tried with real documents, phones and people of different age, sex and skin tone
```
