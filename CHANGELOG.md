# Changelog

## Policy Check Profile 0.1-draft.3 (proposed): three clarifications

Three points that the first implementation of Sections 3 to 5 showed the text had left open. No hash, rule type, reason code, evaluation step or example value changes.

- Section 3: a rule's `version` is at most 9007199254740991 (2^53 - 1). Draft.2 set no upper bound, and a larger number is not read exactly by every JSON implementation, so two Evaluators could hash the same rule differently
- Section 3.1: a length given in characters is counted in UTF-16 code units
- Section 4: `occurred_at` must be a real calendar date and time in the one form `YYYY-MM-DDTHH:MM:SS.mmmZ`. Draft.2 said "RFC 3339" without saying that an impossible date, such as month 13, makes the request invalid. A leap second is not accepted

## Policy Check Profile 0.1-draft.2 (proposed): corrections from review

Corrections to `profiles/policy-check.md` after review of draft.1. No hash, rule type, reason code, evaluation step or example value changes, and SPEC.md is untouched. Draft.1 had no implementation.

- Section 4: `request_hash` and `purchase_fingerprint` are stated to be 64 lowercase hex characters, as `rule_hash` already was. `purchase_fingerprint` is stated to leave out `request_id` and `occurred_at` on purpose
- Section 5: errors are named (`invalid-rule`, `invalid-request`, `rule-version-mismatch`, `evaluator-failure`)
- Section 7.1: a key's `status` is `"active"` or `"withdrawn"`; the descriptor gains `descriptor_max_age_seconds`
- Section 7.2: every lookup is within one Rule Owner. An identical retry gets its earlier answer before the clock test is applied, where draft.1 could refuse it for age. A `request_id` reused for a different request is the error `request-id-reuse`. The clock refusal is named `clock-out-of-range`. The clock reading of that test is the answer's `issued_at`, so a slow service cannot extend an answer's life. A repeat is compared with the rule in force whether or not the request carries `rule_hash`. Requests for the same purchase are handled one at a time across nodes
- Section 7.3: an Enforcement Point refuses an answer signed with a withdrawn or unlisted key, and uses a descriptor no older than `descriptor_max_age_seconds`
- Section 7.4: **changed from draft.1.** `late_answer` is no longer an outcome. An outcome is reported once and is final, and a late answer is recorded as an event of its own. A new outcome, `check_error`, covers a check that produced no usable result: an error, or an answer the Enforcement Point refused. An answer is late once the Rule Owner's own wait has ended, whether or not the outcome has been reported
- Section 7.5 (new): a check is made as of the request's `occurred_at` and an answer holds for its lifetime, so a purchase checked just before an hours window closes can be paid just after it. A repeat for the same purchase gets the answer already issued and is not a new check
- Section 8.1: a check record carries the request its results were computed from. Two bundle kinds are added, `"attempt"` (no usable result was produced, with the reason) and `"late_answer"`. Section 8.3 covers them
- Section 9: only a bundle of kind `"check"` has a result to recompute
- Section 10: the time a withdrawn key stays usable, and the edge of an hours window
- Appendix A: the fingerprint of each identifier and the full inputs of cases B to F are given. Draft.1 gave them for case A only, so the other five rows could not be reproduced from the text

## Policy Check Profile 0.1-draft.1 (proposed)

A new document, `profiles/policy-check.md`. It is an application above MCA and changes nothing in SPEC.md: every existing AR and Checkpoint verifies unchanged, and nothing is added to the action or rail registries.

- a closed rule format of seven rule types, each looking at one purchase: limit per purchase, allowed currencies, allowed rails, allowed sellers, blocked sellers, allowed hours (UTC), allowed agents
- the check request, with amounts as strings of digits and sellers and agents as keyed fingerprints; `request_hash` and `purchase_fingerprint`
- evaluation that depends on the rule and the request only; an error is never a result
- the check result (`within_policy` / `outside_policy`, a reason code, what was checked and the fixed list of what was not)
- optional Signed Answers from a Check Service, with the duties of the service and of the Enforcement Point, and five outcomes including `no_answer` and `late_answer`
- recording in an MCA Log through a salted Evidence Bundle; no fact of a purchase, no result and no outcome in any public record, with no setting that relaxes this
- a recomputation procedure and its result vocabulary
- worked examples (informative). No reference implementation and no conformance vectors yet; the draft stays proposed until both exist

## v0.2-draft.2 (proposed): corrections to the checkpoint chain link text

Corrections from review of v0.2-draft.1. One rule of draft.1 is relaxed (the second item below); the rest are corrections of wording and of two passages that contradicted each other.

- §6.1: the Log Descriptor's `mca_version` may be `"0.2"`; draft.1 said so in one row and required `"0.1"` in another
- §6.3: **changed from draft.1.** Draft.1 applied the I-JSON and integer-only constraints, and the advice to reject, to every Checkpoint. Draft.2 applies them to `"0.2"` Checkpoints only. A `"0.1"` Checkpoint, for example one with a fractional number in `notes`, therefore verifies as it did under v0.1 and is no longer one a verifier SHOULD reject
- §6.3: a legacy link made over an empty `witnesses` array is tested in that form as well as with no `witnesses` member
- §6.3, §13: a match after setting entries aside shows what the link covers, not when the entries were merged; a verifier may bound the test and must then report a mismatch as found after an incomplete search
- Appendix B: generated vectors are checked in; `npm test` no longer regenerates them

## v0.2-draft.1 (proposed, not published): the checkpoint chain link

Closes issue #2. In v0.1, `prev_checkpoint_hash` covered the whole previous Checkpoint, including its `witnesses`, which change after the Checkpoint is emitted. Observed on the reference Log on 2026-11-05 (`rh1-cp-10`, `rh1-cp-11`).

- §6.3 (new): Checkpoint body, body bytes and `checkpoint_hash`, defined once and used for the operator signature, witness cosignatures and the chain link
- §6, §6.3: a Checkpoint with `mca_version` `"0.2"` links by the previous Checkpoint's `checkpoint_hash`; the linking Checkpoint's version selects the form and a verifier accepts no other
- §6.3: an existing Log switches in place, one way, without a new `log_id`; earlier links and signatures are untouched
- §6.3: rules for legacy `"0.1"` links: witness entries are frozen once a `"0.1"` Checkpoint links to them; verifiers tolerate entries merged later and report `PREV_WITNESS_ADDED_AFTER_LINK:<witness_id>`
- §6.1: `checkpoint_link` in the Log Descriptor; §6.2: the witness endpoint refuses a merge that would break a `"0.1"` link
- §8: a Witness records and compares `checkpoint_hash`; a copy that differs only in `witnesses` is not a split view
- §11, §13: a verifier refuses a Checkpoint version it does not implement; new reporting vocabulary
- Appendix B: `v02/` vectors and production Checkpoints `rh1-cp-9..15`

Every v0.1 Checkpoint and AR verifies unchanged.

## v0.1.1 (addendum, 2026-11-04)

Documents the wire format the reference Log has run in production since 31 Aug 2026 (first attested machine payment, https://www.iondra.com/proof/0). No change to hashing, canonicalization, or signature semantics; 0.1 records and checkpoints verify unchanged.

- §3: served ARs MAY carry `record_hash`; verifiers exclude it and never trust it
- §6.1: Log Descriptor at `/.well-known/mca/log.json` (operator key, cadence/exposure window, leaf input, record profile, log generations, recognised witnesses, endpoint links)
- §6.2: served endpoints profile, including `records-lookup?payment_hash=` and the witness submission endpoint; `latest` is 404 until the first append
- §7: normative `key_id` derivation for Ed25519 (`"ed25519:" + first 16 hex of sha256(SPKI DER)`)
- §8: witness entry fields (`witness_id`, `key_id`, `alg`, `timestamp`, `sig`), Witness Descriptor at `/.well-known/mca/witness.json`, independence rule, split-view halt
- §9.1: hash-only profile (`amount` and `counterparty` MAY be omitted on a public Log); receipt-descriptor privacy rule
- §13: `WITNESSED:<id>` / `WITNESS_UNVERIFIED:<id>` vocabulary; inclusion proof served (object) form
- Appendix B: witness vectors and static production vectors

## v0.1-draft.1

Initial public draft:

- Attestation Record (AR) data model with subject model (machine / human / system)
- RFC 8785 (JCS) canonicalization and SHA-256 hash-chained append-only log
- RFC 6962 Section 2.1 Merkle-tree checkpoints
- Ed25519 public-log signatures with HMAC-SHA256 private deployment mode
- Witnessing and split-view detection via prev_checkpoint_hash gossip
- The Commerce Triple (request / payment receipt / delivered content hashes)
- Privacy requirements (hashes and bounded metadata only; never payload bodies)
- Verification procedures and result vocabulary (VALID / INVALID with UNWITNESSED, UNANCHORED, SEALED_HISTORY_PRESENT caveats)
- Conformance profiles (Producer, Log, Verifier, Witness) and vector suite
