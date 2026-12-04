# How to disprove CAIN-42's RSI claims

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**

This repository is an invitation to falsify. For each headline claim the line makes, it states the falsifier, the exact sealed bundle that tests it, and the command a skeptic should run. If a falsifier fires, the claim is wrong and should be withdrawn — not re-worded.

A claim that cannot name its falsifier is not a scientific claim.

## The eight claims

### 1. Inheritance beats starting over at equal budget
- **Claim:** a verified improvement, inherited by the next search, produces better results at the same total evaluation budget.
- **Falsifier:** a cold search at the same budget matching or beating the inherited search on a held-out family, in both salts.
- **Where:** `prs-pure-rsi-genesis-2026-11-29`, `synth-synthesized-operator-2026-11-29`, `synth2-inheritance-budget-2026-11-29`
- **Already published against it:** `xlt-cross-lineage-transfer-2026-11-30` (negative), SYNTH-2 (parity from a small budget), IOP-2 (plateau).
- **Run:** `python3 verify_all.py --full` in `cain-42-claim-inheritance`.

### 2. A principled experiment rule beats equal allocation — and has a boundary
- **Falsifier:** a same-budget rule that matches it on a held-out regime at the declared SESOI, or a regime where it loses while claiming a gain.
- **Where:** `csp-confirm-to-decide-contrast-2026-11-30`, `csp2-protocol-replication-2026-11-30`, `dg7-decision-grade-2026-11-30`
- **Already published against it:** `csp3-sesoi-boundary-2026-11-30` (gain gone at 0.10), `sia11r-real-cladder-2026-11-30` (no transfer to a real decision).
- **Run:** `cain-42-claim-discovery-allocation`.

### 3. One governed memory lets a team hold content no member holds — but does not raise the equal-content ceiling
- **Falsifier:** a colony beating a single agent with identical total experience and identical available content on a held-out task.
- **Where:** `ksr28-persistent-governed-memory-rsi-2026-12-02`, `e419s-memory-scaling-law-2026-11-27`, `e425-ledger-2026-11-27`, `e426-cbt-2026-11-27`, `e424n-working-set-2026-11-27`
- **Already published against it:** E425-L (parity 3/3), E424-N (the index is the mechanism).
- **Run:** `cain-42-claim-governed-memory`.

### 4. A signed record proves authorship, not truth
- **Falsifier:** a policy that accepts a signed false record and still promotes the true result without independent evidence.
- **Where:** `e281-byzantine-oracle-2026-11-25`, `e423n-auditor-quorum-2026-11-27`, `e427n-byzantine-index-2026-11-27`, `sib-provenance-vote-2026-11-28`, `dst-distinct-complete-2026-11-28`
- **Already published against it:** `e372u-unidentifiable-2026-11-26` (common-mode is unidentifiable), `pps-poisoned-pilot-2026-11-30` (persistent lie is not repairable by re-reading).
- **Run:** `cain-42-claim-poison-boundary`.

### 5. The verification itself has been verified — and was repaired where it failed
- **Falsifier:** a published classification that changes under a mutant the suite does not kill, or a fabricated code path the guard certifies as safe.
- **Where:** `sia19v-mutation-audit-2026-11-30`, `sia20m-guard-audit-2026-11-30`, `rsd-rsi-decidability-2026-11-30`
- **Run:** `cain-42-claim-verification-craft`.

### 6. Real workloads: our own traffic, installed source, our own keys
- **Falsifier:** a real run where the boundary allowed an unpermitted action, a raw secret left the bundle, or the aggregate did not recompute.
- **Where:** `real-governed-workload-2026-11-29`, `rwm-real-workload-2026-11-29`, `real-workload-sklearn-secret-scan-2026-11-29`, `real-precision-repair-2026-11-29`
- **Note:** these are **not** a customer engagement and **not** a security audit; each bundle says so.
- **Run:** `cain-42-claim-real-workloads`.

### 7. Cross-host durability inside one administrative domain
- **Falsifier:** a remote-only verification that passes with a tampered replica, or a recovery that loses a committed row or produces two chains.
- **Where:** `e399r-cross-host-proof-2026-11-26`, `e402r-cross-host-epochs-2026-11-26`, `e418m-partition-recovery-2026-11-27`, `e421d-three-host-distributed-2026-11-27`
- **Run:** `cain-42-claim-cross-host-durability`.

### 8. A model proposes; a separate verifier decides
- **Falsifier:** a promotion accepted on the model's own claim without independent recomputation.
- **Where:** `ksr23-trinity-verified-rsi-2026-12-02`, `ksr22-ultimate-rsi-evolution-2026-12-02`, `model-rsi-1-real-llm-discovery-2026-12-01`
- **Run:** `cain-42-claim-model-proposed-rsi`.

## What is not claimed

No AGI. No unrestricted RSI. No external reviewer has signed. The external attestation count is **0**. The tasks are constructed microcosms except where a bundle says otherwise. The evidence key is self-generated: a seal proves integrity, not identity.

## Sign a failure — or a pass

`ATTESTATION_TEMPLATE.json` is the schema. Run the kit, state what you ran and what you saw, sign with your Ed25519 key, and send it out of band. A FAIL is published as readily as a PASS.

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL**
