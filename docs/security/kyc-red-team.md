# Identity verification: red team

2026-12-23, by the same agent that wrote the feature, on an isolated stack with the real engine, PostgreSQL 17 and OpenBao 2.7.4.
**It does not replace a penetration test by somebody else.** Baseline: stir-backend `0cd689d`, stir-frontend `cda34b4`, stir-main
`97f2f4e`, stir-doc `2c77215`. Each attack was run against that code first; those that worked were fixed and stay as tests.

"Writes in the database" means arbitrary SQL as the application's role. "Owns the database" means its superuser, with triggers and
row security switched off.

## Findings

| # | Severity | What worked before | Now | Test |
|---|---|---|---|---|
| 1 | **CRITICAL** | Whoever writes in the database moved a verified subject to their own account (`update identity_subject set user_id=…`) and **was IA3 with a genuine credential**: the signature named an opaque subject and the link to the account was an unsigned column | The signed credential names its holder (a digest with its own nonce). The database only lets the link be cut. Holds even against the owner of the database | `movingAVerifiedSubjectToAnotherAccountIsWorthNothing` |
| 2 | **HIGH** | A revoked credential, deleted and inserted again with the same signature, was valid again | It cannot be deleted while its subject has an account, nor inserted at any moment but its issue. See "Not fixed" for the owner of the database | `aRevokedCredentialCannotBeDeletedAndPutBack` |
| 3 | **HIGH** | The community authority, or with ordinary governance any single voter, named themselves reviewer and opened documents | Nobody names themselves reviewer (service and database), and a reviewer holds no other role | `whoNamesReviewersCannotBeOne…` |
| 4 | **HIGH** | A selfie already used passed as new by adding one byte. STIR's own E2E did it | The fingerprint is of the pixels as the engine redraws them: trailers, metadata, comments and a lossless change of format no longer help | `aSelfieIsTheSameSelfieWithOtherBytesAroundIt`, `test_the_same_pixels…` |
| 5 | **HIGH** | The image engine, "with no way out", **reached the SSH port of its host** through the bridge's gateway | The network has no host address. No port of the host, no name, no address answers | `identity_redteam_e2e.py` |
| 6 | MEDIUM | From a database dump, the account of an **erased** person: the audit chain keeps a plain digest of each row, everything else in the row is known and a community has few accounts. The same for their erased country and type of document | A random salt in the row, erased with the person | `anErasedPersonCannotBeFoundAgainFromTheAuditChain` |
| 7 | MEDIUM | The same person, by the hour: their "identity" notices had the time of each step, which the erased records also keep | Erasing deletes those notices, and only those can be deleted | `identity_redteam_e2e.py` |
| 8 | MEDIUM | A verification marked `EXTERNAL` in the database, or with pictures missing, could be approved by an honest reviewer | Whether pictures are needed is decided by the provider's nature, and every required file must exist | `aVerificationWithoutItsPictures…`, `everyRequiredPictureMustStillExist…` |
| 9 | MEDIUM | A process left behind by a hostile picture survived its job and was there for the next person's pictures. On hosts without Yama it could read them | Leftovers are killed before the answer goes out; if they come back the container ends. Memory is closed to processes of the same user | `Cage`, `test_its_memory_is_closed…` |
| 10 | MEDIUM | `stir` ran with every default capability, a writable root, core dumps (piped to the host's crash collector), and could be swapped or attached to | Read-only, no capability, no new privileges, no core or heap dump, no swap, a small `/tmp` without execution | `identity_redteam_e2e.py` |
| 11 | MEDIUM | The wrapped key of a deleted picture stays in PostgreSQL's files. With the keyring and a copy of the file, it opens | With OpenBao, rotate and retire: every such copy is useless. With a keyring it remains, for as long as the write-ahead log does | `destroyingTheFileOrTheKeyIsEachEnough` |
| 12 | LOW | Any operator whose name was on a verification could read its evidence rows by SQL, reviewer or not | Only a reviewer; nobody writes them but the pipeline | `anOperatorWhoIsNotAReviewer…` |
| 13 | LOW | For up to a minute after its deadline, a review could still be opened and approved | The deadline is checked when asked | `aReviewIsOverAtItsDeadline…` |
| 14 | LOW | Evidence files were `rw-r--r--` inside a closed directory | `rw-------` from the moment they exist | `onlyTheProcessCanReadAnEvidenceFile…` |
| 15 | LOW | A picture could be exchanged between submitting and processing, in a window of milliseconds | The verification is locked while a picture is stored | Reviewed; the window was not reproduced |
| 16 | LOW | The engine tried every decoder OpenCV has | JPEG and PNG only, checked again next to the decoder | `test_only_two_decoders_ever_run` |
| 17 | INFO | The manual said a copied picture "is no use" in the head turn | It says it is harder, not impossible | — |

## What held from the start

292 requests with somebody else's ids from 15 seats (another member, the person themselves, the platform administrator, each
operator, operators of another community from both sides, nobody, damaged and unsigned tokens): all refused, and an existing
verification looks the same as an invented one. Reading, changing, deleting and joining across communities by SQL, with every
scope a session can claim. Copied, edited, unsigned, expired and wrong-key credentials. Asking for IA4 or adding fields to a request.
22 hostile files (disguised types, truncated and random images, a 3.6-gigapixel header, text and pixel bombs, null and Unicode bytes,
path names): refused in under a second and leaving nothing. Slots, sessions and turns of another person or another attempt, and
used eight times at once. Two decisions at once. Actuator, heap dumps, the Docker socket, metadata addresses, Internet, DNS. Names,
numbers, dates, pictures, tokens and keys in the database and in the logs of five containers.

## Not fixed, and why

- **Whoever writes in the database can lie to an honest process.** They can add themselves to the roster, switch on automatic
  approval, or change signals, and then obtain a credential through the application. No row makes a credential, but rows decide who
  may ask for one. This is `AUD-012` of the whole of STIR, not of this module. Signing the roster and settings would close it here.
- **The owner of the database can bring back a revoked credential** of the same person until it expires, with triggers off.
  Tried: **the audit verifier does not notice either**, because it checks recorded events and this leaves none. Revocation has to be
  remembered somewhere they do not own. Rotating and retiring the signing key ends them all.
- **`stir` compromised while running** sees the pictures it handles and can use its three operations. OpenBao bounds it: no key
  leaves, the rate is limited, and `revoke-credentials` ends it. Pictures and numbers read also pass through Java strings, which
  cannot be wiped.
- **There is no strong liveness.** The turn has two answers and ten attempts a day. Two stolen photographs, one of them mirrored if
  need be, or a prepared video, can satisfy it. It makes replaying one picture harder and that is all. A person confirms by
  default; certified liveness needs a provider built for it.
- **A picture photographed again, or saved again with loss, is a new picture** for the replay check.
- **With ordinary governance on, any one voter can name another person as reviewer.** Making it a vote is a decision about
  governance, not a repair. The roster is public and every change is recorded.
- **The engine can open a connection to `stir`,** because Docker has no one-way networks. It has no account there.
- **Limits per person live in memory, per instance,** as in the rest of STIR.
- A reviewer can photograph their screen.

## If it is stolen

| What | What the thief has |
|---|---|
| **A. PostgreSQL** | Which accounts are verified, at what level, from which country, whether adult, when; keyed fingerprints; credentials that serve no other account. **No name, number, date, picture or face, and no way to make an IA3.** An identity cannot be rebuilt or reused from it |
| **B. The evidence volume** | Files with random names that do not compress. Their dates and sizes. Nothing else |
| **A and B together** | The same: the keys that open the wrapped keys are in neither |
| **C. The host, switched off, with a keyring** | Everything together: **the pictures in flight** (minutes, or up to three days under review), guessing numbers from fingerprints, and signing credentials. Use OpenBao, or at least an encrypted disk |
| **C. The host, switched off, with OpenBao** | A SecretID. It serves only from STIR's address and until `revoke-credentials`; after that the pictures cannot be opened by anybody |
| **D. The host, running** | What passes while they are there, and STIR's three operations |
| **E. OpenBao's storage, sealed** | Names of mounts and keys. No content |
| **F. STIR's token** | For 15 minutes at most and 50 times a second: unwrap a key (useless without its file and row), try a number, sign a credential. No key, no other mount. `disable` or `revoke-credentials` ends it at once |
| **G. STIR's role, against another application on the instance** | Nothing: tried on its mounts, keys, role and policies |
| **H. That application's role, against STIR** | Nothing: tried on the three operations, the keys and the role |
| **I. OpenBao's root or administrator** | **Everything of every application on it.** Logical isolation ends here. They can sign as STIR, and with STIR's database guess document numbers. They cannot export STIR's keys, and need STIR's disk to see a picture. Replace what the instance kept and STIR's three keys, ask everyone to verify again |

## The claims, tried

| Claim | Result |
|---|---|
| Each photograph has its own key | True. Each key was tried on every file: it opens its own only |
| Photographs are outside the database and backups | True for STIR's own backups. A snapshot of the host is the operator's to exclude |
| When it ends, photograph and key are deleted | True for the application, with one precision: PostgreSQL keeps the old bytes for a while (finding 11) |
| No names, numbers or birth dates in the database or logs | True. Searched in four schemas and five containers |
| An `INSERT` does not make an IA3 | True for an `INSERT`; **false for an `UPDATE` until finding 1** |
| Communities, people and reviewers are isolated | True, except for reviewers who named themselves (finding 3) |
| The engine has no network | **False until finding 5** |

## Running it again

```sh
mvn verify                                                            # stir-backend, needs Docker
docker build --target test identity-engine                            # and run it: --network none --read-only --tmpfs /tmp
python scripts/openbao_kyc_e2e.py                                     # stir-main, no stack needed
python scripts/identity_redteam_e2e.py [--openbao NAME]               # an isolated stack; it writes in the database as its owner
```
