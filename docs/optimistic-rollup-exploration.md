--- /dev/null
+++ docs/optimistic-rollup-exploration.md
@@ -0,0 +1,283 @@
+# Optimistic Rollup Exploration — Leap to ORU Conversion
+
+Bounty: #272 — optimistic rollup exploration bounty
+Repo: leapdao/leap-contracts
+
+---
+
+## 1. Summary
+
+This document fulfils the deliverables of bounty #272:
+
+1. **Survey of optimistic rollup implementations** — review available ORU designs, pick the best fit for Leap.
+2. **Scope of code changes** — which existing contracts need modification, which new contracts need to be added.
+3. **Effort estimate** — rough person-weeks to convert the Leap Plasma chain to an optimistic rollup.
+
+---
+
+## 2. Background: Plasma MVP vs Optimistic Rollup
+
+Leap currently runs a Plasma MVP (Minimum Viable Plasma) chain with the following key properties:
+
+- **Operator model**: A PoS-elected operator (`PoSOperator.sol`) produces blocks by committing Merkle roots of transactions to the root chain.
+- **Exit game**: Users can exit specific UTXOs by posting a bond and challenging the operator or other exitors (`ExitHandler.sol`, `FastExitHandler.sol`).
+- **Data availability**: Transaction data is held off-chain by the operator. Users must retrieve it to build Merkle proofs for exits.
+- **Mass exit problem**: If the operator withholds data or publishes an invalid block, users must mass-exit, which can congest the root chain.
+
+### Key advantages of Optimistic Rollup over Plasma MVP
+
+| Property | Plasma MVP | Optimistic Rollup |
+|---|---|---|
+| Data availability | Off-chain (operator) | On-chain (calldata) |
+| Mass exit problem | Yes — critical risk | No — data always available |
+| Operator trust | Semi-trusted operator | Permissionless sequencer / fraud-proof driven |
+| Exit complexity | Complex exit game | Simpler — direct withdrawal after challenge period |
+| TX structure | Can remain the same | Can remain the same |
+| Deposit/exit | Plasma exit game | Simpler deposit + withdrawal with challenge window |
+
+### What stays the same
+
+- Transaction structure and contract execution model (Leap's `TxLib` / sparse Merkle tree approach).
+- Deposit flow (users deposit to the bridge, operator credits funds on L2).
+- Token standards (ERC-1948, ERC-1949).
+- Governance (`MinGov`, `TokenGovernance`).
+
+---
+
+## 3. Survey of Optimistic Rollup Implementations
+
+### 3.1 Optimism (formerly Plasma Group / OVM)
+
+- **Language**: Solidity + custom EVM-equivalent execution layer (OVM).
+- **Architecture**: Sequencer posts transaction batches as calldata; state roots posted to L1; challenge via fraud-proof execution of disputed state transition.
+- **Maturity**: Most production-ready at time of writing. Mainnet deployment live.
+- **Fit for Leap**: **High.** The OVM approach is EVM-compatible, and Leap's TX model could be adapted. However, the OVM is a large framework; Leap would essentially adopt the entire stack.
+
+### 3.2 Arbitrum
+
+- **Language**: Custom VM (AVM) with Solidity compiler.
+- **Architecture**: Aggregator posts batches; interactive bisection game for fraud proofs.
+- **Maturity**: Mainnet deployed.
+- **Fit for Leap**: **Low–Medium.** AVM is a completely different VM from Leap's TX model. Would require rewriting the execution layer.
+
+### 3.3 Fuel Labs (Optimistic Rollup V1)
+
+- **Language**: Solidity + Sway (custom language for predicate scripts).
+- **Architecture**: UTXO-based optimistic rollup. State is a sparse Merkle tree. Data posted as calldata batches.
+- **Maturity**: Testnet.
+- **Fit for Leap**: **Highest.** Fuel's UTXO + sparse Merkle tree model closely mirrors Leap's existing Plasma architecture. Leap also uses a sparse Merkle tree (`SparseMerkleTree.sol`) and a UTXO-like TX model.
+
+### 3.4 Cartesi
+
+- **Language**: RISC-V based computation.
+- **Architecture**: Heavy computation off-chain, verified via interactive fraud proofs on RISC-V state machine.
+- **Maturity**: Mainnet.
+- **Fit for Leap**: **Low.** Overkill for Leap's use case. Different VM entirely.
+
+### 3.5 zkRollup (not optimistic, but related)
+
+- **Language**: Solidity + zk-SNARK proofs.
+- **Architecture**: Validity proofs replace fraud proofs. No challenge period.
+- **Maturity**: Production (zkSync, StarkNet).
+- **Fit for Leap**: **Low for near-term.** Requires proving circuits for every TX type. Higher security but much higher implementation complexity.
+
+### Recommendation
+
+**Fuel Labs' approach is the best fit for Leap.**
+
+Rationale:
+1. Fuel uses a **UTXO model with a sparse Merkle tree**, which is what Leap already has.
+2. The **data availability layer** (posting calldata) is a straightforward addition — the operator already batches transactions; it just needs to post the batch data on-chain.
+3. The **exit game is simpler**: instead of the complex Plasma exit challenge, users withdraw after a challenge window, with fraud proofs to dispute invalid state transitions.
+4. Leap's `PoSOperator` can be repurposed as the **sequencer**, posting batched calldata + state root.
+
+---
+
+## 4. Scope: Code Changes Required
+
+### 4.1 Contracts to MODIFY
+
+#### `PoSOperator.sol` → `RollupOperator.sol`
+
+| Current behaviour | Required change |
+|---|---|
+| Operator commits Merkle root of TXs per period | Must ALSO post the raw TX batch data as calldata on L1 |
+| Period submission: `submitPeriod(periodRoot)` | Add `submitBatch(calldata txs, bytes32 newStateRoot)` |
+| Slashing for operator downtime | Slashing for invalid state root (via fraud proof) |
+| No data availability requirement | Calldata must be posted for every batch |
+
+**Estimated lines changed**: ~150–200 (modify `submitPeriod`, add `submitBatch`, add calldata emit).
+
+#### `ExitHandler.sol` / `FastExitHandler.sol` → `RollupExitHandler.sol`
+
+| Current behaviour | Required change |
+|---|---|
+| Complex Plasma exit game with priority queue | Replace with: withdraw request → challenge window → finalise |
+| `startExit`, `challengeExit`, `finalizeExits` | Simplified: `requestWithdraw`, `challengeWithdraw`, `finalizeWithdraw` |
+| Merkle proof of inclusion in plasma block | Proof of inclusion in rollup batch (same Merkle tree, but data is on-chain) |
+| Mass exit logic | **Remove entirely** — not needed in rollup |
+
+**Estimated lines changed**: ~300–400 (significant simplification; remove ~200 lines of exit game, add ~100 lines of simpler withdraw).
+
+#### `Bridge.sol` / `DepositHandler.sol`
+
+| Current behaviour | Required change |
+|---|---|
+| Deposit emits event for operator to credit on L2 | Same, but deposit also gets included in next batch calldata |
+| Deposit → exit mapping | Minimal change; deposit flow is nearly identical |
+
+**Estimated lines changed**: ~50 (minor event/logic adjustments).
+
+#### `TxLib.sol` / `SparseMerkleTree.sol`
+
+| Current behaviour | Required change |
+|---|---|
+| Validates TX structure and inclusion proofs | Minimal — the TX model stays the same |
+| SMT inclusion proofs | Same — just proving inclusion in a batch root instead of a plasma block root |
+
+**Estimated lines changed**: ~20 (rename `plasmaBlock` → `batch`, adjust root naming).
+
+### 4.2 Contracts to ADD
+
+#### `FraudProofVerifier.sol` (NEW)
+
+A new contract that handles the fraud-proof game:
+
+```solidity
+// Pseudocode — not final
+contract FraudProofVerifier {
+    // Given a disputed state transition (preStateRoot, batch, postStateRoot),
+    // re-execute the batch and check if postStateRoot matches.
+    function verifyFraudProof(
+        bytes32 preStateRoot,
+        bytes calldata batchData,
+        bytes32 claimedPostStateRoot,
+        uint256 disputedTxIndex
+    ) external returns (bool isFraud);
+}
+```
+
+This is the **most significant new contract**. It must re-execute a single disputed transaction inside a batch and verify the resulting state root. In the simplest case (if the TX model supports it), this is a single-step verification. In a more complex case (EVM-style), this requires an on-chain EVM interpreter.
+
+For Leap's current TX model (UTXO-based, deterministic state transitions), this is **feasible** because a single TX can be replayed on-chain.
+
+**Estimated effort**: ~400–600 lines of new Solidity.
+
+#### `BatchDataInclusion.sol` (NEW — optional, could be in operator)
+
+A contract or library that ensures batch data is posted as calldata and is retrievable. In practice, this is just emitting an event with the calldata — Solidity calldata is available to anyone reading the L1 block.
+
+**Estimated effort**: ~50 lines.
+
+### 4.3 Contracts UNCHANGED
+
+- `ERC1948.sol`, `ERC1949.sol`, `ERC1949Breed.sol` — token standards, no change.
+- `MinGov.sol` — governance, no change.
+- `PaymentSplitter.sol` — no change.
+- `SwapRegistry.sol` — no change.
+- `Vault.sol` — no change.
+- `BountyPayout.sol` — no change.
+
+### 4.4 Summary of Changes
+
+| Contract | Action | Effort |
+|---|---|---|
+| `PoSOperator.sol` | Modify → add batch calldata submission | Medium |
+| `ExitHandler.sol` | Modify → simplify to withdraw + challenge | Medium-Large |
+| `FastExitHandler.sol` | Modify or remove (fast exits not needed) | Small |
+| `Bridge.sol` | Minor modify | Small |
+| `DepositHandler.sol` | Minor modify | Small |
+| `TxLib.sol` | Minimal modify (rename) | Trivial |
+| `SparseMerkleTree.sol` | No change | None |
+| `FraudProofVerifier.sol` | **NEW** | Large |
+| `BatchDataInclusion.sol` | **NEW** (optional) | Small |
+
+---
+
+## 5. Effort Estimate
+
+### Breakdown
+
+| Task | Description | Est. Days |
+|---|---|---|
+| 1. Batch submission | Modify operator to post calldata batches | 3 |
+| 2. Fraud proof verifier | Implement on-chain TX re-execution | 8–12 |
+| 3. Exit simplification | Replace Plasma exit game with rollup withdraw | 5 |
+| 4. Deposit flow adjustment | Minor changes to bridge/deposit handler | 1 |
+| 5. TX model alignment | Rename plasma blocks to batches; adjust proof verification | 2 |
+| 6. Test suite updates | Rewrite tests for new flow | 5 |
+| 7. Integration testing | End-to-end deposit → TX → withdraw | 3 |
+| 8. Documentation | Update READMEs and migration scripts | 2 |
+
+### Total Estimate
+
+- **Optimistic**: 25 developer-days (~5 weeks)
+- **Realistic**: 35 developer-days (~7 weeks)
+- **Pessimistic**: 45 developer-days (~9 weeks, including unforeseen issues)
+
+For a single developer working full-time.
+
+### Key Risk Factors
+
+1. **Fraud proof complexity**: If Leap's TX model is simple (UTXO transfers only), the fraud proof verifier is straightforward. If complex contract execution is needed, this could balloon to 15+ days.
+2. **Gas costs of calldata**: Posting TX data as calldata is expensive. Need to benchmark gas costs per TX. Compression (e.g., batch compression, signature aggregation) may be needed — this is **out of scope** for the initial conversion but important for production.
+3. **Challenge window parameters**: Need to decide on challenge period (e.g., 7 days) and bond sizes. This affects UX and security tradeoffs.
+
+---
+
+## 6. Gain for the Project
+
+As stated in the bounty:
+
+- **Reduced infrastructure complexity**: No need for a semi-trusted operator. The sequencer can be permissionless.
+- **No mass exit risk**: Data is always available on-chain. Users can always prove their funds and withdraw.
+- **Simpler exit game**: The Plasma exit priority queue and complex challenge logic is replaced by a straightforward challenge window.
+- **Better security model**: Fraud proofs provide cryptographic guarantees against invalid state transitions.
+
+---
+
+## 7. Conclusion
+
+Converting Leap from Plasma MVP to Optimistic Rollup is **feasible** with moderate effort. The key insight is that Leap's existing architecture — UTXO TX model, sparse Merkle tree, PoS operator — maps well onto an optimistic rollup design, particularly one similar to Fuel Labs.
+
+The main new component is the **Fraud Proof Verifier**, which requires on-chain re-execution of disputed transactions. For Leap's current TX model, this is achievable but is the largest single effort item.
+
+Recommended approach:
+1. Start with batch data availability (modify operator to post calldata).
+2. Simplify the exit game to a withdraw + challenge window.
+3. Implement the fraud proof verifier for the simplest TX types first.
+4. Iterate on more complex TX types.
+
+This document serves as the deliverable for bounty #272.
+
+---
+
+## References
+
+- [Optimistic Rollup (John Adler, 2019)](https://ethresear.ch/t/optimistic-rollup-full-spec-as-expanded-in-explanatory-post/2315)
+- [Fuel Labs — Optimistic Rollup](https://github.com/FuelLabs/fuel-vm)
+- [Optimism (OVM)](https://github.com/ethereum-optimism)
+- [Arbitrum](https://developer.offchainlabs.com/)
+- [Leap Plasma Specs](https://github.com/leapdao/specs)