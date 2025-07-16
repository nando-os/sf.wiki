# Ethereum Architecture: Consensus vs. Execution Layer

Since Ethereum transitioned to Proof-of-Stake in the Merge, it has been split into two coordinated layers:

- **Consensus Layer (CL)**
- **Execution Layer (EL)**

Each layer is responsible for different parts of the Ethereum protocol.

---

## ✅ Layer Overview

| Layer            | Role                                                       |
|------------------|------------------------------------------------------------|
| **Consensus Layer (CL)** | Maintains validator set, attestation, finality, slot timing |
| **Execution Layer (EL)** | Handles transactions, smart contracts, gas, and state changes |

---

## 🧱 Components Per Layer

### 🟦 Consensus Layer (CL)

| Component                   | Description |
|-----------------------------|-------------|
| **Beacon Chain**            | Core data structure of the CL — manages slots, epochs, validators |
| **Slots & Epochs**          | Time units (1 slot = 12s, 1 epoch = 32 slots) |
| **Validators**              | Responsible for proposing blocks and attesting |
| **Attestations**            | Votes that contribute to block finality |
| **Sync Committees**         | 512 rotating validators that help light clients track the head |
| **Fork Choice Rule**        | LMD-GHOST – selects the head block based on attestation weight |
| **Finality**                | Uses Casper FFG to finalize blocks every 2 epochs |
| **APIs (Beacon REST)**      | Endpoints like `/eth/v1/validator/duties/sync/`, `/states/finalized` |

Consensus clients include:  
- **Prysm**  
- **Lighthouse**  
- **Teku**  
- **Nimbus**  
- **Lodestar**

---

### 🟧 Execution Layer (EL)

| Component                   | Description |
|-----------------------------|-------------|
| **EVM (Ethereum Virtual Machine)** | Executes smart contracts and opcodes |
| **Transactions**            | Signed messages that modify state or call contracts |
| **Blocks**                  | Lists of transactions produced by proposers |
| **Gas / Fees / MEV**        | Transaction fees and optional builder rewards |
| **State Trie / Storage**    | Key-value store of Ethereum account state |
| **Logs / Events**           | Emitted by smart contracts for indexing and filtering |
| **APIs (JSON-RPC)**         | Methods like `eth_getBlockByNumber`, `eth_call`, `eth_sendRawTransaction` |

Execution clients include:  
- **Geth (Go Ethereum)**  
- **Nethermind**  
- **Besu**  
- **Erigon**  

---

## 🔗 Layer Communication (The Engine API)

The **Consensus Layer** communicates with the **Execution Layer** via a dedicated API:

- **Engine API** (`engine_getPayloadV3`, `engine_forkchoiceUpdatedV2`, etc.)
- Used by CL clients to request execution payloads and relay finalized blocks

---

## 🔍 Summary Table

| Feature / Responsibility      | Consensus Layer        | Execution Layer         |
|-------------------------------|------------------------|--------------------------|
| Slot / Epoch Timing           | ✅ Yes                 | ❌ No                    |
| Validators / Finality         | ✅ Yes                 | ❌ No                    |
| Smart Contracts               | ❌ No                  | ✅ Yes                   |
| Gas & MEV                     | ❌ No                  | ✅ Yes                   |
| Transactions                  | ❌ No                  | ✅ Yes                   |
| Sync Committees               | ✅ Yes                 | ❌ No                    |
| API Example                   | `/eth/v1/...`          | `eth_...` via JSON-RPC   |
| Client Examples               | Lighthouse, Teku, etc. | Geth, Nethermind, etc.   |

---

## 📚 References

- [Ethereum Consensus Layer Specs](https://github.com/ethereum/consensus-specs)
- [Ethereum JSON-RPC APIs](https://ethereum.org/en/developers/docs/apis/json-rpc/)
- [The Merge and Engine API](https://notes.ethereum.org/@launchpad/engine-api)

