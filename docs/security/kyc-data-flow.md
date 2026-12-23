# Identity verification: data flow

```mermaid
sequenceDiagram
  participant P as Person (browser)
  participant S as stir
  participant V as evidence volume
  participant E as identity-engine
  participant D as PostgreSQL
  participant K as OpenBao (or keyring)
  P->>S: start (document type, country, consent)
  S->>D: verification, digest of the session token
  S-->>P: session token, side to turn to
  loop each picture
    P->>P: redraw on a canvas (metadata gone)
    P->>S: one-use slot, then raw JPEG
    S->>S: type, size and dimensions from the header
    S->>E: sanitize
    E-->>S: the same pixels as a new JPEG
    S->>K: wrap this picture's key; fingerprint of its pixels
    S->>V: AES-256-GCM, own key
    S->>D: wrapped key, fingerprint
  end
  P->>S: submit (token spent)
  S->>E: analyze (pictures in memory)
  E-->>S: candidate text lines, similarity numbers
  S->>S: check digits, decision
  S->>K: fingerprint (of a digest), sign the credential
  S->>D: result, claims, signals, signed credential
  S->>V: delete files
  S->>D: erase wrapped keys
  Note over S,D: or a reviewer looks first, within three days
```

## What each place holds

| Place | While processing | Afterwards |
|---|---|---|
| Browser | The picture, in memory | Nothing |
| `stir` memory | Picture, text read, document number, birth and expiry dates | Nothing (buffers are cleared) |
| `identity-engine` | Picture and face features, inside one process | Nothing: the process ends |
| Evidence volume | Ciphertext named by a random id | Nothing |
| PostgreSQL | Wrapped keys, digests, declared type and country | Level, type, country, adult or not, similarity score, signals, fingerprints, credential, audit |
| OpenBao | Wrapped or unwrapped keys and digests in passing; the credential to sign | Its own keys; an audit trail of HMACs |
| Logs | Codes and opaque ids | The same |
| Backups | Neither pictures nor their keys | As PostgreSQL, without evidence rows |
| Ledger | Nothing | Nothing |

## Four cryptographic tools, four jobs

| Tool | Used for |
|---|---|
| SHA-256 | Digests of random tokens and of nonce-carrying documents. Never of personal data. |
| HMAC-SHA256 | Document fingerprints; recognising a picture sent twice, by its pixels |
| AES-256-GCM | Pictures, and their keys. Bound to tenant, row and kind. |
| Ed25519 | Credentials |

Names, addresses and the text of the document are read by OCR in passing, used to find the number, and
dropped. No column could hold them; a test lists the columns to keep it so.
