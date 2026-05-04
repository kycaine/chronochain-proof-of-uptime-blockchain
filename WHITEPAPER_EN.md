# ChronoChain – Blockchain Proof of Uptime (PoU)

**Designed by:** kycaine  
**Technical Stack:** Go (Golang), PostgreSQL (State DB), libp2p (P2P Networking)

---

## 1. Executive Summary

ChronoChain is a decentralized protocol introducing the **Proof of Uptime (PoU)** consensus mechanism. Unlike Proof of Work (PoW), which is computationally expensive, or Proof of Stake (PoS), which favors capital concentration, ChronoChain incentivizes network reliability and long-term node stability.

Nodes earn rewards based on verified operational longevity, authenticated via cryptographic heartbeat signals. This creates an ecosystem where the most consistently available nodes — not the most powerful or wealthiest — are rewarded and trusted with block production.

ChronoChain is designed for use cases where network uptime and geographic distribution matter more than raw throughput: infrastructure-grade services, decentralized monitoring, and long-horizon coordination protocols.

---

## 2. End-to-End System Workflow

To understand the lifecycle of the ChronoChain network, an engineer must visualize three main loops running concurrently.

```mermaid
graph TD
    A[RegisterNode Tx] --> B[Stake Locked: min 100 tokens]
    B --> C[NodeID generated from Ed25519 pubkey]
    C --> D[Status: Pending]
    D --> E[Heartbeat Loop starts]
    E --> F{Heartbeat within 15 min?}
    F -- Yes --> G[Status: Valid]
    F -- No --> D
    G --> H{Continuous uptime ≥ 30 days?}
    H -- No --> E
    H -- Yes --> I[Eligible for Validator Pool]
    I --> J{Top 10% uptime?}
    J -- Yes --> K[Validator Ranking]
    K --> L[Pseudo-random selection via prev block hash]
    L --> M[Block Production]
    M --> N[Fees → Re-Pool]
    N --> E
```

---

### A. The Onboarding Loop (Node Registration)

**Stake Locking**  
A user initiates a `RegisterNode` transaction, locking a minimum of 100 tokens. The stake is held until the node voluntarily deregisters or is slashed due to protocol violation.

**Identity Generation**  
The node generates a unique `NodeID` based on its Ed25519 public key. This key is also used to sign all subsequent heartbeat payloads, establishing a cryptographic link between identity and uptime claims.

**The Maturity Clock**  
The node enters a `"Pending"` state. The internal `status.go` service starts tracking the 30-day Maturity Period. During this window, the node participates in the heartbeat loop but is not yet eligible for rewards or validator selection. The maturity clock resets to zero if a `ResetMaturity` event is triggered.

---

### B. The Heartbeat Loop (Uptime Verification)

**Signal Emission**  
Every 5 minutes, the node signs a heartbeat payload containing:
- Timestamp  
- NodeID  
- LastBlockHash  

The payload is signed using the node's Ed25519 private key, producing a deterministic signature that peers can verify without additional coordination.

**P2P Propagation**  
The signal is broadcast via libp2p GossipSub. GossipSub's mesh topology ensures the signal reaches the majority of the network within seconds, even under partial connectivity.

**State Persistence**  
Peer nodes receive the signal, verify the signature via `pkg/crypto`, and update the sender's `last_heartbeat` and `continuous_uptime` in their local PostgreSQL State DB. Only cryptographically valid heartbeats update state.

**Grace Period Monitoring**  
If a node fails to send a heartbeat within 15 minutes (3 missed cycles), the system triggers a `ResetMaturity` event, resetting its uptime counter to zero. The node returns to `"Pending"` status and must restart the 30-day maturity clock.

**State Recovery After Downtime (Catch-up Mechanism)**  
If a node goes offline for longer than the grace period (e.g., 2 hours), upon restart it must:
- Reconnect to peers via the `internal/p2p` layer  
- Synchronize missing blocks from the network via `internal/blockchain`  
- Reconstruct the latest chain state, including:
  - Re-Pool balance  
  - Validator eligibility set  
  - Latest block height and hash  
- Resume heartbeat validation using the restored state  

During this process, the node is considered out-of-date and is not eligible for validation until synchronization completes. The `internal/sync` package handles both the block download (`downloader.go`) and canonical chain enforcement (`reconciler.go`).

---

### C. The Consensus Loop (Block Production)

**Validator Ranking**  
Every 10 minutes, the `validator.go` engine queries the State DB to identify the top 10% of nodes with the longest continuous uptime. Only nodes with `"Valid"` status and a completed 30-day maturity period are included in the ranking query.

**Pseudo-Random Selection**  
Using the previous block's hash as a seed, the network deterministically selects one validator from this elite pool. This selection is verifiable by all nodes using the same seed and the same ranked set, ensuring consensus on who the expected proposer is.

**Block Assembly**  
The selected validator:
- Pulls pending transactions from the tx-pool  
- Calculates the 0.05% transaction fees  
- Constructs a new block with a signed header containing the previous block hash, Merkle root of transactions, timestamp, and validator NodeID  

**Finality**  
The block is broadcasted, verified by peers, and the fees are moved into the Re-Pool (Reward Pool). A block is considered final once it has been validated and appended to the canonical chain by the majority of peers.

**Fork Resolution and Chain Consistency**  
In the event that multiple validators produce competing blocks at similar times, ChronoChain resolves conflicts using a deterministic chain selection rule:

- The network follows a **Longest Chain Rule** (or highest cumulative validity rule)  
- Nodes compare competing chains and adopt the canonical chain with the greatest length or weight  
- Orphaned blocks are discarded from the active chain view  

To maintain consistency:
- The PostgreSQL State DB is only updated after block validation against the accepted canonical chain  
- Any temporary divergence is reconciled during block synchronization  
- State transitions remain strictly derived from finalized blocks  

---

## 3. The Economic Engine (Re-Pool & Tokenomics)

ChronoChain treats rewards as a collective pool rather than instant distribution. This design smooths out volatility in fee income and ensures nodes are rewarded for sustained contribution rather than lucky timing.

```mermaid
pie title Re-Pool Distribution (every 30 days)
    "Party Reward (all Valid nodes, pro-rata)" : 90
    "Elder Reward (top 10% uptime nodes)" : 10
```

### Reward Accumulation

The Re-Pool collects:

**Transaction Fees**  
0.05% from every transfer. Fees are accumulated in the Re-Pool immediately upon block finalization.

**Bonus Inflation**  
+1,000 tokens every 100 days. This bonus is injected directly into the Re-Pool and does not affect circulating supply outside the reward mechanism.

**Emission Decay**  
The 100-day bonus decreases by 5% every 300 days, ensuring the network reaches a stable, low-inflation state over time. At steady state (after several years), the Re-Pool is sustained almost entirely by transaction fees, making the network economically self-sufficient.

> **Example decay schedule:**  
> - Day 0–299: +1,000 tokens per 100 days  
> - Day 300–599: +950 tokens per 100 days  
> - Day 600–899: +902.5 tokens per 100 days  
> - Asymptotically approaches zero inflation

---

### The 30-Day Distribution

Every 30 days, the `calculator.go` service executes the distribution logic. The distribution snapshot is taken from the State DB at the moment the distribution cycle triggers, using the current `continuous_uptime` and `status` values for all nodes.

**Elder Reward (10%)**  
Shared equally among the top 10% of nodes by continuous uptime (the "Elders"). If the node count does not divide evenly, the Elder tier is rounded down and the remainder rolls into the Party pool for that cycle.

**Party Reward (90%)**  
Shared pro-rata among all nodes that have maintained `"Valid"` status for more than 30 days. Pro-rata weight is proportional to each node's `continuous_uptime` at snapshot time.

**Dust Management**  
All calculations use `math/big`. Any remainder from integer division is rolled over to the next month's Re-Pool to ensure zero balance leakage. No tokens are burned or lost during distribution.

---

## 4. Technical Implementation & Performance

### Why Go and PostgreSQL

For a blockchain focused on uptime, concurrency and state recovery are mandatory.

**Concurrency**  
Go's goroutines allow the node to handle thousands of incoming P2P heartbeats in parallel without blocking the consensus thread. Channels are used for safe communication between the heartbeat processor, the uptime tracker, and the consensus engine.

**State Database (PostgreSQL)**  
While the blockchain acts as the ledger of record, PostgreSQL enables O(1) uptime lookups. This avoids sync lag issues where calculating node rewards would otherwise require scanning large historical datasets. Indexed queries on `node_id` and `continuous_uptime` keep ranking operations fast regardless of network size.

**Persistent Storage**  
If a node crashes, the `internal/storage` layer ensures it can resume heartbeat validation immediately upon restart using the last known state. PostgreSQL's WAL (Write-Ahead Logging) guarantees that committed state is durable even during unclean shutdowns.

---

### Messaging Protocol (P2P Layer)

The `internal/p2p` module is responsible for asynchronous network-wide communication using libp2p GossipSub.

It handles three primary message classes:

**Heartbeat Propagation**  
- Broadcast and verification of uptime signals across peers  
- Invalid or duplicate heartbeats are discarded before State DB write  

**Transaction Propagation (Mempool Sync)**  
- Distribution of newly created transactions  
- Ensures mempool consistency across nodes before block inclusion  

**Block Propagation**  
- Dissemination of newly produced blocks  
- Triggers validation and chain update across the network  

All messages are propagated asynchronously, ensuring low-latency distribution without blocking node execution.

---

### Data Flow Architecture

**Ingress**  
- Transactions enter the system via `api/` or P2P  
- Transactions are validated by `mempool/validator.go` and inserted into the tx-pool  

**Verification**  
- `internal/node` continuously processes incoming heartbeat messages  
- Updates uptime rankings in PostgreSQL in near real-time  

**Egress**  
- Selected validators:
  - Pull transactions from the tx-pool  
  - Construct and sign blocks via `pkg/crypto`  
  - Broadcast blocks to the network via P2P  

---

### Storage Schema (State DB)

ChronoChain uses a relational schema defined in `migrations/` to maintain node and uptime state.

**nodes**

| Column | Type | Description |
|---|---|---|
| `node_id` | `TEXT PRIMARY KEY` | Derived from Ed25519 public key |
| `public_key` | `TEXT NOT NULL` | Raw Ed25519 public key (hex-encoded) |
| `stake_amount` | `BIGINT NOT NULL` | Locked token amount (min 100) |
| `status` | `TEXT NOT NULL` | `pending` or `valid` |
| `maturity_start` | `TIMESTAMP NOT NULL` | Timestamp when maturity clock started |
| `continuous_uptime` | `BIGINT NOT NULL` | Total unbroken uptime in seconds |
| `last_heartbeat` | `TIMESTAMP` | Timestamp of most recently verified heartbeat |
| `registered_at` | `TIMESTAMP NOT NULL` | Timestamp of `RegisterNode` transaction |

**heartbeats**

| Column | Type | Description |
|---|---|---|
| `id` | `BIGSERIAL PRIMARY KEY` | Auto-incrementing row ID |
| `node_id` | `TEXT NOT NULL` | Foreign key → `nodes.node_id` |
| `timestamp` | `TIMESTAMP NOT NULL` | Heartbeat emission time (from payload) |
| `signature` | `TEXT NOT NULL` | Ed25519 signature of the heartbeat payload |
| `received_at` | `TIMESTAMP NOT NULL` | Time the peer recorded the heartbeat |

The heartbeat table provides a verifiable audit trail, enabling independent validation of uptime claims. Entries are append-only; no heartbeat record is modified or deleted after insertion.

---

## 5. Security Considerations

**Sybil Resistance**  
The combination of an economic stake (100 tokens) and a time-based barrier (30 days) makes large-scale node attacks expensive and slow to execute. An adversary attempting to dominate the validator pool must lock capital for extended periods, raising the cost of attack proportionally to the target share of validation rights.

**Tamper-Proof State**  
Heartbeat logs are cross-verified by peers through GossipSub. A single node cannot falsify its uptime against the consensus of the network. Each heartbeat payload includes `LastBlockHash`, anchoring the claim to a specific point in the chain's history and preventing replay of old heartbeats.

**Validator Collusion**  
The top 10% validator pool narrows the set of block producers. If a subset of Elders coordinate to censor transactions or manipulate ordering, the network relies on the deterministic pseudo-random selection (seeded by the previous block hash) to make targeted collusion unpredictable across consecutive rounds. Future versions may introduce VRF-based selection for stronger unpredictability guarantees.

**Long-Range Attacks**  
Because validator eligibility is time-gated (30-day maturity + continuous uptime), an attacker cannot cheaply acquire old keys and rewrite history. Re-building a competing chain from a fork point would require re-demonstrating uptime for every node in the alternative history — a computationally and temporally infeasible task.

**Nothing-at-Stake**  
Validators who produce competing blocks on multiple forks gain no advantage in ChronoChain. The pseudo-random selection is deterministic given the same seed, so only one node is the designated proposer per round. Peers will reject blocks from non-designated proposers. Stake-slashing for equivocation is planned for a future protocol version.

---

## 6. Glossary

| Term | Definition |
|---|---|
| **PoU** | Proof of Uptime — the consensus mechanism rewarding verified node availability |
| **Heartbeat** | A cryptographically signed payload emitted every 5 minutes to prove node liveness |
| **Maturity Period** | The mandatory 30-day continuous uptime window before a node earns rewards |
| **ResetMaturity** | An event triggered when a node misses 3 consecutive heartbeat cycles, resetting its uptime counter |
| **Re-Pool** | The collective reward pool funded by transaction fees and bonus inflation |
| **Elder** | A node in the top 10% of continuous uptime, eligible for enhanced Elder Rewards |
| **Valid** | Node status indicating active participation with no missed grace periods |
| **Pending** | Node status during the 30-day maturity window or after a ResetMaturity event |
| **Catch-up** | The synchronization process a node performs after recovering from downtime |
| **Grace Period** | The 15-minute window (3 missed cycles) before a missed heartbeat triggers ResetMaturity |
| **GossipSub** | The libp2p pub/sub protocol used for P2P message propagation in ChronoChain |
| **Canonical Chain** | The accepted main chain selected via the Longest Chain Rule during fork resolution |

---

# Project Structure

```text
chronochain/
├── cmd/
│   ├── chrononode/                 # Full node entry point (daemon/service)
│   │   └── main.go                 # Bootstrap: config, DB, P2P, consensus loops
│   └── chronocli/                  # CLI tool (wallet, tx submission, queries)
│       └── main.go
├── internal/                       # Private core logic (non-importable externally)
│   ├── config/                     # Centralized configuration management
│   │   └── config.go               # Heartbeat interval, grace period, consensus timing
│   ├── blockchain/                 # Core blockchain domain
│   │   ├── core/                   # Fundamental data structures
│   │   │   └── block.go            # Block, header, hashing (SHA-256)
│   │   ├── chain/                  # Chain state & validation
│   │   │   └── chain.go            # Block validation, chain extension, canonical chain
│   │   └── consensus/              # Proof of Uptime (PoU) engine
│   │       └── validator.go        # Validator ranking & selection logic
│   ├── uptime/                     # Proof of Uptime subsystem
│   │   ├── heartbeat.go            # Heartbeat creation & signature verification
│   │   └── status.go               # Uptime tracking, maturity, eligibility rules
│   ├── mempool/                    # Transaction pool management
│   │   ├── pool.go                 # In-memory transaction storage
│   │   └── validator.go            # Transaction validation before inclusion in blocks
│   ├── p2p/                        # Networking layer (libp2p)
│   │   ├── host.go                 # Peer initialization & discovery
│   │   ├── pubsub.go               # GossipSub setup and topic management
│   │   └── topics/                 # Message-specific handlers
│   │       ├── heartbeat.go        # Heartbeat propagation
│   │       ├── transaction.go      # Mempool synchronization
│   │       └── block.go            # Block propagation
│   ├── sync/                       # State synchronization & fork handling
│   │   ├── downloader.go           # Block sync from peers (catch-up mechanism)
│   │   └── reconciler.go           # Fork resolution, canonical chain enforcement
│   ├── reward/                     # Economic engine (Re-Pool)
│   │   ├── pool.go                 # Fee accumulation and bonus inflation
│   │   └── calculator.go           # Reward distribution (Elder / Party logic)
│   ├── storage/                    # Persistence layer (PostgreSQL)
│   │   ├── postgres/               # Database client implementation
│   │   │   └── client.go
│   │   └── repository/             # Domain-specific repositories
│   │       ├── node_repo.go        # Node state (stake, status, maturity)
│   │       ├── heartbeat_repo.go   # Heartbeat logs (audit trail)
│   │       └── block_repo.go       # Block storage & retrieval
│   └── api/                        # Optional monitoring / external interface
│       ├── server.go               # REST/gRPC server initialization
│       └── handlers/               # API handlers (network stats, node info)
├── pkg/                            # Public/shared libraries
│   ├── crypto/                     # Ed25519/ECDSA signing & verification
│   └── types/                      # Core primitives (Transaction, Address, BigInt)
├── api/                            # API specifications (OpenAPI / Swagger)
│   └── openapi.yaml
├── migrations/                     # PostgreSQL schema migrations
│   └── 000001_init_schema.sql
├── scripts/                        # Automation (build, docker, deployment)
│   └── docker-compose.yml
├── tests/                          # Integration and end-to-end tests
├── .env.example                    # Environment variable template
├── .gitignore
├── go.mod                          # Go module definition
├── go.sum
├── README.md                       # Project overview and usage guide
└── WHITEPAPER.md                   # Full technical specification (PoU)
```