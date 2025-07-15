# Ethereum Beacon Chain: Slots, Epochs, and Sync Committees

This document provides essential information about how **slots**, **epochs**, and **sync committees** work in Ethereum Proof-of-Stake, with a focus on what matters for syncing sync committee duties.

---

## ✅ Core Concepts

| Concept                 | Description |
|-------------------------|-------------|
| **Slot**                | A 12-second time unit in Ethereum. One slot can have **at most one block** proposed. |
| **Epoch**               | A group of 32 slots (i.e., 6.4 minutes). Used as a synchronization and justification unit. |
| **Block per Slot**      | Only one block can be proposed per slot. If no block is proposed, the slot is considered missed. |
| **Sync Committee**      | A fixed group of **512 validators** randomly chosen every **256 epochs** (~27.3 hours). They sign headers to help light clients follow the chain. |
| **Sync Duties per Slot**| For each slot, **128 validators** (a subset of the 512 sync committee members) are randomly selected to sign the block header. |
| **Finality**            | Achieved via attestations from **all active validators** (~900,000+). Finality is **not related to sync committees**. |

---

## ✅ Sync Committee Responsibilities

- The **sync committee** is used to support **light clients**, not for block finalization.
- For each slot:
  - Up to **128 sync committee members** are assigned to sign the block header.
  - The signature set helps light clients trust the chain’s head.
- Sync committee members are rotated every **256 epochs**.

---

## ⚠️ Common Misconceptions Clarified

| Misconception | Correction |
|---------------|------------|
| *“Every epoch has 32 slots”* | ✅ Correct — 1 epoch = 32 slots |
| *“Each slot has 32 epochs”* | ❌ Incorrect — slots are the smaller unit |
| *“Each epoch is signed by one validator”* | ❌ Incorrect — finality requires thousands of validators |
| *“Sync committee finalizes blocks”* | ❌ Incorrect — finality comes from attestations by the full validator set |
| *“All sync committee members sign every slot”* | ❌ Incorrect — only 128 out of 512 sign per slot |

---

## 📌 Summary Table

| Parameter                     | Value |
|-------------------------------|-------|
| Slot duration                 | 12 seconds |
| Epoch duration                | 32 slots |
| Sync committee size           | 512 validators |
| Active signers per slot       | 128 validators (subset of 512) |
| Sync committee rotation       | Every 256 epochs (~27.3 hours) |
| Purpose of sync committee     | Header signing for light clients |
| Purpose of full validator set | Finality via attestations |

---

## 📚 Useful Resources

- [Ethereum Consensus Specs](https://github.com/ethereum/consensus-specs)
- [Light Client Protocol](https://notes.ethereum.org/@lightclient/spec)

