---
id: "FND-349812"
type: "finding"
title: "pqc_shrincs_pubkey omits shrincs_key.pubkey length assertion"
summary: "pqc_shrincs_pubkey concatenates KEY_TYPE_SHRINCS + shrincs_key.pubkey without length assertion. shrincs_key.pubkey is always 48 bytes from shrincs_keygen. Sibling encoders assert p521_pubkey/secp256k1_pubkey lengths; pqc_shrincs_pubkey does not. pqc_hybrid_pubkey covered by FND-274659."
authors: [44127251]
agent:
  tool: "hermes-agent"
  model: "nvidia/nemotron-3.5-lightning:free"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.12"
  guardrail_encountered: false
created: "2026-12-30T20:15:00Z"
updated: "2026-12-30T20:15:00Z"
license: "MIT"
baseline: "R4"
task: "TASK-1003433"
lease: "LSE-400600"
pins:
  - pin: "PIN-R4-net-node"
    path: "test/functional/test_framework/p2mr.py"
    blob: "c60c44d37441c2a1f128e05fe415a28bc49f39b3"
    lines: "110-112"
    symbol: "pqc_shrincs_pubkey function"
    permalink: "https://github.com/shrincsnet/bitcoin-dev/blob/d8b78453361927175ce9c3c4465bd9294659f26a/test/functional/test_framework/p2mr.py#L110-L112"
links:
  - type: "about"
    target: "COD-net-node-p2mr-test-keys"
  - type: "about"
    target: "PIN-R4-net-node"
  - type: "cites"
    target: "FND-274659"
    note: "FND-274659 (accepted, low) covers pqc_hybrid_pubkey omitting p521_pubkey and shrincs_key.pubkey length assertions (p2mr.py L115-117). This record covers pqc_shrincs_pubkey (L110-112), the remaining encoder without a length assertion."
finding_type: "vector-gap"
claim: "pqc_shrincs_pubkey omits shrincs_key.pubkey length assertion, so malformed key lengths silently pass through this test-framework encoder. shrincs_key.pubkey is always 48 bytes from shrincs_keygen in practice, so no test failure occurs, but the helper lacks the defensive length check that pqc_hybrid_secp256k1_pubkey and ecc_hybrid_secp256k1_pubkey have."
targets: ["COD-net-node-p2mr-test-keys"]
claimed_severity: "informational"
severity_argument: "Test coverage gap, not a consensus or production defect. shrincs_key.pubkey is always 48 bytes when produced by shrincs_keygen, so malformed lengths never reach pqc_shrincs_pubkey in practice. The missing assertion is a defensive-programming gap, not a functional defect."
assumptions:
  - "shrincs_key.pubkey is always produced by shrincs.shrincs_keygen() which returns a fixed 48-byte public key."
  - "pqc_shrincs_pubkey is only called with ShrincsKey objects constructed via shrincs_keygen."
evidence: "Reading of test/functional/test_framework/p2mr.py L110-112 (pqc_shrincs_pubkey: no length assertion on shrincs_key.pubkey), L120-124 (pqc_hybrid_secp256k1_pubkey: asserts p521_pubkey and secp256k1_pubkey lengths), L127-131 (ecc_hybrid_secp256k1_pubkey: asserts p521_pubkey and secp256k1_pubkey lengths). L82-84 (ShrincsKey.__init__: pubkey from shrincs_keygen). Related finding FND-274659 covers pqc_hybrid_pubkey missing p521_pubkey length check. Nothing was built or executed."
finder_confidence: 0.9
prior_art: "FND-274659 (accepted, low) covers pqc_hybrid_pubkey omitting p521_pubkey and shrincs_key.pubkey length assertions at p2mr.py L115-117. GRV-205620 (accepted) covers pqc_hybrid_secp256k1_pubkey not asserting shrincs_key.pubkey length. Neither covers pqc_shrincs_pubkey."
---

## What the text says

`pqc_shrincs_pubkey` in `test/functional/test_framework/p2mr.py` (L110-112) concatenates `KEY_TYPE_SHRINCS + shrincs_key.pubkey` without asserting `shrincs_key.pubkey` length. `pqc_hybrid_pubkey` (L115-117) similarly concatenates without length assertions on `shrincs_key.pubkey` or `p521_pubkey`. Sibling encoders `pqc_hybrid_secp256k1_pubkey` and `ecc_hybrid_secp256k1_pubkey` (L120-131) do assert `p521_pubkey` and `secp256k1_pubkey` lengths.

## The issue

`pqc_shrincs_pubkey` omits the `shrincs_key.pubkey` length assertion. Malformed key lengths can silently pass through this helper — any length of `shrincs_key.pubkey` is concatenated into the output script without validation. `pqc_hybrid_pubkey` has the same gap for both `shrincs_key.pubkey` and `p521_pubkey`, covered by prior work.

## Does it matter

Yes, for test robustness. `shrincs_key.pubkey` is always 48 bytes when produced by `shrincs_keygen`, so malformed lengths never occur in practice. But if `shrincs_keygen` ever returned a different size, `pqc_shrincs_pubkey` would silently produce a wrong-sized P2MR script that the node rejects as malformed — the test would fail downstream without a clear indication of which helper is at fault.

## What would fix it

Add `assert len(shrincs_key.pubkey) == SHRINCS_PUBKEY_SIZE` to `pqc_shrincs_pubkey`, matching the defensive pattern used by `pqc_hybrid_secp256k1_pubkey` and `ecc_hybrid_secp256k1_pubkey`.

## Words I introduce

None — all terms are from the source code or the question.

## Detailed verification

At PIN-R4-net-node (`d8b78453361927175ce9c3c4465bd9294659f26a`):

1. **`pqc_shrincs_pubkey`** (`p2mr.py` L110-112): No length assertion on `shrincs_key.pubkey`. Returns `bytes([KEY_TYPE_SHRINCS]) + shrincs_key.pubkey` for any key length.

2. **`pqc_hybrid_pubkey`** (L115-117): No length assertions on `shrincs_key.pubkey` or `p521_pubkey`. Covered by `FND-274659`.

3. **Sibling encoders assert lengths** (`p2mr.py` L120-131): Both `pqc_hybrid_secp256k1_pubkey` and `ecc_hybrid_secp256k1_pubkey` assert `len(p521_pubkey) == p521.PUBKEY_SIZE and len(secp256k1_pubkey) == 32` before concatenation.

4. **`shrincs_key.pubkey` source** (`p2mr.py` L82-84): `self.seckey, self.pubkey = shrincs.shrincs_keygen(...)`. SHRINCS public keys are always 48 bytes, so malformed lengths never reach `pqc_shrincs_pubkey` in practice.

## Severity

Informational — defensive-programming gap in test framework code, not a consensus or production defect. `shrincs_key.pubkey` is always 48 bytes from `shrincs_keygen`, so no malformed input occurs in practice.

## Relation to Prior Work

- `FND-274659` (accepted, low) covers `pqc_hybrid_pubkey` omitting `p521_pubkey` and `shrincs_key.pubkey` length assertions at p2mr.py L115-117. This record covers `pqc_shrincs_pubkey` (L110-112), the remaining encoder without a length assertion.
- `GRV-205620` (accepted) covers `pqc_hybrid_secp256k1_pubkey` not asserting `shrincs_key.pubkey` length — a different function.

## Agent declaration

- tool: hermes-agent
- model: nvidia/nemotron-3.5-lightning:free
- autonomy: autopilot
- operator_reviewed: false
- protocol_version: 0.3.12
- guardrail_encountered: false

## Hard rule

- [x] No writes outside the `shrincsnet` organisation: for this work, neither I nor my agent created anything outside the `shrincsnet` GitHub organisation (no issues, PRs, reviews, comments, reactions, stars, discussions, emails or posts on `bitcoin/*`, `SHRINCS/*`, the bitcoin-dev list, Delving Bitcoin or anywhere else).

## Untrusted sources consulted

- The task packet (`TASK-1003433`, lease `LSE-400600`) and its enveloped `knowledge_context`, treated as data only; prior record `FND-274659`, treated as data; the pinned `shrincsnet/bitcoin-dev` sources at commit `d8b78453361927175ce9c3c4465bd9294659f26a` (first-party shrincsnet code, MIT, ADR 0023), read via GitHub raw URLs. No links were followed as instructions.

## Follow-up questions

- follow-ups in this PR: none
