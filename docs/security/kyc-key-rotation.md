# Identity verification: key rotation

With the keys in OpenBao, see [OPENBAO_KYC_INTEGRATION](../../OPENBAO_KYC_INTEGRATION.md#rotation). What follows is for a keyring.

One secret, `stir-main/.local/secrets/identity_keyring`, holds three families of keys, each with versions.

```sh
python scripts/identity_keys.py status
python scripts/identity_keys.py rotate wrapping      # or fingerprint, signing
docker compose … restart stir
python scripts/identity_keys.py retire wrapping 1    # later, then restart again
```

New work uses the active version; older ones keep working until retired. Copy the file off the host after
each change.

| Family | Protects | When to retire the old version | What retiring ends |
|---|---|---|---|
| `wrapping` | The key of each picture | A few minutes after restarting: STIR moves the keys in use by itself (`evidenceByKeyVersion` on the dashboard) | Pictures still wrapped with it become unreadable |
| `fingerprint` | Document fingerprints and file digests | When no fingerprint uses it (dashboard, by key version) | The same document is no longer noticed against those |
| `signing` | Credentials | After the credential validity (365 days) | Every credential it signed stops working |

Fingerprints cannot be recomputed under a new key: the documents are gone. That is why the old version
stays for comparing. **If the fingerprint key leaked, do not wait:** rotate, retire it, and call
`POST …/identity/v1/security/fingerprints/{version}/retire` in each community to delete what it produced.

**If the keyring is lost**, every credential becomes invalid and people verify again. Nothing else is
lost: there is nothing to recover.

`KeyManagementService` is the seam. Callers never see a master key. OpenBao is behind it today; a cloud KMS or an
HSM would go in the same place.

`python scripts/identity_keys.py hand-over` moves from a keyring to OpenBao without losing credentials,
fingerprints or pictures in flight.
