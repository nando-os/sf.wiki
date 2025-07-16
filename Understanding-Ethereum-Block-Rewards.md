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
