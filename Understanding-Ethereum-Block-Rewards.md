## ✅ What is a **block reward** in Ethereum (PoS)?

Since **The Merge**, Ethereum validators no longer receive newly minted ETH as block rewards. Instead, they earn:

### 1. **Priority Fees (Tips)**  
Paid by users in their transactions — this is the primary source of proposer income.

### 2. **MEV Payments**  
Optional extra payments received when a validator outsources block building to an MEV-Boost relay or builder.


## 🔍 Reward = Tips + Optional MEV

| Component     | Description |
|---------------|-------------|
| **Tips**      | `EffectiveGasPrice - BaseFee` × `GasUsed` — per transaction |
| **MEV**       | ETH sent directly to the **fee recipient** by a block builder (optional, varies per block) |


## 🧱 Priority Fee (Tip) Calculation

For each transaction:
```go
tip = (tx.EffectiveGasPrice - baseFee) * tx.GasUsed
```
Then sum all tips in the block:

```go
reward = sum of all tips in the block
```
This value is called the execution-layer reward — and it always goes to the block’s coinbase (fee recipient).


## ⚙️ Optional: MEV payment

If the validator uses **MEV-Boost**, a third-party builder constructs a block and includes an **extra ETH payment** to the validator in the block's `coinbase`:

- This payment is not tied to gas usage
- The total payment could be far higher than just the sum of tips
- Sometimes this is the only reason a validator would delegate block building

So the full reward can be:

```plaintext
reward = tips + builder_payment
```



## 📍 Where it shows up on-chain

| Field | Meaning |
|-------|--------|
| `block.BaseFee()`         | The base fee (burned) |
| `receipt.EffectiveGasPrice` | Real gas price paid by tx |
| `receipt.GasUsed`         | Units used by the tx |
| `block.Coinbase()`        | Address that receives reward (fee recipient) |
| `block.Extra()`           | Can contain builder fingerprints like "flashbots" |
| `block.Transactions()`    | List of all txs for calculating tips |


## ✅ Vanilla vs MEV Block

| Type       | Fee Recipient | Extra MEV | Detection Method |
|------------|---------------|-----------|------------------|
| Vanilla    | Validator     | ❌ No     | Coinbase not in MEV builder list |
| MEV        | Builder sends payment to validator | ✅ Yes | Coinbase in known builder list OR extraData includes "flashbots" |


## 💡 Summary

- **Tips (priority fees)** are always part of block rewards
- **MEV rewards** are optional, builder-based, and larger
- The **validator who proposes the block receives the full reward**
- There is **no new ETH minted** in Proof-of-Stake blocks


