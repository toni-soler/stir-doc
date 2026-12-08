# Credential recovery and controller replacement

The Guardian is a separate credential, not an eighth constitutional vote. With
an exact signed payload naming authority, community, seat, credential, reason,
evidence references, expected governance sequence and informative timestamp, it
can perform `EMERGENCY_SUSPEND_CREDENTIAL`. This leaves the controller in place,
invalidates the credential for new signatures, appends a permanent event and
freezes constitutional amendments. A second unilateral suspension fails while
one seat is not ACTIVE. Guardian removal by 5/7 remains available during a
freeze. A removed Guardian immediately loses suspension and recovery authority.

Same-controller rotation is an immutable `ROTATE_CREDENTIAL` proposal. It names
the old and new credentials, new public key, unchanged controller, reason and
continuity evidence references. All six other active seats sign the exact
proposal (6-of-6); the new key signs a separate possession domain; the active
Guardian signs the same proposal in its execution domain. The Guardian cannot
alter the payload or supply a missing seat signature. Activation appends old-key
REVOKED and new-key ACTIVE history, preserves the controller and ends the freeze
only after all seven seats are active. Reusing a credential or another seat's
public key is rejected. The six signatures attest the continuity assertion;
STIR does not claim to have independently verified a real person's identity.

## Controller replacement (`REPLACE_CONTROLLER`)

When a seat holder leaves for good (or can no longer be reached), a different
person can take the seat. Until this increment `REPLACE_CONTROLLER` failed closed
(`FINAL_RESOLUTION_VERIFICATION_UNAVAILABLE`) waiting for an osTRIS
final-resolution proof, so a permanent departure locked the seven keys. The
community has decided the rule instead; it is implemented as follows.

1. **Precondition.** The Guardian has already suspended the seat's credential
   with `EMERGENCY_SUSPEND_CREDENTIAL`, so constitutional amendments are frozen.
   The one-suspension-at-a-time rule means only one seat can be in replacement.
2. **Immutable proposal.** Its signed `after` names `affectedSeat`,
   `oldControllerId` and `oldCredentialId` (both must match the suspended seat),
   the new `controllerId` (different from the old one and not holding any other
   seat), `newCredentialId`/`newPublicKey` (never used by this authority before,
   not the Guardian's key; optional `credentialType`/`algorithm` exactly as for
   rotation, so Ed25519 or WebAuthn), `replacementEvidenceRefs` (at least one),
   `reason` and `noticePeriodDays`, which must equal 7. Signers therefore see the
   notice period in what they sign.
3. **Signatures.** All six other active seats sign the exact proposal in
   `STIR:MARKET:CONSTITUTION:V1` (6-of-6; the replaced seat cannot sign). Then
   `POST /proposals/{id}/replacement-notice` carries the active Guardian's
   signature over the same payload in `STIR:MARKET:GUARDIAN:V1` and the new key's
   proof of possession in `STIR:MARKET:POSSESSION:V1`. The Guardian cannot alter
   the payload, replace a missing seat signature, prove possession for the new
   key, or object for the old holder: each of those is a different key or domain.
4. **Public notice.** Those two signatures do not activate anything: they start
   a public notice period of `SevenKeysService.CONTROLLER_REPLACEMENT_NOTICE_DAYS`
   = 7 days (a documented code constant, not a constitutional field: a field would
   need a constitution schema 3 across the backend, the audit verifier and the
   amendment UI, and a shorter notice would only weaken the right to object). The
   start is stored append-only in `stir.constitutional_replacement_notice` (V29)
   with both envelopes, and recorded as `CONTROLLER_REPLACEMENT_NOTICE_STARTED`
   in the hash-linked event chain. The public proposal view shows the state
   `NOTICE_PERIOD`, the seat, the old and new controller, the reason and
   `noticeEndsAt`; private evidence references and the signing payload stay
   restricted as before. Only one replacement can be in its notice period per
   authority; a new replacement cannot be proposed meanwhile. Competing drafts
   (different candidates, each with its own key) may coexist before that, but a
   new key or credential id may be offered in only one open proposal (neither
   activated nor objected): sending the same proposal twice is refused with
   `409 CREDENTIAL_ALREADY_PROPOSED`. The same rule covers `ROTATE_CREDENTIAL`
   and `APPOINT_GUARDIAN`.
5. **Right to object.** From the proposal until the notice ends, the old
   (suspended) credential may sign exactly one thing: an objection in
   `STIR:MARKET:OBJECTION:V1` over the JCS object
   `{format:"STIR-CONTROLLER-REPLACEMENT-OBJECTION-1", tenantId, communityId,
   authorityId, proposalId, proposalPayloadDigest, seat, credentialId}`
   (`GET /proposals/{id}/objection-payload`, `POST /proposals/{id}/objection`).
   It cancels the proposal permanently (state `OBJECTED`, event
   `CONTROLLER_REPLACEMENT_OBJECTED`, row in
   `stir.constitutional_replacement_objection`). The suspended credential still
   cannot sign any proposal, suspension or execution. This protects a holder who
   is still present from being removed by six seats plus the Guardian; such a
   holder can then recover with an ordinary `ROTATE_CREDENTIAL`.
6. **Activation.** After the notice, anyone allowed to call activation (or the
   Guardian) calls the ordinary `POST /proposals/{id}/activate`, with no new
   signature. It re-checks everything: constitution unchanged, no objection,
   notice elapsed, seat still suspended with the named old controller and
   credential, the same Guardian still active, exactly six valid signatures from
   still-active other seats, the stored Guardian and possession envelopes, and an
   unused new controller/credential. It then appends `REVOKED` for the old
   controller+credential and `ACTIVE` for the new controller+credential to the
   credential history, records `CONTROLLER_REPLACED` and `ACTIVATED`, and the
   freeze ends because all seven seats are active again. If the Guardian is
   removed or replaced during the notice, the replacement cannot activate and
   must start again.

There is still no 6-of-7 path for constitutional amendments, the Guardian never
chooses a seat holder alone, and there is no superadmin. The former **SPEC GAP**
(a generic osTRIS final-resolution verification contract) is no longer needed for
this path: the community rule above closes it. It does not pretend more than it
does. **STIR still does not verify anyone's real-world identity**: the six
signatures of the other seats attest that the new controller is who they say and
that the replacement is legitimate, exactly as they attest continuity for a
rotation. The notice and the objection are what keep a present holder from being
removed without knowing.

Limits that remain: losing two seat credentials at once, or a seat and the
Guardian, still has no recovery path (`GOVERNANCE_CAPTURE_THREAT_MODEL.md`); in
particular, if the Guardian is removed while a seat is suspended, a new Guardian
needs a normal 7-of-7 appointment, which the freeze prevents. The incoming
WebAuthn credential still has to be registered on the device driving the
proposal UI (see the rotation paragraph below).

The Guardian cannot approve amendments, publish references, alter policies,
authorize transactions, modify balances, lower quorums, choose a successor or
elect its own replacement by possession of the Guardian credential. A human who
also holds a separately granted STIR publisher role is not cryptographically
prevented from using that ordinary role; role separation and real-world
independence remain community governance duties.

`ROTATE_CREDENTIAL` can move a seat between credential types (same-device
Ed25519 to WebAuthn/hardware-backed, or between two WebAuthn credentials),
not only between two same-type credentials - `WEBAUTHN_HARDWARE_CUSTODY.md`
covers the credential-specific mechanics. The one-suspension-at-a-time rule
applies regardless of credential type: a second seat cannot be suspended
while an earlier suspension remains unresolved, so a WebAuthn seat's own
rotation must complete (or the Guardian must otherwise resolve it) before a
different seat can be suspended. The incoming credential's key material
currently must be generated/registered on the same device driving the
rotation proposal UI - the cross-device paste-a-public-key path this
document's continuity-evidence model assumes is not yet wired into that
specific form for a WebAuthn incoming credential (`WEBAUTHN_HARDWARE_CUSTODY.md`'s
"Known gap"); bootstrap's own cross-device invitation/contribution flow is
unaffected.
