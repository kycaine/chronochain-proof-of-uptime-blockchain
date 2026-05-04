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

> **Storage note:** The `BlockHeader` struct lives in memory during block processing. Before being stored to the blockchain or broadcast over P2P, it is serialized into binary format using `encoding/binary` (Big Endian). Binary is used — not JSON — to guarantee a deterministic byte sequence, which is required for consistent SHA-256 hashing across all nodes.

### Go Struct

```go
// internal/blockchain/core/block.go

// BlockHeader contains chain metadata and consensus-critical fields.
// All data is processed as a Go struct in memory.
// Before storage or P2P broadcast, it is serialized to binary via Serialize().
type BlockHeader struct {
    Version     uint32   // 4 bytes  — protocol version
    Height      uint64   // 8 bytes  — block number in the chain
    PrevHash    [32]byte // 32 bytes — SHA-256 hash of the previous block header
    MerkleRoot  [32]byte // 32 bytes — Merkle root of all transactions in this block
    Timestamp   int64    // 8 bytes  — Unix timestamp (seconds) at block assembly time
    ValidatorID string   // variable — NodeID of the validator that produced this block
    Signature   []byte   // variable — Ed25519 signature over the block hash (excluded from hashing)
}
```

### Binary Layout (wire format)

Once serialized, the header fields are written in this exact order using Big Endian byte order:

```
Offset   Size      Field
0        4 bytes   Version
4        8 bytes   Height
12       32 bytes  PrevHash
44       32 bytes  MerkleRoot
76       8 bytes   Timestamp
84       4 bytes   len(ValidatorID)   ← length prefix
88       variable  ValidatorID        ← raw UTF-8 bytes
+0       4 bytes   len(Signature)     ← length prefix
+4       variable  Signature          ← raw bytes
```

Variable-length fields (`ValidatorID`, `Signature`) are prefixed with their length as `uint32` so the deserializer knows how many bytes to read.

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

The body carries the ordered list of transactions included in this block. Like the header, the body is held as a Go struct in memory and serialized to binary before storage or broadcast.

### Go Struct

```go
// internal/blockchain/core/block.go

// BlockBody holds the transaction payload of a block.
// Serialized to binary alongside the BlockHeader when stored or sent over P2P.
type BlockBody struct {
    TxCount      uint32        // 4 bytes — number of transactions in this block
    Transactions []Transaction // variable — ordered list of transactions from the tx-pool
}

// Block is the complete unit stored on the blockchain.
// In memory: Go struct. At rest / in transit: binary-encoded bytes.
type Block struct {
    Header BlockHeader
    Body   BlockBody
}
```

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

### Go Struct

```go
// pkg/types/transaction.go

// Address is a 20-byte identifier derived from an Ed25519 public key.
// Address = SHA-256(PublicKey)[0:20]
type Address [20]byte

// Transaction represents a single token transfer.
// Lives as a Go struct in memory (mempool, block body).
// Serialized to binary before being included in a block's Merkle tree or stored on-chain.
type Transaction struct {
    TxID      [32]byte // 32 bytes — SHA-256 hash of the serialized tx (excluding TxID itself)
    From      Address  // 20 bytes — sender's address
    To        Address  // 20 bytes — recipient's address
    Amount    []byte   // variable — big.Int bytes (token amount)
    Fee       []byte   // variable — big.Int bytes (0.05% of Amount, goes to Re-Pool)
    Nonce     uint64   // 8 bytes  — sender's tx counter, prevents replay attacks
    Timestamp int64    // 8 bytes  — Unix timestamp when the transaction was created
    Signature []byte   // variable — Ed25519 signature of TxID, signed by sender
}
```

> **Note on `big.Int`:** `Amount` and `Fee` use `*big.Int` in application logic for arbitrary precision arithmetic. When serialized to binary, they are stored as raw bytes via `big.Int.Bytes()` with a `uint32` length prefix, identical to the variable-length pattern used in `BlockHeader`.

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