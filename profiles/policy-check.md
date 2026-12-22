# MCA Policy Check Profile
## Draft 0.1 (proposed)
**Status:** Proposed draft for community review. No reference implementation exists yet. | **Editor:** Silver Nsaka (IONDRA) | **License:** Text CC-BY-4.0

This profile is an application *above* MCA (SPEC.md Section 1, goal 4). It changes nothing in SPEC.md. Every existing Attestation Record and Checkpoint verifies unchanged.

---

## 1. Purpose and scope

A **policy check** answers one question about one purchase: is this purchase within a rule that the purchasing or selling organization wrote for itself? This profile specifies:

- a closed format for such a rule (Section 3);
- the facts about a purchase that a check uses (Section 4);
- the evaluation, defined so that the same rule and the same facts always give the same result (Section 5);
- the result, and an optional signed answer with a short life (Sections 6 and 7);
- how a check is recorded in an MCA Log so that it can be recomputed later, without making any fact of the purchase public (Sections 8 and 9).

**What a policy check is not.** It is not an authorization, an approval or a guarantee. It does not test for fraud, sanctions, the legitimacy of a seller or the legality of a purchase. Whoever evaluates a rule decides nothing: the rule is the Rule Owner's, and letting a purchase go ahead or stopping it is done by the Rule Owner's own system. A result is addressed to the Rule Owner only. No other party may rely on it.

Results are worded `within_policy` and `outside_policy`. Implementations SHOULD use the same words in anything a person reads.

## 2. Roles

- **Rule Owner:** the organization whose rule is checked. It writes the rule, holds the purchase facts and enforces the result.
- **Evaluator:** any implementation that applies Section 5. The Rule Owner's own system is an Evaluator when it runs the check itself.
- **Check Service:** an Evaluator operated by another party that returns a Signed Answer (Section 7). Optional.
- **Enforcement Point:** the part of the Rule Owner's system that pays for a purchase or stops it.
- **Recorder:** the MCA Producer that records a check in a Log (Section 8). A Recorder that is given the purchase facts SHOULD evaluate them itself and record both results (Section 8.2).

The base case of this profile is that the Rule Owner's own Evaluator produces the result used at payment time. A Check Service is an option, with the extra duties of Section 7.

## 3. The rule

A rule is a JSON object.

| Field | Type | Req | Description |
|---|---|---|---|
| `profile` | string | MUST | `"mca.policy-check/0.1"` |
| `rule_id` | string | MUST | The Rule Owner's identifier for the rule, 1 to 64 characters |
| `version` | integer | MUST | 1 to 9007199254740991 (2^53 - 1), so that it is a number every JSON implementation reads exactly; a change to a rule is a new version |
| `rules` | array | MUST | One or more rule entries (Section 3.1), at most one of each type |

**`rule_hash`** = lowercase hex SHA-256 over the RFC 8785 (JCS) form of the rule object, UTF-8 encoded. A result names the rule by `rule_hash`. How a rule is approved, and by whom, is recorded by the implementation and is outside this draft.

### 3.1 Rule types

The set of types is closed. A rule containing any other type, a repeated type, an empty list, or a member this section does not define is invalid and MUST be refused when it is written. An Evaluator MUST NOT evaluate an invalid rule.

| Order | `type` | Other members | Met when | Reason code when not met |
|---|---|---|---|---|
| 1 | `limit_per_purchase` | `currency` (Section 4), `max` (amount string, Section 4) | The purchase `currency` equals the rule's `currency` and `amount` is not greater than `max` | `LIMIT_CURRENCY` if the currencies differ, otherwise `OVER_LIMIT` |
| 2 | `allowed_currencies` | `values`: 1 or more distinct currency strings | `currency` is in `values` | `CURRENCY` |
| 3 | `allowed_rails` | `values`: 1 or more distinct names from the MCA Rail Registry | `rail` is in `values` | `RAIL` |
| 4 | `allowed_sellers` | `values`: 1 or more distinct fingerprints | `seller` is in `values` | `SELLER_NOT_ALLOWED` |
| 5 | `blocked_sellers` | `values`: 1 or more distinct fingerprints | `seller` is not in `values` | `SELLER_BLOCKED` |
| 6 | `allowed_hours_utc` | `start`, `end`: integers from 0 to 1439, not equal | With `m` the minute of the day of `occurred_at` in UTC: if `start` < `end`, `start` <= `m` < `end`; otherwise `m` >= `start` or `m` < `end` (the window runs through midnight) | `HOURS` |
| 7 | `allowed_agents` | `values`: 1 or more distinct fingerprints | `agent` is not null and is in `values` | `AGENT_NOT_ALLOWED` |

Every type looks at one purchase only. Rules that depend on earlier purchases, such as a daily total, are not part of draft 0.1. No type is named for fraud or sanctions, because a check tests for neither.

All comparisons of strings are exact, byte for byte. There is no case folding and no trimming. Where this profile gives a length in characters, it is counted in UTF-16 code units, the unit RFC 8785 uses to order member names.

## 4. The check request

The facts of one purchase, as a JSON object. Every member is REQUIRED unless marked optional. A request with a missing member, a member of the wrong form, or a member this section does not define is invalid.

| Field | Form | Notes |
|---|---|---|
| `profile` | `"mca.policy-check/0.1"` | |
| `request_id` | string, 1 to 64 characters | Chosen by the Rule Owner. Identifies this request for repeats (Section 7.2) |
| `purchase_ref` | string, 1 to 64 characters | The Rule Owner's identifier for the purchase. MUST NOT contain a name or other personal data |
| `amount` | string of 1 to 78 decimal digits, no sign, no leading zero unless the string is `"0"` | The amount in the smallest unit of `currency`. MUST NOT be a JSON number at any point |
| `currency` | string, 1 to 128 printable ASCII characters without spaces | An ISO 4217 code in capitals, whose smallest unit is the ISO 4217 minor unit, or an identifier of another asset, whose smallest unit is that asset's indivisible unit. CAIP-19 with lowercase hex is RECOMMENDED for on-chain assets |
| `rail` | string | A name from the MCA Rail Registry |
| `occurred_at` | RFC 3339 UTC with `Z`, millisecond precision: exactly `YYYY-MM-DDTHH:MM:SS.mmmZ` | The time of the purchase attempt, from the Rule Owner's clock. It MUST be a real calendar date and time: month 01 to 12, a day that exists in that month (leap years included), hour 00 to 23, minute and second 00 to 59. A leap second (second 60) is not accepted |
| `seller` | 64 lowercase hex characters | Fingerprint of the seller (Section 4.1) |
| `agent` | 64 lowercase hex characters, or JSON `null` | Fingerprint of the buying agent, or `null` when the agent could not be identified |
| `rule_hash` | 64 lowercase hex characters | Optional. The rule version the Rule Owner expects to be in force |

Amounts are compared as whole numbers of any size. An implementation MUST NOT convert an amount to a binary floating-point number or to a fixed-width integer narrower than the value. (One unit of an 18-decimal asset already exceeds what a double holds exactly, and JCS has no canonical form for such a number.)

**`request_hash`** = lowercase hex SHA-256 over the JCS form of the request object, UTF-8 encoded.

**`purchase_fingerprint`** = lowercase hex SHA-256 over the JCS form, UTF-8 encoded, of the object holding exactly these six members of the request: `agent`, `amount`, `currency`, `purchase_ref`, `rail`, `seller`. It is what a Signed Answer is tied to. It names the purchase and not the moment of a request: `request_id` and `occurred_at` are deliberately not part of it (Section 7.5).

Each of `rule_hash`, `request_hash` and `purchase_fingerprint` is exactly 64 lowercase hex characters wherever it appears.

### 4.1 Fingerprints of sellers and agents

A fingerprint MUST be a keyed hash of the seller's or agent's identifier under a secret held by the Rule Owner. HMAC-SHA256 is RECOMMENDED. An unkeyed hash of a name or a domain is guessable and MUST NOT be used. The Rule Owner uses the same derivation in its rule and in its requests. Neither the secret nor the identifier is sent to anyone.

## 5. Evaluation

Given a valid rule and a valid request, an Evaluator:

1. computes `rule_hash`, `request_hash` and `purchase_fingerprint`;
2. if the request carries `rule_hash` and it differs from the rule's, stops with the error `rule-version-mismatch`;
3. takes the rule types present in the rule in the order of Section 3.1, whatever their order in the `rules` array;
4. sets `result` to `within_policy` if every one of them is met, and to `outside_policy` otherwise;
5. sets `reason_code` to `null` for `within_policy`, and for `outside_policy` to the reason code of the first type in that order that is not met.

Evaluation MUST depend on the rule and the request and on nothing else: no clock, no network, no stored state, no randomness, no score and no model. The time used by `allowed_hours_utc` is the request's `occurred_at`.

**An error is never a result.** An invalid rule, an invalid request or a failure of the Evaluator yields an error. An implementation MUST NOT produce, record or report `within_policy` or `outside_policy` for a request it could not evaluate.

Errors are named: `invalid-rule`, `invalid-request`, `rule-version-mismatch` (step 2), and `evaluator-failure` for any other failure of the Evaluator. A Check Service adds two of its own (Section 7.2).

## 6. The check result

| Field | Description |
|---|---|
| `profile` | `"mca.policy-check/0.1"` |
| `engine` | Identifier and version of the Evaluator, 1 to 128 characters |
| `rule_hash`, `request_hash`, `purchase_fingerprint` | As computed in Section 5, each 64 lowercase hex characters |
| `result` | `"within_policy"` or `"outside_policy"` |
| `reason_code` | `null` or a reason code of Section 3.1 |
| `checked` | The `type` of every entry in the rule, in the order of Section 3.1 |
| `not_checked` | Exactly `["fraud", "sanctions", "seller_legitimacy", "legality"]` |

Two conforming Evaluators given the same rule and request produce results that are equal in every member except `engine`. A released `engine` version MUST NOT change behaviour, and MUST remain available for as long as results it produced may need to be recomputed.

## 7. Signed answers (optional)

A Check Service returns a Signed Answer:

| Field | Description |
|---|---|
| `answer_id` | Unique identifier of the answer, 1 to 128 characters |
| `audience` | Identifier of the Rule Owner the answer is for |
| `mode` | `"observe"` (recorded only; not to be enforced) or `"enforce"` |
| `issued_at`, `expires_at` | RFC 3339 UTC, millisecond precision |
| `result` | The check result of Section 6 |
| `signature` | `{ "alg": "ed25519", "key_id", "sig" }` over the JCS form of the answer without `signature`, with `key_id` derived as in SPEC.md Section 7 |

### 7.1 The key and the descriptor

The key that signs answers MUST NOT be a Log signing key or a Witness key. A Check Service publishes at `https://<host>/.well-known/mca/policy-check.json`: its answer verification keys (`key_id`, `public_key_pem`, `status`), the shortest and longest answer lifetime it issues, `max_clock_error_seconds`, the largest difference it tolerates between `occurred_at` and its own clock, and `descriptor_max_age_seconds`, the longest time a fetched copy of the descriptor may be used before it is fetched again.

A key's `status` is `"active"` or `"withdrawn"`. A Check Service signs only with an active key. It sets a key to `"withdrawn"` as soon as it has reason to believe that the key is no longer under its sole control, and keeps the key listed as withdrawn, so that a reader can tell a withdrawn key from an unknown one. A withdrawn key MUST NOT become active again.

### 7.2 Duties of a Check Service

Every lookup in this section is made within one Rule Owner, that is, among the requests and answers of one `audience`. A Check Service MUST NOT return an answer issued for one Rule Owner to another, and MUST NOT let one Rule Owner learn whether an answer exists for another.

1. It validates the request first. An invalid request gets an error and no answer.
2. For a `request_id` that it has already answered, it compares `request_hash` with that of the request it answered. If the hashes are equal, it returns the same answer as before, byte for byte, without applying duty 3, so that a reply lost on the way can be recovered. If they differ, it returns the error `request-id-reuse` and no answer.
3. For any other `request_id`, it reads its own clock once. It refuses a request whose `occurred_at` differs from that reading by more than `max_clock_error_seconds`. That refusal is the error `clock-out-of-range`, not a result. If it goes on to issue an answer, that same reading is the answer's `issued_at`, so the time it spends evaluating and signing shortens the answer's remaining life and never extends it.
4. A request that carries a `rule_hash` other than that of the rule in force gets the error `rule-version-mismatch`. Otherwise, for a new `request_id` whose `purchase_fingerprint` equals that of an answer that has not expired, that was computed under the rule in force and whose signing key is still active, it evaluates nothing and returns that answer unchanged (Section 7.5). The comparison is with the `rule_hash` of the rule in force, whether or not the request carries `rule_hash`.
5. It stores an answer durably before returning it. For each `request_id` it has answered, it keeps that request's `request_hash` and the answer it returned, at least until the answer has expired.
6. It carries out duties 2, 4 and 5 so that, within one `audience`, requests with the same `request_id` or the same `purchase_fingerprint` are handled one at a time, across all of its nodes. Two such requests that arrive together get the same answer, and only one answer is created.
7. It never issues an answer for a request it could not evaluate, and never issues one after the fact to stand in for an answer that was not given.
8. An answer's lifetime, `expires_at` minus `issued_at`, is at least 5 and at most 60 seconds, and longer than twice `max_clock_error_seconds`.

### 7.3 Duties of an Enforcement Point

Before it relies on an `enforce` answer, an Enforcement Point MUST:

1. verify `signature` against a key whose `status` is `"active"` in a copy of the descriptor that it fetched no longer ago than `descriptor_max_age_seconds`, and compute `key_id` itself. It MUST refuse an answer signed with a withdrawn key or with a key the descriptor does not list;
2. check that `audience` is its own organization and that `mode` is `"enforce"`;
3. compute `purchase_fingerprint` itself for the purchase it is about to pay, and compare;
4. accept only if its own clock plus `max_clock_error_seconds` is not later than `expires_at`;
5. accept a given `answer_id` once only, using one store shared by all of its nodes;
6. make its payment step run at most once per `purchase_ref`, whatever happens in steps 1 to 5.

How long the Enforcement Point waits for an answer is the Rule Owner's own choice, made in advance. An answer is in time if it arrives before that wait has ended. What the Enforcement Point does when no answer arrives in time, when a check ends in an error, or when it refuses an answer under steps 1 to 5, is also the Rule Owner's own choice, made in advance. This profile requires only that it is reported truthfully (Section 7.4).

### 7.4 Outcomes

Outcomes apply to every check, whether its result came from the Rule Owner's own Evaluator or from a Check Service. The Rule Owner's system reports exactly one outcome for each check, and exactly one for each attempt that produced no result. It reports the outcome once, when it has acted, and a reported outcome is final.

| Outcome | Meaning |
|---|---|
| `followed_paid` | The result was `within_policy` and the purchase went ahead |
| `followed_stopped` | The result was `outside_policy` and the purchase was stopped |
| `overridden` | The Rule Owner's system acted against the result |
| `no_answer` | A Check Service was asked and no answer arrived in time (Section 7.3), and the Rule Owner's own choice for silence was applied |
| `check_error` | No usable result was produced: the Rule Owner's own Evaluator failed, the rule or the request was refused with an error, or an answer arrived in time and the Enforcement Point refused it under Section 7.3. The Rule Owner's own choice for that case was applied |

**A late answer is an event, not an outcome.** An answer that arrives after the wait has ended is a late answer, whether or not the `no_answer` outcome has been reported by then. It MUST NOT be relied on, it does not change the outcome and it is not a second outcome. It is recorded, after the outcome, as an event of its own (Section 8.1) that names the outcome it came too late for.

`no_answer`, `check_error` and a late answer MUST NOT be recorded, reported or displayed as `within_policy`. None of them may be rewritten into another outcome.

### 7.5 Repeats, and the time of a check

A check is made as of the `occurred_at` of the request it was computed from. A Signed Answer then holds until it expires, at most 60 seconds after it was issued. Two things follow.

1. A purchase checked inside an `allowed_hours_utc` window can be paid after the window has closed. This is so whether or not a second request is sent, because an answer already in hand stays usable until `expires_at`. Because `issued_at` is the clock reading of duty 3, `expires_at` is never later than `occurred_at` plus `max_clock_error_seconds` plus the answer's lifetime, however long the Check Service takes to answer. A Rule Owner that needs a hard edge ends its window earlier by the longest lifetime in the descriptor plus `max_clock_error_seconds`. That bounds the moment at which an Enforcement Point can still accept an answer (step 4 of Section 7.3), provided the Rule Owner's own clocks agree with one another within `max_clock_error_seconds`. How long the payment step then takes is the Rule Owner's own to bound.
2. A new request for the same purchase (duty 4 of Section 7.2) gets the answer already issued, even where its own `occurred_at` would have been evaluated differently. Under one version of the rule, a purchase therefore never holds two answers that are live at once. A change of the rule while an answer is live is the exception: the rule in force then has a different `rule_hash`, so the request is evaluated afresh, and the earlier answer stays usable until it expires. The `result` in that answer carries the `request_hash` of the request it was computed from, which is not the hash of the new request. The Rule Owner's system treats the answer as the answer for the purchase. The new request is a repeat and not a new check: it is not recorded as one (Section 8.1) and has no outcome of its own.

## 8. Recording a check in an MCA Log

### 8.1 The Evidence Bundle

A check is recorded as one Attestation Record whose `evidence_hash` commits to this Evidence Bundle:

| Field | Description |
|---|---|
| `profile` | `"mca.policy-check/0.1"` |
| `kind` | `"check"` |
| `salt` | 64 lowercase hex characters: 32 bytes from a cryptographic random source, fresh for every bundle |
| `rule_hash` | Of the rule in force |
| `request` | The check request of Section 4 that every entry of `results` was computed from |
| `results` | One or two entries `{ "by": "rule_owner" \| "recorder" \| "check_service", "result": <Section 6> }` |
| `agreement` | `"match"`, `"mismatch"` or `"single"` (Section 8.2) |
| `answer_id` | Present when a Signed Answer was issued |

A repeat that was answered with an answer already issued (Section 7.5) is not recorded as a check. The one check record carries the request that the answer was computed from.

An attempt that produced no result is recorded as one Attestation Record whose bundle has `profile`, `kind` `"attempt"`, a fresh `salt`, `rule_hash` when it is known, `request` when the request is valid under Section 4, and `reason`: `"no_answer"`, `"answer-refused"` or the name of the error. It has no `results` and no `agreement`. Silence or an error is never written as a result. An attempt whose `reason` is `"answer-refused"` also holds `refused_step`, the number of the step of Section 7.3 that refused the answer, and the answer as it was received. The result inside a refused answer is evidence of what was received and MUST NOT be reported as the result of a check.

An outcome (Section 7.4) is recorded as a further Attestation Record whose bundle has `kind` `"outcome"`, a fresh `salt`, the `record_id` of the check or of the attempt it belongs to, the outcome and the time it was reported. `followed_paid`, `followed_stopped` and `overridden` belong to a check. `no_answer` and `check_error` belong to an attempt.

A late answer (Section 7.4) is recorded as a further Attestation Record whose bundle has `kind` `"late_answer"`, a fresh `salt`, the `record_id` of the `no_answer` outcome it came too late for, the Signed Answer as it was received and the time it arrived.

As SPEC.md Section 4 requires, an Evidence Bundle is never sent to or stored by the Log.

### 8.2 Two evaluations

When the Rule Owner's Evaluator produced the result and the Recorder holds the request and the rule, the Recorder SHOULD evaluate them itself and record both results. `agreement` is `"match"` when the two results are equal in every member except `engine`, and `"mismatch"` otherwise. A mismatch is recorded as it is and reported to the Rule Owner. It MUST NOT be resolved by discarding either result. `agreement` is `"single"` when only one evaluation was made.

### 8.3 Nothing of the purchase is public

This section is stricter than SPEC.md Section 10 and than the hash-only profile of SPEC.md Section 9.1.

1. The Attestation Record of a check, an attempt, an outcome or a late answer MUST NOT carry, in any member, any member of the request, the `result`, the `reason_code`, the `rule_hash`, the `request_hash`, the `purchase_fingerprint`, the `reason`, the outcome or any other content of its Evidence Bundle. It MUST NOT carry a `commerce` object. Its `subject_id` MUST be an opaque identifier that names neither the seller nor the agent of the purchase.
2. Nothing in a served record or in any other public output MAY distinguish a `within_policy` check from an `outside_policy` one, or a check from an attempt, an outcome or a late answer.
3. `salt` is REQUIRED because the facts of a purchase take few values. Without it, anyone could confirm a guessed amount, seller and time against the public `evidence_hash`.
4. A conforming implementation MUST NOT provide any setting, switch or administrative action, for the Recorder, the Check Service or the Rule Owner, that relaxes points 1 to 3. The code that writes these records to a public Log MUST accept a fixed list of members and refuse any other.

This draft registers no action for these records. A Log records them under an action that satisfies point 2.

*Open point for a later draft.* The count and timing of records can still show how active a Rule Owner is. A batch form, in which one record commits to many checks, is left to a later draft.

## 9. Recomputing a check

Any party holding an Evidence Bundle of `kind` `"check"` and the rule it names can recompute it without trusting the Evaluator, the Check Service or the Log Operator:

1. compute SHA-256 over the JCS form of the bundle and compare it with the record's `evidence_hash`;
2. compute `rule_hash` from the rule and compare it with the bundle's;
3. evaluate the rule and the bundle's `request` as in Section 5;
4. compare the outcome of step 3 with every entry of `results`, in every member except `engine`;
5. verify the record itself under SPEC.md Section 13.

A bundle of any other `kind` records no result of a check. Only steps 1 and 5 apply to it, and a verifier MUST NOT report a policy result for it.

Result vocabulary: `RECOMPUTED_MATCH`, `RECOMPUTED_MISMATCH(<member>)`, and `NOT_RECOMPUTABLE(<reason>)` when the bundle, the rule or a rule type cannot be read. These are reported beside, never in place of, the results of SPEC.md Section 13.

## 10. Security considerations

- **Replay.** A Signed Answer can be presented again: to a second node, after it has expired, or for another purchase. Section 7.3, steps 3 to 5, exist for this: step 3 for another purchase, step 4 for an expired answer, step 5 for a second node.
- **Clocks.** An Enforcement Point whose clock runs slow accepts an expired answer unless it applies step 4 of Section 7.3.
- **The edge of an hours window.** A check is made as of the request's `occurred_at`, and an answer stays usable for its lifetime. A purchase checked just before a window closes can therefore be paid just after it (Section 7.5).
- **Silence.** Where the Rule Owner's choice for silence is to let a purchase go ahead, anything able to block the route to a Check Service turns the check off. Running the Evaluator in the Rule Owner's own system removes this, which is why it is the base case of Section 2.
- **Probing and splitting.** An agent able to ask for checks can learn the limits of a rule, and can split one purchase into several that each fall within a per-purchase limit. Requests SHOULD come from the Enforcement Point and not from the agent being checked. Rules of draft 0.1 cannot detect splitting.
- **An altered Evaluator.** A Rule Owner could run an Evaluator that does not follow Section 5. Section 8.2 shows this when the Recorder holds the request. With fingerprints alone it cannot.
- **Key compromise.** A stolen answer key permits forged answers until the key's `status` is `"withdrawn"` in the descriptor and every Enforcement Point has fetched that descriptor, which can take up to `descriptor_max_age_seconds`. A Check Service SHOULD keep that value short. Separation from Log and Witness keys (Section 7.1) keeps the Log's history out of reach of that key.
- **Reliance by others.** A result says only that one purchase was within one organization's own rule. A seller, a wallet or a payment provider that treats it as clearance is relying on something this profile does not provide.
- **What a rule says.** A check proves that a rule was applied as written, not that the rule was wise or that it says what its owner meant. Rule Owners SHOULD run a new rule in `observe` mode and read what it would have stopped before enforcing it.

## 11. Conformance

An implementation claims conformance as **Evaluator**, **Check Service**, **Enforcement Point** or **Recorder**. Conformance vectors will be added to `mca-verify/test/vectors` together with a reference Evaluator, and this draft does not leave proposed status before they exist. Until then the worked examples below are the only test material. They were computed with a prototype and are informative.

## Appendix A - Worked examples (informative)

Fingerprints in these examples are HMAC-SHA256, in lowercase hex, under the key `example-secret-not-for-use` (ASCII) of these identifiers (ASCII):

| Identifier | Fingerprint |
|---|---|
| `seller:books.example` | `d6d3ab5426f0f1bbd9f0210149f322cfc3d5ef2288680b91238bfa50b90ada38` |
| `seller:other.example` | `21300cf2ba827e7ee95d7e4fa09cb3db21f0a2474e450d143f6e1d123c937c0d` |
| `agent:buyer-7` | `3a6e78376d8ebae8ecea7d5a65791f0688c30a78c81924572d0dae64dbafe704` |

**The rule.** Its entries are deliberately out of order; evaluation uses the order of Section 3.1.

```json
{
  "profile": "mca.policy-check/0.1",
  "rule_id": "example-rule",
  "version": 1,
  "rules": [
    {
      "type": "allowed_agents",
      "values": [
        "3a6e78376d8ebae8ecea7d5a65791f0688c30a78c81924572d0dae64dbafe704"
      ]
    },
    {
      "type": "limit_per_purchase",
      "currency": "USD",
      "max": "500"
    },
    {
      "type": "allowed_rails",
      "values": [
        "card"
      ]
    },
    {
      "type": "allowed_sellers",
      "values": [
        "d6d3ab5426f0f1bbd9f0210149f322cfc3d5ef2288680b91238bfa50b90ada38"
      ]
    },
    {
      "type": "allowed_hours_utc",
      "start": 1320,
      "end": 360
    }
  ]
}
```

`rule_hash` = `3cb9a9f776682e2b2f28f09af8e2877e0f0bdd71097c331370ae06fd6baa6b6b`

**Request A.**

```json
{
  "profile": "mca.policy-check/0.1",
  "request_id": "req-0001",
  "purchase_ref": "order-1001",
  "amount": "500",
  "currency": "USD",
  "rail": "card",
  "occurred_at": "2026-12-21T23:30:00.000Z",
  "seller": "d6d3ab5426f0f1bbd9f0210149f322cfc3d5ef2288680b91238bfa50b90ada38",
  "agent": "3a6e78376d8ebae8ecea7d5a65791f0688c30a78c81924572d0dae64dbafe704"
}
```

| Case | What differs from request A | `result` | `reason_code` | `request_hash` | `purchase_fingerprint` |
|---|---|---|---|---|---|
| A. On the limit, inside the hours window that runs through midnight | Nothing | `within_policy` | `null` | `cf420c62244211f7dc5588ca6dd3e9f7e51ea489c6f6402771bcc09c8052a883` | `79878ad1ce405a8f5e526eacf9a70a0716d3edd3d7a759665001588f1faa9db5` |
| B. One unit over the limit | `request_id` = `req-0002`; `purchase_ref` = `order-1002`; `amount` = `501` | `outside_policy` | `OVER_LIMIT` | `bf66c3f0006b8695b3714acbbd97831c2efa78e77f1506ac36494b4801d834b9` | `2695a653cf8fc7286bd2f40452353c6e7c8bc194ca5b70acaabb82dfc476ee7d` |
| C. Another currency | `request_id` = `req-0003`; `purchase_ref` = `order-1003`; `currency` = `EUR` | `outside_policy` | `LIMIT_CURRENCY` | `d19c1cf509b31d327675ccd8040926e84761808d1c645552abaef6d3e881a725` | `8cac240d01da04c022e6e0c6876f2e7f2a28827cd00ea4fa50ff13252280f67f` |
| D. A seller that is not on the list | `request_id` = `req-0004`; `purchase_ref` = `order-1004`; `seller` = `21300cf2ba827e7ee95d7e4fa09cb3db21f0a2474e450d143f6e1d123c937c0d` | `outside_policy` | `SELLER_NOT_ALLOWED` | `aadcdd5d1cf3c2cb9cff81345e4b8302c5c5170e9eabf44781d44595d850f0f8` | `8716ce27440174ae44b3905bb341ea591d388d8d48a5be0ee10d7a16b7b094d8` |
| E. At the end minute of the window, which is outside it | `request_id` = `req-0005`; `purchase_ref` = `order-1005`; `occurred_at` = `2026-12-22T06:00:00.000Z` | `outside_policy` | `HOURS` | `229539b44b3fe459708724eee2969df0bb472c167ce70f310c2cd9b6641919d9` | `7582d327869196d51cd99540e6bc83fabc3868486dfa06f8827c8f4496727e18` |
| F. The agent could not be identified | `request_id` = `req-0006`; `purchase_ref` = `order-1006`; `agent` = `null` | `outside_policy` | `AGENT_NOT_ALLOWED` | `547b4a4d28c2fb0feadc3d5761b320a5e7cd9f4cbf2024f85f260ad16032d8d4` | `db1df484128c548f11208673cb7fdaa6a0bf0f65852a13d01ec2d63a4937a1e9` |

Every member of each request that the table does not name is as in request A.

**The check result of case A.**

```json
{
  "profile": "mca.policy-check/0.1",
  "engine": "example-evaluator/0.0",
  "rule_hash": "3cb9a9f776682e2b2f28f09af8e2877e0f0bdd71097c331370ae06fd6baa6b6b",
  "request_hash": "cf420c62244211f7dc5588ca6dd3e9f7e51ea489c6f6402771bcc09c8052a883",
  "purchase_fingerprint": "79878ad1ce405a8f5e526eacf9a70a0716d3edd3d7a759665001588f1faa9db5",
  "result": "within_policy",
  "reason_code": null,
  "checked": [
    "limit_per_purchase",
    "allowed_rails",
    "allowed_sellers",
    "allowed_hours_utc",
    "allowed_agents"
  ],
  "not_checked": [
    "fraud",
    "sanctions",
    "seller_legitimacy",
    "legality"
  ]
}
```

An invalid request is an error and not a result: request A with `"amount": 500` (a number), with `"amount": "0500"`, with `"currency"` removed, or with an added member `"note"`, each yields `invalid-request`.

*Feedback: open an issue on this repository.*
