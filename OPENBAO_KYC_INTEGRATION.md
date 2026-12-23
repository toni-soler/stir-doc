# Identity verification with its keys in OpenBao

STIR can keep the three keys of [identity verification](IDENTITY_VERIFICATION.md) in OpenBao's Transit engine instead of a
file on its own host. OpenBao is a **key service** here and nothing else: it never receives a picture, a name, a document
number or text read from a document.

**Status:** implemented and proven on disposable OpenBao instances (2.7.4). It has **not** been applied to any real instance. The
commands below are the ones to run when that is decided.

## What moves and what does not

| Key | Type | STIR sends | OpenBao answers |
|---|---|---|---|
| `stir-kyc-evidence` | `aes256-gcm96` | A random 32-byte key of one picture, with the picture's context as authenticated data | The wrapped key, or the key back |
| `stir-kyc-document-fingerprint` | `hmac`, 256 bits | A SHA-256 digest of community, purpose and document identifier | The keyed fingerprint |
| `stir-kyc-credential-signing` | `ed25519` | The credential: opaque ids, level, dates, nonce | The signature; the public keys, to verify in STIR |

All three are created `exportable=false` and `allow_plaintext_backup=false`. OpenBao does not let either be turned on without
permission to configure the key, which STIR does not have and the operator's policy does not allow.

```
picture ─► random key ─► AES-256-GCM in STIR ─► file on the evidence volume
                │
                └─► transit encrypt (authenticated data = community | row | kind) ─► wrapped key ─► PostgreSQL row
```

Choices worth knowing:

- **`encrypt`, not `datakey`.** `datakey` accepts `associated_data` and silently ignores it. Only `encrypt` binds the wrapped key
  to its row. The data key comes from the JVM's secure random generator.
- **No use of `rewrap`.** It cannot open what was wrapped with authenticated data. STIR unwraps and wraps again in memory.
- **A digest, not the number, for fingerprints.** Whoever operates OpenBao never sees a document number. A digest of a DNI can still
  be guessed by trying them all, so this protects from curiosity, not from an operator with bad intentions.
- **Signatures are verified in STIR** with the public keys, refreshed every minute. People already verified do not depend on
  OpenBao answering.
- **No OpenBao Agent.** It would add a process and a token file to the same host to save one login every ten minutes.

## Versions, and coming from a keyring

Versions are stored as 1000 plus OpenBao's: `1001` is Transit version 1. A version below 1000 belongs to the keyring used before.
Nothing is converted and no table changes.

1. `python scripts/identity_keys.py hand-over` writes `identity_keyring_before`: the old keys **without the private signing
   keys**. It can open, compare and check what it made. It cannot make anything new.
2. STIR moves the keys of pictures in use to OpenBao by itself within a minute.
3. Move `identity_keyring` off the host.
4. Empty `identity_keyring_before` when its credentials have expired (365 days) and its fingerprints are gone or retired.

A new installation leaves `identity_keyring_before` empty.

## Setting it up beside something else

The instance may already keep other applications' secrets. STIR gets mounts, policies and a role of its own:

```
transit-stir-kyc/      the three keys
approle-stir-kyc/      an AppRole mount with one role, stir-kyc-backend
stir-kyc-evidence, stir-kyc-fingerprint, stir-kyc-signing     what STIR may do (stir-backend/openbao/*.hcl)
stir-kyc-operator      who answers a STIR incident
quota stir-kyc         50 requests a second on the mount
```

`scripts/openbao_kyc.py setup` creates what is missing. It never deletes, never edits a mount it did not create, and stops if a
name is taken by another type. Run it from a workstation, as an OpenBao administrator:

```sh
export BAO_ADDR=https://openbao.internal.example:8200 BAO_CACERT=/path/openbao-ca.pem
export BAO_TOKEN=…                                     # an administrator's, short-lived; `bao token revoke -self` afterwards
python scripts/openbao_kyc.py setup --dry-run
python scripts/openbao_kyc.py setup --bound-cidrs 10.20.0.5/32      # STIR's address on the private network
bao token create -policy=stir-kyc-operator -no-default-policy -ttl=1h
```

If the instance supports namespaces (OpenBao 2.3 or later), prefer one: `BAO_NAMESPACE=stir-kyc … setup --namespace-create`, and
`STIR_IDENTITY_OPENBAO_NAMESPACE=stir-kyc`. Policies written inside a namespace cannot name anything outside it.

The operator makes the credential; the STIR host receives it closed:

```sh
python scripts/openbao_kyc.py secret-id                # operator: prints a token that opens once, for 15 minutes
python scripts/openbao_kyc.py install ROLE_ID          # STIR host: paste the token; writes two files in .local/secrets
cp openbao-ca.pem .local/secrets/openbao_ca
echo 'STIR_IDENTITY_OPENBAO_ADDRESS=https://openbao.internal.example:8200' >> .env
BAO_CHECK_FORBIDDEN=other/data/x,transit-other/keys/x python scripts/openbao_kyc.py check      # names of what it must not reach
touch .local/identity-openbao && python scripts/deploy.py
```

If `install` says the token was already opened, somebody else opened it: run `revoke-credentials` and find out who.

### By hand

What `setup` does, for whoever prefers to read it as commands:

```sh
bao secrets enable -path=transit-stir-kyc transit
bao write transit-stir-kyc/keys/stir-kyc-evidence type=aes256-gcm96
bao write transit-stir-kyc/keys/stir-kyc-document-fingerprint type=hmac key_size=32
bao write transit-stir-kyc/keys/stir-kyc-credential-signing type=ed25519
for p in stir-kyc-evidence stir-kyc-fingerprint stir-kyc-signing stir-kyc-operator; do bao policy write $p stir-backend/openbao/$p.hcl; done
bao auth enable -path=approle-stir-kyc approle
bao write auth/approle-stir-kyc/role/stir-kyc-backend token_type=service token_ttl=15m token_max_ttl=15m \
  token_no_default_policy=true secret_id_ttl=2160h secret_id_num_uses=0 token_policies=stir-kyc-evidence,stir-kyc-fingerprint,stir-kyc-signing \
  secret_id_bound_cidrs=10.20.0.5/32 token_bound_cidrs=10.20.0.5/32
bao write sys/quotas/rate-limit/stir-kyc path=transit-stir-kyc/ rate=50
```

## What STIR may do

Only this: wrap and unwrap with one key, one fingerprint per request, sign with the active version, and read the three keys'
versions and public halves. It has no `default` policy, no `list`, no `sys/*`, no token operation.

Two details of the policies matter more than they look:

- **`batch_input` is refused.** With it, one request tries thousands of document numbers and the rate limit means nothing. At 50 a
  second, trying every DNI takes about 23 days, in plain sight of the audit trail.
- **`update` without `create`.** Encrypting under a key that does not exist fails instead of inventing one.

**The operator cannot write policies.** Whoever can write the policy of a role they can sign in as can give themselves the whole
instance. The switches change which of STIR's three policies the role carries, from a closed list.

## Signing in

STIR reads the RoleID and SecretID from mounted files at each login, keeps a 15-minute token in memory, and signs in again at two
thirds of its life. A new SecretID needs no restart. **The SecretID ends after 90 days:** `status` shows when. Renew it before with
`secret-id` and `install`; the old one ends by itself or with `revoke-credentials`.

## The network

```
browser ─► STIR ─► private network, firewall ─► OpenBao :8200
```

- A browser never talks to OpenBao, and no answer to one names it, its keys or its errors.
- Allow port 8200 only from STIR's address. OpenBao needs no public address because of STIR.
- `https://` only. STIR trusts the CA given to it and no other, and checks the name. There is no setting to skip that.
- The image engine is on another network and cannot reach it.

## When it does not work

**Nothing is improvised.** No local key takes its place and no setting makes one do so.

| OpenBao is | A person sees | What STIR does |
|---|---|---|
| Down, unreachable, slow, sealed | "Not available now" when starting | 2-second timeout, one retry for a broken connection, and after three failures a circuit breaker: 5 seconds, doubling to one minute, with one request at a time to look |
| Presenting another certificate | The same | Never retried, never accepted |
| Refusing one operation | The same, within a minute | The other operations go on |

Verifications already sent wait and are tried each minute, without counting against the person, until their pictures are due (2
hours); then they are asked to repeat it. A reviewer cannot open pictures or approve; they can reject. **Deletion never needs a
key**, so pictures are destroyed on time during an outage. The rest of STIR does not notice.

If STIR restarts while OpenBao is down, it does not know the public keys. It then answers "not available" where an identity is
required, instead of "not verified".

The security dashboard shows the state under `keys.service`. The log says `KEY_SERVICE_…` with the reason and never what OpenBao
answered.

## Rotation

```sh
python scripts/openbao_kyc.py rotate evidence         # or fingerprint, signing; STIR notices within a minute
python scripts/openbao_kyc.py retire evidence 1       # destroys version 1 and earlier, for good
```

| Key | Retire the old version when | What ends |
|---|---|---|
| evidence | `evidenceByKeyVersion` on the dashboard shows only the new one (about two minutes) | Every old copy of a wrapped key |
| fingerprint | No fingerprint uses it, or at once if it leaked | Noticing the documents seen under it |
| signing | Its credentials have expired (365 days), or at once if misused | Those credentials |

### Cryptographic erasure

Deleting a picture deletes its file and sets its wrapped key to null. PostgreSQL still has the old bytes for a while, in dead rows
and in the write-ahead log: the red team found them. A snapshot of the host can keep both halves for years.

Rotating the evidence key, letting STIR move the few keys in use, and retiring the old version makes **every wrapped key ever deleted
useless, wherever a copy of it is**. The test copies a file and its wrapped key, does this, and neither OpenBao's administrator nor
the copies can open the picture. Do it monthly, and after any suspicion. It adds to deleting the file; it does not replace it.

It does not reach an OpenBao backup taken before: with that backup and its unseal keys, the old version exists again. Keep those
backups no longer than you would keep the pictures.

## Incidents

Each acts at once, on STIR alone:

| Need | Command (operator) |
|---|---|
| Stop everything | `disable all`, or in STIR switch the community off |
| Stop opening pictures | `disable evidence` |
| Stop issuing credentials | `disable signing` |
| A stolen token or SecretID | `revoke-credentials`, then `secret-id` and `install` |
| Rotate | `rotate …`, `retire …` |
| Go back | `enable …` |

`disable` revokes the tokens in use; repeating `setup` does not re-enable anything.

## Audit

Turn on an audit device, better two. In recent versions it is declared in the server's configuration, not through the API:

```hcl
audit "file" "main" { options { file_path = "/var/log/openbao/audit.log"  mode = "0600" } }
```

Each entry gives the time, the role `stir-kyc-backend`, the address, the operation and the key. Values are HMACs. The test checks that
no wrapped key, context, token or SecretID appears in the clear. A full audit disk stops OpenBao, **also for the other applications**: watch its space.

Alert on: a login from another address, more than a few refusals an hour, a rate of `hmac` far above that of verifications, and any
use of the operator's policy or of a root token.

## Recovery

- **OpenBao lost, with a backup:** restore it and unseal. Nothing changes in STIR.
- **Lost for good:** every credential signed by it stops being believed at the next restart and people verify again. Pictures under
  review cannot be opened and expire. Documents seen before are no longer noticed. No personal data is lost: there was none.
- Its backups contain the keys, encrypted under the barrier. Keep them apart from its unseal keys and from STIR's backups.

## One instance for this and for other applications?

**Yes, for now, if the list below is met. Plan a second one** when any of the conditions after it appears.

What separates them, tried in both directions in `openbao_kyc_e2e.py`:

| Layer | What it gives | What it does not |
|---|---|---|
| Mounts, policies, roles | STIR's token reaches nothing of the others', theirs nothing of STIR's, and STIR's operator cannot give any of them more | A policy with `*` written by mistake joins them. `check` finds it on STIR's side |
| Namespace, if used | Such a mistake inside it cannot reach outside | Administrators of the parent |
| Rate limit | STIR cannot exhaust Transit | Disk, memory and a full audit log are shared |
| Network | Each application from its own address | One listener, one version, one patch day |
| Storage, seal, backups | — | **Shared.** One set of unseal keys and one backup hold everything |
| Administrator, root, the host | — | **Shared.** Whoever has root has everything |

The question is what a shared root compromise adds.

- **Toward STIR:** the thief can issue credentials and, with STIR's database, guess document numbers from fingerprints. To see
  pictures they need STIR's host as well, and find only those under review. Serious, and repaired by rotating and verifying again.
- **Toward the other applications:** everything their secrets protect. It may be far worse than what STIR adds; weigh it first.

So the question to ask is whether **STIR's arrival makes the other applications' secrets easier to reach.** STIR is a
public web application, probably more exposed than an internal service. What it adds is one more host that can open a
connection to port 8200. With its policies that connection gives three operations, so exploiting it needs a flaw in OpenBao itself.
That residual risk is real, small, and kept small by patching.

A second instance would remove the shared root, unseal keys, backups and that flaw. It would also be a second system to patch,
unseal, watch and back up. With one person operating both, on the same infrastructure and with the same habits, it mostly
duplicates the weakest link. A neglected second instance is worse than one looked after.

**Conditions for sharing:** TLS, an audit device, the firewall rule, no root token left alive, unseal keys split or kept off both
hosts, versions up to date, `setup` reviewed and `check` run with the other applications' paths.

**Move STIR to its own when** other people start operating either side; the other secrets come to protect third parties; STIR's
identity verification leaves the pilot (hundreds of people, or a requirement for real transactions); an audit or an insurer asks; or
STIR's availability starts to matter to the others', or the reverse. Moving is cheap: `setup` on the new one, and credentials signed
before stop being believed, so people verify again. Doing it before opening to the public avoids even that.

## Tests

| | |
|---|---|
| `OpenBaoKeysTest` | Keys, contexts, rotation, retirement, outage, sealing, TLS, permissions, credentials |
| `OpenBaoIdentityPostgresTest` | The whole flow, an outage in the middle, coming from a keyring, cryptographic erasure |
| `scripts/openbao_kyc_e2e.py` | Isolation in both directions, the operator's limits, the switches, audit and storage |
| `scripts/identity_redteam_e2e.py --openbao NAME` | All of it over HTTP on a real stack |
