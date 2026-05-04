# ChronoChain – Blockchain Proof of Uptime (PoU)

**Dirancang oleh:** kycaine  
**Technical Stack:** Go (Golang), PostgreSQL (State DB), libp2p (P2P Networking)

---

## 1. Ringkasan Eksekutif

ChronoChain adalah protokol terdesentralisasi yang memperkenalkan mekanisme konsensus **Proof of Uptime (PoU)**. Berbeda dengan Proof of Work (PoW) yang boros secara komputasional, atau Proof of Stake (PoS) yang cenderung menguntungkan konsentrasi modal, ChronoChain memberikan insentif kepada node berdasarkan keandalan jaringan dan stabilitas jangka panjang.

Node mendapatkan reward berdasarkan lamanya waktu operasional yang telah terverifikasi, diautentikasi melalui sinyal heartbeat kriptografis. Hal ini menciptakan ekosistem di mana node yang paling konsisten tersedia — bukan yang paling kuat atau terkaya — yang diberi reward dan dipercaya untuk memproduksi blok.

ChronoChain dirancang untuk kasus penggunaan di mana uptime jaringan dan distribusi geografis lebih penting daripada throughput mentah: layanan tingkat infrastruktur, monitoring terdesentralisasi, dan protokol koordinasi jangka panjang.

---

## 2. Alur Sistem End-to-End

Untuk memahami siklus hidup jaringan ChronoChain, seorang engineer perlu memvisualisasikan tiga loop utama yang berjalan secara bersamaan.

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

### A. The Onboarding Loop (Registrasi Node)

**Stake Locking**  
Pengguna memulai transaksi `RegisterNode`, mengunci minimal 100 token. Stake ditahan sampai node secara sukarela melakukan deregistrasi atau terkena slash akibat pelanggaran protokol.

**Identity Generation**  
Node menghasilkan `NodeID` unik berdasarkan Ed25519 public key-nya. Key ini juga digunakan untuk menandatangani semua heartbeat payload berikutnya, membangun tautan kriptografis antara identitas dan klaim uptime.

**The Maturity Clock**  
Node masuk ke status `"Pending"`. Layanan internal `status.go` mulai melacak Maturity Period selama 30 hari. Selama periode ini, node berpartisipasi dalam heartbeat loop tetapi belum memenuhi syarat untuk mendapatkan reward atau dipilih sebagai validator. Maturity clock akan direset ke nol jika event `ResetMaturity` terpicu.

---

### B. The Heartbeat Loop (Verifikasi Uptime)

**Signal Emission**  
Setiap 5 menit, node menandatangani heartbeat payload yang berisi:
- Timestamp  
- NodeID  
- LastBlockHash  

Payload ditandatangani menggunakan Ed25519 private key node, menghasilkan tanda tangan deterministik yang dapat diverifikasi oleh peer tanpa koordinasi tambahan.

**P2P Propagation**  
Sinyal disiarkan melalui libp2p GossipSub. Topologi mesh GossipSub memastikan sinyal menjangkau sebagian besar jaringan dalam hitungan detik, bahkan dalam kondisi konektivitas parsial.

**State Persistence**  
Node peer menerima sinyal, memverifikasi tanda tangan melalui `pkg/crypto`, dan memperbarui `last_heartbeat` serta `continuous_uptime` pengirim di State DB PostgreSQL lokal mereka. Hanya heartbeat yang valid secara kriptografis yang dapat memperbarui state.

**Grace Period Monitoring**  
Jika node gagal mengirim heartbeat dalam 15 menit (3 siklus yang terlewat), sistem memicu event `ResetMaturity`, mereset uptime counter ke nol. Node kembali ke status `"Pending"` dan harus memulai ulang maturity clock 30 hari.

**State Recovery After Downtime (Catch-up Mechanism)**  
Jika node offline lebih lama dari grace period (misalnya, 2 jam), saat restart node harus:
- Menyambung kembali ke peer melalui layer `internal/p2p`  
- Menyinkronkan blok yang hilang dari jaringan melalui `internal/blockchain`  
- Merekonstruksi state chain terbaru, termasuk:
  - Saldo Re-Pool  
  - Set kelayakan validator  
  - Block height dan hash terbaru  
- Melanjutkan validasi heartbeat menggunakan state yang telah dipulihkan  

Selama proses ini, node dianggap out-of-date dan tidak memenuhi syarat untuk validasi sampai sinkronisasi selesai. Package `internal/sync` menangani unduhan blok (`downloader.go`) maupun penegakan canonical chain (`reconciler.go`).

---

### C. The Consensus Loop (Produksi Blok)

**Validator Ranking**  
Setiap 10 menit, engine `validator.go` melakukan query ke State DB untuk mengidentifikasi 10% node teratas dengan continuous uptime terpanjang. Hanya node berstatus `"Valid"` dan telah menyelesaikan maturity period 30 hari yang diikutsertakan dalam query ranking.

**Pseudo-Random Selection**  
Menggunakan hash blok sebelumnya sebagai seed, jaringan secara deterministik memilih satu validator dari pool elite ini. Pemilihan ini dapat diverifikasi oleh semua node menggunakan seed yang sama dan ranked set yang sama, memastikan konsensus tentang siapa proposer yang diharapkan.

**Block Assembly**  
Validator yang terpilih:
- Mengambil transaksi yang tertunda dari tx-pool  
- Menghitung biaya transaksi sebesar 0.05%  
- Membangun blok baru dengan header bertanda tangan yang berisi hash blok sebelumnya, Merkle root dari transaksi, timestamp, dan NodeID validator  

**Finality**  
Blok disiarkan, diverifikasi oleh peer, dan biaya dipindahkan ke Re-Pool (Reward Pool). Sebuah blok dianggap final setelah divalidasi dan ditambahkan ke canonical chain oleh mayoritas peer.

**Fork Resolution dan Chain Consistency**  
Dalam kondisi di mana beberapa validator memproduksi blok yang bersaing dalam waktu yang hampir bersamaan, ChronoChain menyelesaikan konflik menggunakan aturan pemilihan chain deterministik:

- Jaringan mengikuti **Longest Chain Rule** (atau aturan cumulative validity tertinggi)  
- Node membandingkan chain yang bersaing dan mengadopsi canonical chain dengan panjang atau bobot terbesar  
- Orphaned block dibuang dari tampilan chain aktif  

Untuk menjaga konsistensi:
- State DB PostgreSQL hanya diperbarui setelah validasi blok terhadap canonical chain yang diterima  
- Setiap divergensi sementara direkonsiliasi selama sinkronisasi blok  
- Transisi state tetap sepenuhnya berasal dari blok yang telah difinalisasi  

---

## 3. Mesin Ekonomi (Re-Pool & Tokenomics)

ChronoChain memperlakukan reward sebagai pool kolektif, bukan distribusi instan. Desain ini meratakan volatilitas pendapatan biaya dan memastikan node diberi reward atas kontribusi yang berkelanjutan, bukan sekadar keberuntungan waktu.

```mermaid
pie title Re-Pool Distribution (every 30 days)
    "Party Reward (all Valid nodes, pro-rata)" : 90
    "Elder Reward (top 10% uptime nodes)" : 10
```

### Akumulasi Reward

Re-Pool mengumpulkan:

**Transaction Fees**  
0.05% dari setiap transfer. Biaya diakumulasikan ke Re-Pool segera setelah block finalization.

**Bonus Inflation**  
+1.000 token setiap 100 hari. Bonus ini diinjeksikan langsung ke Re-Pool dan tidak mempengaruhi pasokan yang beredar di luar mekanisme reward.

**Emission Decay**  
Bonus 100 hari berkurang sebesar 5% setiap 300 hari, memastikan jaringan mencapai kondisi inflasi rendah yang stabil seiring waktu. Pada kondisi steady state (setelah beberapa tahun), Re-Pool hampir seluruhnya ditopang oleh biaya transaksi, menjadikan jaringan mandiri secara ekonomi.

> **Contoh jadwal decay:**  
> - Hari 0–299: +1.000 token per 100 hari  
> - Hari 300–599: +950 token per 100 hari  
> - Hari 600–899: +902,5 token per 100 hari  
> - Secara asimtotis mendekati nol inflasi

---

### Distribusi 30 Hari

Setiap 30 hari, layanan `calculator.go` menjalankan logika distribusi. Snapshot distribusi diambil dari State DB pada saat siklus distribusi terpicu, menggunakan nilai `continuous_uptime` dan `status` terkini untuk semua node.

**Elder Reward (10%)**  
Dibagi rata di antara 10% node teratas berdasarkan continuous uptime (para "Elder"). Jika jumlah node tidak habis dibagi secara merata, tier Elder dibulatkan ke bawah dan sisanya masuk ke pool Party untuk siklus tersebut.

**Party Reward (90%)**  
Dibagi secara pro-rata di antara semua node yang telah mempertahankan status `"Valid"` selama lebih dari 30 hari. Bobot pro-rata proporsional dengan `continuous_uptime` masing-masing node pada waktu snapshot.

**Dust Management**  
Semua kalkulasi menggunakan `math/big`. Sisa hasil pembagian integer dirollover ke Re-Pool bulan berikutnya untuk memastikan tidak ada kebocoran saldo. Tidak ada token yang dibakar atau hilang selama distribusi.

---

## 4. Implementasi Teknis & Performa

### Mengapa Go dan PostgreSQL

Untuk blockchain yang berfokus pada uptime, konkurensi dan pemulihan state adalah hal yang wajib.

**Concurrency**  
Goroutine Go memungkinkan node menangani ribuan heartbeat P2P yang masuk secara paralel tanpa memblokir thread konsensus. Channel digunakan untuk komunikasi yang aman antara heartbeat processor, uptime tracker, dan consensus engine.

**State Database (PostgreSQL)**  
Sementara blockchain bertindak sebagai ledger of record, PostgreSQL memungkinkan lookup uptime dengan kompleksitas O(1). Ini menghindari masalah sync lag di mana kalkulasi reward node seharusnya membutuhkan pemindaian dataset historis yang besar. Query terindeks pada `node_id` dan `continuous_uptime` menjaga operasi ranking tetap cepat terlepas dari ukuran jaringan.

**Persistent Storage**  
Jika node crash, layer `internal/storage` memastikan node dapat melanjutkan validasi heartbeat segera setelah restart menggunakan state terakhir yang diketahui. WAL (Write-Ahead Logging) PostgreSQL menjamin bahwa state yang telah di-commit bersifat durable bahkan saat terjadi shutdown tidak normal.

---

### Messaging Protocol (P2P Layer)

Modul `internal/p2p` bertanggung jawab atas komunikasi jaringan asinkron menggunakan libp2p GossipSub.

Modul ini menangani tiga kelas pesan utama:

**Heartbeat Propagation**  
- Siaran dan verifikasi sinyal uptime ke seluruh peer  
- Heartbeat yang tidak valid atau duplikat dibuang sebelum penulisan ke State DB  

**Transaction Propagation (Mempool Sync)**  
- Distribusi transaksi yang baru dibuat  
- Memastikan konsistensi mempool di seluruh node sebelum dimasukkan ke dalam blok  

**Block Propagation**  
- Penyebaran blok yang baru diproduksi  
- Memicu validasi dan pembaruan chain di seluruh jaringan  

Semua pesan disebarkan secara asinkron, memastikan distribusi latensi rendah tanpa memblokir eksekusi node.

---

### Arsitektur Alur Data

**Ingress**  
- Transaksi masuk ke sistem melalui `api/` atau P2P  
- Transaksi divalidasi oleh `mempool/validator.go` dan dimasukkan ke tx-pool  

**Verification**  
- `internal/node` terus-menerus memproses pesan heartbeat yang masuk  
- Memperbarui ranking uptime di PostgreSQL secara mendekati real-time  

**Egress**  
- Validator yang terpilih:
  - Mengambil transaksi dari tx-pool  
  - Membangun dan menandatangani blok melalui `pkg/crypto`  
  - Menyiarkan blok ke jaringan melalui P2P  

---

### Storage Schema (State DB)

ChronoChain menggunakan skema relasional yang didefinisikan di `migrations/` untuk mempertahankan state node dan uptime.

**nodes**

| Kolom | Tipe | Keterangan |
|---|---|---|
| `node_id` | `TEXT PRIMARY KEY` | Diturunkan dari Ed25519 public key |
| `public_key` | `TEXT NOT NULL` | Ed25519 public key mentah (hex-encoded) |
| `stake_amount` | `BIGINT NOT NULL` | Jumlah token yang dikunci (min 100) |
| `status` | `TEXT NOT NULL` | `pending` atau `valid` |
| `maturity_start` | `TIMESTAMP NOT NULL` | Timestamp saat maturity clock dimulai |
| `continuous_uptime` | `BIGINT NOT NULL` | Total uptime tanpa jeda dalam detik |
| `last_heartbeat` | `TIMESTAMP` | Timestamp heartbeat terverifikasi terakhir |
| `registered_at` | `TIMESTAMP NOT NULL` | Timestamp transaksi `RegisterNode` |

**heartbeats**

| Kolom | Tipe | Keterangan |
|---|---|---|
| `id` | `BIGSERIAL PRIMARY KEY` | ID baris auto-increment |
| `node_id` | `TEXT NOT NULL` | Foreign key → `nodes.node_id` |
| `timestamp` | `TIMESTAMP NOT NULL` | Waktu emisi heartbeat (dari payload) |
| `signature` | `TEXT NOT NULL` | Tanda tangan Ed25519 dari heartbeat payload |
| `received_at` | `TIMESTAMP NOT NULL` | Waktu peer mencatat heartbeat |

Tabel heartbeat menyediakan jejak audit yang dapat diverifikasi, memungkinkan validasi independen atas klaim uptime. Entri bersifat append-only; tidak ada record heartbeat yang dimodifikasi atau dihapus setelah diinsersi.

---

## 5. Pertimbangan Keamanan

**Sybil Resistance**  
Kombinasi antara stake ekonomi (100 token) dan hambatan berbasis waktu (30 hari) membuat serangan node berskala besar menjadi mahal dan lambat untuk dieksekusi. Penyerang yang mencoba mendominasi validator pool harus mengunci modal dalam jangka waktu lama, meningkatkan biaya serangan secara proporsional terhadap target share hak validasi.

**Tamper-Proof State**  
Log heartbeat diverifikasi silang oleh peer melalui GossipSub. Satu node tidak dapat memalsukan uptimenya terhadap konsensus jaringan. Setiap heartbeat payload menyertakan `LastBlockHash`, yang mengaitkan klaim tersebut ke titik tertentu dalam riwayat chain dan mencegah replay heartbeat lama.

**Validator Collusion**  
Pool validator 10% teratas mempersempit set block producer. Jika sebagian Elder berkoordinasi untuk menyensor transaksi atau memanipulasi urutan, jaringan mengandalkan pseudo-random selection deterministik (yang di-seed oleh hash blok sebelumnya) untuk membuat kolusi yang ditargetkan menjadi tidak dapat diprediksi di setiap putaran berturut-turut. Versi mendatang dapat memperkenalkan pemilihan berbasis VRF untuk jaminan ketidakpastian yang lebih kuat.

**Long-Range Attacks**  
Karena kelayakan validator dibatasi oleh waktu (maturity 30 hari + continuous uptime), penyerang tidak dapat dengan murah mendapatkan key lama dan menulis ulang riwayat. Membangun ulang chain pesaing dari titik fork akan mengharuskan pembuktian ulang uptime untuk setiap node dalam riwayat alternatif tersebut — sebuah tugas yang tidak layak secara komputasional maupun temporal.

**Nothing-at-Stake**  
Validator yang memproduksi blok bersaing di beberapa fork tidak mendapat keuntungan di ChronoChain. Pseudo-random selection bersifat deterministik dengan seed yang sama, sehingga hanya satu node yang menjadi proposer yang ditunjuk per putaran. Peer akan menolak blok dari proposer yang tidak ditunjuk. Stake-slashing untuk equivocation direncanakan untuk versi protokol mendatang.

---

## 6. Glosarium

| Term | Definisi |
|---|---|
| **PoU** | Proof of Uptime — mekanisme konsensus yang memberi reward kepada node berdasarkan ketersediaan yang telah terverifikasi |
| **Heartbeat** | Payload bertanda tangan kriptografis yang dikirimkan setiap 5 menit untuk membuktikan bahwa node masih aktif |
| **Maturity Period** | Jendela waktu uptime berkelanjutan selama 30 hari yang wajib dipenuhi sebelum node berhak mendapatkan reward |
| **ResetMaturity** | Event yang terpicu ketika node melewatkan 3 siklus heartbeat berturut-turut, mereset uptime counter-nya |
| **Re-Pool** | Pool reward kolektif yang didanai oleh biaya transaksi dan bonus inflasi |
| **Elder** | Node yang berada di 10% teratas berdasarkan continuous uptime, berhak mendapatkan Elder Reward yang lebih tinggi |
| **Valid** | Status node yang menunjukkan partisipasi aktif tanpa grace period yang terlewat |
| **Pending** | Status node selama jendela maturity 30 hari atau setelah event ResetMaturity |
| **Catch-up** | Proses sinkronisasi yang dilakukan node setelah pulih dari downtime |
| **Grace Period** | Jendela waktu 15 menit (3 siklus yang terlewat) sebelum heartbeat yang terlewat memicu ResetMaturity |
| **GossipSub** | Protokol pub/sub libp2p yang digunakan untuk propagasi pesan P2P di ChronoChain |
| **Canonical Chain** | Chain utama yang diterima, dipilih melalui Longest Chain Rule saat terjadi fork resolution |

---

# Struktur Proyek

```text
chronochain/
├── cmd/
│   ├── chrononode/                 # Titik masuk full node (daemon/service)
│   │   └── main.go                 # Bootstrap: config, DB, P2P, consensus loops
│   └── chronocli/                  # Alat CLI (wallet, pengiriman tx, query)
│       └── main.go
├── internal/                       # Logika inti privat (tidak dapat diimpor dari luar)
│   ├── config/                     # Manajemen konfigurasi terpusat
│   │   └── config.go               # Interval heartbeat, grace period, timing konsensus
│   ├── blockchain/                 # Domain blockchain inti
│   │   ├── core/                   # Struktur data fundamental
│   │   │   └── block.go            # Block, header, hashing (SHA-256)
│   │   ├── chain/                  # State & validasi chain
│   │   │   └── chain.go            # Validasi blok, ekstensi chain, canonical chain
│   │   └── consensus/              # Engine Proof of Uptime (PoU)
│   │       └── validator.go        # Logika ranking & pemilihan validator
│   ├── uptime/                     # Subsistem Proof of Uptime
│   │   ├── heartbeat.go            # Pembuatan heartbeat & verifikasi tanda tangan
│   │   └── status.go               # Pelacakan uptime, maturity, aturan kelayakan
│   ├── mempool/                    # Manajemen transaction pool
│   │   ├── pool.go                 # Penyimpanan transaksi in-memory
│   │   └── validator.go            # Validasi transaksi sebelum dimasukkan ke blok
│   ├── p2p/                        # Layer jaringan (libp2p)
│   │   ├── host.go                 # Inisialisasi & penemuan peer
│   │   ├── pubsub.go               # Setup GossipSub dan manajemen topik
│   │   └── topics/                 # Handler pesan spesifik
│   │       ├── heartbeat.go        # Propagasi heartbeat
│   │       ├── transaction.go      # Sinkronisasi mempool
│   │       └── block.go            # Propagasi blok
│   ├── sync/                       # Sinkronisasi state & penanganan fork
│   │   ├── downloader.go           # Sinkronisasi blok dari peer (catch-up mechanism)
│   │   └── reconciler.go           # Fork resolution, penegakan canonical chain
│   ├── reward/                     # Mesin ekonomi (Re-Pool)
│   │   ├── pool.go                 # Akumulasi biaya dan bonus inflasi
│   │   └── calculator.go           # Distribusi reward (logika Elder / Party)
│   ├── storage/                    # Layer persistensi (PostgreSQL)
│   │   ├── postgres/               # Implementasi database client
│   │   │   └── client.go
│   │   └── repository/             # Repository per domain
│   │       ├── node_repo.go        # State node (stake, status, maturity)
│   │       ├── heartbeat_repo.go   # Log heartbeat (jejak audit)
│   │       └── block_repo.go       # Penyimpanan & pengambilan blok
│   └── api/                        # Antarmuka monitoring / eksternal opsional
│       ├── server.go               # Inisialisasi server REST/gRPC
│       └── handlers/               # Handler API (statistik jaringan, info node)
├── pkg/                            # Library publik/bersama
│   ├── crypto/                     # Penandatanganan & verifikasi Ed25519/ECDSA
│   └── types/                      # Primitif inti (Transaction, Address, BigInt)
├── api/                            # Spesifikasi API (OpenAPI / Swagger)
│   └── openapi.yaml
├── migrations/                     # Migrasi skema PostgreSQL
│   └── 000001_init_schema.sql
├── scripts/                        # Otomasi (build, docker, deployment)
│   └── docker-compose.yml
├── tests/                          # Pengujian integrasi dan end-to-end
├── .env.example                    # Template variabel environment
├── .gitignore
├── go.mod                          # Definisi modul Go
├── go.sum
├── README.md                       # Ikhtisar proyek dan panduan penggunaan
└── WHITEPAPER.md                   # Spesifikasi teknis lengkap (PoU)
```