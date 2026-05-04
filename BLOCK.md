# BLOCK STRUCTURE (UNFINISHED)

Block Header
- version
- height
- prev_hash
- merkle_root
- timestamp
- validator_id
- signature

Block Body
- transactions []Transaction

# ChronoChain – Block Data Structure

**Source:** `internal/blockchain/core/block.go`  
**Hashing Algorithm:** SHA-256  
**Signing Algorithm:** Ed25519

---

## Overview

A block in ChronoChain consists of two parts: a **Header** that contains chain metadata and consensus-critical fields, and a **Body** that carries the actual transaction payload. The header is hashed and signed by the selected validator before broadcast.

---

## Block Header

The header is the canonical representation of a block's identity. Its SHA-256 hash serves as the block's unique ID and is referenced by the next block as `PrevHash`.

| Field | Type | Description |
|---|---|---|
| `Version` | `uint32` | Protocol version, used for forward compatibility |
| `Height` | `uint64` | Block number in the chain, starting from 0 (genesis) |
| `PrevHash` | `[32]byte` | SHA-256 hash of the previous block's header |
| `MerkleRoot` | `[32]byte` | Merkle root of all transactions in the block body |
| `Timestamp` | `int64` | Unix timestamp (seconds) at the time of block assembly |
| `ValidatorID` | `string` | NodeID of the validator that produced this block |
| `Signature` | `[]byte` | Ed25519 signature of the header hash, signed by the validator's private key |

### Hashing

The block hash is computed over all header fields **excluding** `Signature`:

```
BlockHash = SHA-256(Version ‖ Height ‖ PrevHash ‖ MerkleRoot ‖ Timestamp ‖ ValidatorID)
```

The validator then signs this hash:

```
Signature = Ed25519Sign(PrivateKey, BlockHash)
```

Peers verify the signature using the validator's public key, retrieved from the `nodes` table in the State DB via `ValidatorID`.

---

## Block Body

The body carries the ordered list of transactions included in this block.

| Field | Type | Description |
|---|---|---|
| `Transactions` | `[]Transaction` | Ordered list of transactions pulled from the tx-pool |
| `TxCount` | `uint32` | Number of transactions in this block |

### Merkle Tree

The `MerkleRoot` in the header is derived from the `Transactions` slice. Each transaction is individually hashed (SHA-256), and the resulting hashes form the leaves of a binary Merkle tree. This allows lightweight clients to verify individual transaction inclusion without downloading the full block body.

```
Leaf_i     = SHA-256(Transaction_i)
MerkleRoot = MerkleTree(Leaf_0, Leaf_1, ..., Leaf_n)
```

If `TxCount` is odd, the last leaf is duplicated to complete the tree level.

---

## Transaction Structure

Transactions are the atomic unit of state change in ChronoChain. Defined in `pkg/types`.

| Field | Type | Description |
|---|---|---|
| `TxID` | `[32]byte` | SHA-256 hash of the serialized transaction (excluding `TxID` itself) |
| `From` | `Address` | Sender's address, derived from their Ed25519 public key |
| `To` | `Address` | Recipient's address |
| `Amount` | `*big.Int` | Transfer amount in base token units |
| `Fee` | `*big.Int` | Transaction fee (0.05% of `Amount`), allocated to the Re-Pool |
| `Nonce` | `uint64` | Sender's transaction counter, prevents replay attacks |
| `Timestamp` | `int64` | Unix timestamp when the transaction was created |
| `Signature` | `[]byte` | Ed25519 signature of the transaction hash, signed by the sender |

### Fee Calculation

```
Fee = Amount × 0.0005
```

Fee is calculated and enforced by the validator during Block Assembly. Transactions with an incorrect fee are rejected by `mempool/validator.go` before entering the tx-pool.

### Address

`Address` is a fixed-length identifier derived from the node or wallet's Ed25519 public key:

```
Address = SHA-256(PublicKey)[0:20]   // first 20 bytes, hex-encoded
```

---

## Genesis Block

The genesis block (Height = 0) is a special case with no predecessor:

| Field | Value |
|---|---|
| `Height` | `0` |
| `PrevHash` | `[32]byte{}` — all zeros |
| `Transactions` | Empty |
| `MerkleRoot` | SHA-256 of empty input |
| `ValidatorID` | `"genesis"` |
| `Signature` | Empty |

The genesis block is hardcoded and is not produced by the validator selection mechanism.

---

## Block Lifecycle

```mermaid
graph LR
    A[Tx enters mempool] --> B[Validator selected]
    B --> C[Pull txs from pool]
    C --> D[Compute MerkleRoot]
    D --> E[Assemble Header]
    E --> F[Hash Header → BlockHash]
    F --> G[Sign BlockHash → Signature]
    G --> H[Broadcast block via P2P]
    H --> I{Peers verify signature?}
    I -- Valid --> J[Append to canonical chain]
    I -- Invalid --> K[Block rejected]
    J --> L[Update State DB]
    J --> M[Fees → Re-Pool]
```

---

## Related Files

| File | Role |
|---|---|
| `internal/blockchain/core/block.go` | Block and Transaction struct definitions |
| `internal/blockchain/chain/chain.go` | Block validation, chain extension logic |
| `internal/blockchain/consensus/validator.go` | Validator selection, block proposal |
| `internal/storage/repository/block_repo.go` | Block persistence and retrieval from PostgreSQL |
| `pkg/crypto/` | SHA-256 hashing, Ed25519 signing and verification |
| `pkg/types/` | Transaction and Address type definitions |