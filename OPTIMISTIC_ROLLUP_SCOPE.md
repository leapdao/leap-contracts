# Optimistic Rollup Exploration Bounty - Scope & Effort Estimate

## Summary
This document outlines the scope of converting the LeapDAO Plasma (MVP) implementation to an Optimistic Rollup architecture, along with an estimated effort.

## Advantages over MVP
- No mass exit problem.
- No need for a semi-trusted operator.

## Scope of Changes

### 1. Smart Contracts (leap-contracts)
- **Remove / Modify**: 
  - Operator logic (`posOperator`, `poaOperator`) would be replaced by a simpler sequencer/batcher role.
  - Exit handler logic (`exitHandler`, `fastExitHandler`) would be simplified. Optimistic rollups use a fraud-proof mechanism rather than complex exit games with challenges.
  - Bridge contracts would be updated to handle calldata submissions (batching transactions) rather than just block headers/roots.
- **Add**:
  - **Fraud Proof Contract**: A new contract to handle interactive or non-interactive fraud proofs. It will execute the state transition function on-chain if a dispute is raised.
  - **State Transition Function (STF)**: A contract or EVM assembly that applies transactions to the state root.
  - **Canonical Transaction Chain (CTC)**: A contract to append transaction batches to L1 with a challenge period.

### 2. Client / Node (leap-node)
- **Remove**: 
  - Plasma specific exit game handling and mass exit logic.
- **Modify**:
  - Block producer logic to batch transactions and submit calldata to L1.
  - Syncing logic to read transaction batches from L1 and apply the STF locally.
  - Add a challenger service that watches the CTC and generates fraud proofs if invalid state roots are posted.

## Estimated Effort

### Smart Contracts (Solidity)
- **Fraud Proof Implementation**: 4-6 weeks. Implementing an EVM-compatible fraud proof (like Cannon or a custom optimistic VM) is the most complex part.
- **Refactoring Exit/Bridge Contracts**: 2-3 weeks.
- **Testing & Auditing Prep**: 2 weeks.
*Total Smart Contract Effort*: ~8-11 weeks.

### Node / Infrastructure (JavaScript / Rust)
- **Batcher / Sequencer**: 2-3 weeks.
- **Challenger Service**: 3-4 weeks.
- **Node Syncing & STF integration**: 3-4 weeks.
*Total Node Effort*: ~8-11 weeks.

### Overall Project Estimate
- **Total Time**: 4 to 5 months for a small team (2-3 developers).
- **Complexity**: High. The primary bottleneck is the on-chain execution of the State Transition Function during a dispute (fraud proofs).

## Conclusion
Converting Leap to an Optimistic Rollup significantly reduces the complexity of the exit game and removes the mass exit vulnerability inherent in Plasma MVP. However, it introduces the complexity of on-chain fraud proofs. It is recommended to adopt an existing Optimistic Rollup framework (like the OP Stack) rather than building the fraud proof mechanism from scratch.
