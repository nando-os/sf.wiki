# 🧾 Understanding Ethereum Block Rewards (Post-Merge)

Since Ethereum's transition to Proof of Stake (The Merge), block rewards work differently. This document explains how rewards are generated, what they consist of, and how to detect MEV (Maximal Extractable Value) blocks.

---

## ✅ What Is a Block Reward?

In Proof-of-Stake Ethereum, validators no longer receive newly minted ETH. Instead, they are rewarded with:

1. **Priority Fees (Tips)** – Paid by users for faster inclusion of their transactions.
2. **MEV Payments** – Optional extra ETH paid by block builders via MEV-Boost.

---

## 🔍 Reward = Tips + (Optional) MEV

### 1. **Tips (Priority Fees)**

For each transaction:

The block proposer earns the sum of all tips from included transactions.

### 2. **MEV Payments**

If the validator uses MEV-Boost, a block builder may send an **additional ETH payment** to the proposer (usually embedded in the block).

This payment:
- Is **not tied to gas**
- Is **voluntary and variable**
- Can be significantly higher than tips

---

## 🧱 On-Chain Fields Used

| Field                     | Purpose                                  |
|---------------------------|------------------------------------------|
| `block.BaseFee()`         | Base fee burned per gas unit             |
| `receipt.EffectiveGasPrice` | Total gas price paid by sender          |
| `receipt.GasUsed`         | Gas used by the transaction              |
| `block.Coinbase()`        | Address that receives all fees (proposer)|
| `block.Extra()`           | Can include builder fingerprints         |
| `block.Transactions()`    | Used to calculate tips                   |

---

## 🧠 How to Detect MEV Blocks

| Type      | Fee Recipient (Coinbase)        | Extra MEV | Detection Method                              |
|-----------|----------------------------------|-----------|-----------------------------------------------|
| Vanilla   | Validator's own address          | ❌ No     | Coinbase not in known MEV builder list        |
| MEV Block | Coinbase set by MEV-Boost relay  | ✅ Yes    | Coinbase is a known builder OR `extraData` includes "flashbots" |

---

## 🧾 Summary

- **Tips** are always part of the reward, paid per transaction.
- **MEV payments** are optional bonuses from block builders.
- All rewards go to the **block proposer** (validator).
- There is **no ETH issuance** tied to block production post-Merge.
- You should distinguish MEV vs vanilla blocks when analyzing rewards.

---

## 🔗 Related Tools

- [MEV-Boost](https://mevboost.org/)
- [Relay Explorer](https://www.relayexplorer.io/)
- [Ethereum Consensus Specs](https://github.com/ethereum/consensus-specs)

