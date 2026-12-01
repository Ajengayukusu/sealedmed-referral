# QCAI Audit — SealedMedRegistry, Stage 2 Triage

- **Project:** SealedMed (`sealedmed-referral`)
- **Contract:** `SealedMedRegistry` (`contracts/SealedMedRegistry.sol`)
- **Deployed (Diana testnet):** `0x9aa1EF27d14F46e5Fbe399CE2402fDc0673b65C1`
- **Audit run:** 1 Dec 2026, 07:06–07:11 WIB (free daily run)
- **Report:** `docs/QCAI-audit-stage2.pdf` (generated 12/1/2026, 7:10:42 AM)
- **Source audited:** `flattened/SealedMedRegistry.flattened.sol` (152 lines, 6,755 bytes,
  byte-identical to the deployed source; Blockchain = QoreChain)

## Verified score (from PDF text, not from the browser display)

| Item | Value |
|---|---|
| Overall Security Score | **85/100** |
| Risk Level | MEDIUM |
| Quantum Readiness | QUANTUM-SAFE |
| Blockchain (PDF) | qorechain |
| Total findings | 4 (1 HIGH, 1 MEDIUM, 1 LOW, 1 INFO) |

Executive summary (PDF): the contract is a quantum-safe medical referral
registry using ML-KEM-1024 and ML-DSA-87, storing only hash commitments
rather than sensitive data; medium-level concerns about quantum key
management and potential reentrancy; strong quantum readiness but key
lifecycle management needs improvement.

## Design context the triage relies on

`SealedMedRegistry` is a **hash-only registry** by design. It never stores
medical data, plaintext, or ciphertext payloads. For each recipient facility
it stores only two `sha256` commitments — of the facility's ML-KEM-1024 public
key and of its ML-DSA-signed recipient card — plus an append-only list of
referral receipts (hashes only). The actual ML-KEM-1024 public keys (1,568
bytes) live in QoreChain's native PQC KEM registry; the QoreSeal envelope
(hybrid ML-KEM-1024 + X25519) travels off-chain; the patient's ML-DSA-87
consent signature is verified in the client (`src-core`) before `logReferral`
is called. The contract holds no funds, makes no external calls, has no owner
or admin role, and is not upgradeable. Every recipient write is keyed by
`msg.sender`, so a facility can only write its own entry.

## Triage

| # | Finding (severity) | Location (PDF) | Verdict | Evidence |
|---|---|---|---|---|
| 1 | Missing Quantum-Safe Key Management (HIGH) | registerRecipient, updateRecipient functions | **False positive** | The key lifecycle the finding says is missing is implemented on-chain. Rotation: `updateRecipient` (`contracts/SealedMedRegistry.sol:80-89`) lets a registered, active recipient replace its own `kemKeyHash`/`cardHash` commitments and updates `updatedAt`. Revocation: `revokeRecipient` (`:96-102`) deactivates the caller's own entry and blocks new referrals to it (`logReferral` reverts `RecipientRevokedError`, `:123`). Compromise recovery: re-registering after revocation is the documented recovery path (`registerRecipient`, `:65-75`, rejects only while the entry is still active, `:67`). Key generation and storage are off-chain by design — the contract is hash-only and never holds key material; storing keys on-chain would be the actual flaw. The finding's premise ("no rotation mechanism") is contradicted by the code. No code change. |
| 2 | Reentrancy Risk in Receipt Logging (MEDIUM) | logReferral function | **False positive** | `logReferral` (`contracts/SealedMedRegistry.sol:112-137`) makes **no external call at all** — no `.call`, `.transfer`, `.send(`, or `delegatecall` anywhere in the contract (grep confirms the only `send` matches are the identifier `sender`). It only appends to `receipts` storage and emits `ReferralLogged`. With no external call there is no re-entry path, and there is no value transfer to steal; a reentrancy guard would guard nothing. Same theme as the stage 1 MEDIUM finding, same answer. No code change. |
| 3 | Hardcoded PQC Parameters (LOW) | Struct definitions and function parameters | **False positive** | There are no PQC parameters in the executable code to parameterize. The structs hold only `bytes32` hashes (`Recipient.kemKeyHash`/`cardHash`, `:17-23`; `Receipt` fields, `:25-32`); no key size, signature length, or algorithm identifier appears in any function parameter or state variable. The "1568-byte ML-KEM-1024 key" figure appears only in a NatSpec comment (`:18`) describing what the hash commits to, and "ML-DSA-87" only in a `@param` doc (`:110`). Algorithm agility lives where the crypto actually runs — the off-chain client and the native PQC KEM registry — and a new algorithm version is adopted by publishing a new hash commitment via `updateRecipient`. Making a comment configurable is not a fix. No code change. |
| 4 | Receipt ID Generation (INFO) | logReferral function | **Accepted by design** | `receiptId = receipts.length` (`contracts/SealedMedRegistry.sol:125`) is a sequential, predictable index — and that is intentional. Receipts are a public append-only audit log: the ID is an index, not a secret, not a capability, and no access decision, randomness, or fund flow depends on its unpredictability. A hash-based ID would add no security while breaking the natural ordering the log is for. The PDF itself notes this is not a critical issue. No code change. |

## Result

- **0 real issues.** 3 false positives, 1 accepted by design.
- No contract code changes made. The contract is unchanged from the deployed
  source.
- Stage 2 score **85/100, MEDIUM, QUANTUM-SAFE** — identical to stage 1
  (85/100), but with a different finding set: only the reentrancy theme
  repeats; the HIGH finding changed from "Inconsistent PQC Algorithm Usage"
  (stage 1) to "Missing Quantum-Safe Key Management" (stage 2), and the LOW /
  INFO findings are new. Scores are not directly comparable across runs (the
  analyzer's finding set varies per run), but no finding here requires a fix.
- With this run, **stage 2 is complete for 4 of 5 solo projects** (Rescue Run
  82, DeedLock 78, DCA Guardian 82, SealedMed 85). Remaining: VestCross
  stage 2 (scheduled 2 Dec 2026, free daily run).
