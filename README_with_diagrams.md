# Identity Signal
### Face → Web → Blockchain

> **AI-powered face discovery with tamper-evident blockchain verification.**

Identity Signal is an end-to-end research and verification pipeline built for **HH Goa 2026 — Shortlisting Task 3**. It takes a face image, discovers visually matching content on the public web/social platforms through a genuine reverse-image search, verifies candidate faces using **ArcFace embeddings**, and creates a **SHA-256 fingerprint on the Polygon Amoy blockchain** so the discovered record can later be re-verified for tampering.

---

## Why Identity Signal?

The web is full of copies, reposts, profiles, screenshots, and re-used images — but finding a face across that web is only half the problem.

Identity Signal connects three layers:

```text
FACE
  ↓
RECOGNITION
  ↓
WEB DISCOVERY
  ↓
FACE VERIFICATION
  ↓
CRYPTOGRAPHIC FINGERPRINT
  ↓
BLOCKCHAIN
  ↓
RE-VERIFICATION
```

The result is not just:

> “We found a similar image.”

It is a traceable pipeline that shows:

- where the matching content was discovered
- how strongly the candidate face matched the input
- what data was used to create the fingerprint
- which blockchain transaction recorded that fingerprint
- whether the current local data still matches the on-chain record

---

## What It Does

### 01 — Detect the Face

The system uses **InsightFace** with the `buffalo_l` model and **ArcFace** to detect faces locally and generate a **512-dimensional face embedding**.

```text
Input Image
    ↓
Face Detection
    ↓
Bounding Box + Confidence
    ↓
512-D ArcFace Embedding
```

### 02 — Search the Web

The input image is temporarily uploaded to `catbox.moe` to obtain a public image URL.

That URL is sent to **Google Lens through SerpApi** for genuine reverse-image discovery.

The system parses results from Lens and ranks social platforms ahead of general web results.

### 03 — Verify Candidate Faces

Search results are treated as **candidates**, not proof.

For each candidate:

```text
Candidate Page
    ↓
Candidate Image
    ↓
Face Detection
    ↓
ArcFace Embedding
    ↓
Cosine Similarity
    ↓
Confidence Tier
```

This second verification layer reduces the risk of accepting a merely visually similar image as the same person.

### 04 — Create a Cryptographic Fingerprint

Once a matching result is found, the relevant data is converted into deterministic JSON and hashed using **SHA-256**.

The canonical payload contains fields such as:

```json
{
  "url": "matched page URL",
  "platform": "source domain",
  "title": "page title",
  "image_url": "matched image URL",
  "similarity": 0.8231
}
```

The resulting fingerprint is stored as a Solidity `bytes32` value.

### 05 — Anchor the Record on Blockchain

The fingerprint is registered in a Solidity smart contract deployed to **Polygon Amoy**.

The contract records:

- content hash
- registrant address
- timestamp
- block number
- existence state

### 06 — Re-Verify

The system reads the on-chain record and compares it with the locally calculated hash.

```text
Local Hash == On-Chain Hash
            ↓
         VERIFIED
```

If the hashes differ:

```text
Local Hash != On-Chain Hash
            ↓
          TAMPERED
```

---

# Architecture

```text
┌─────────────────────────────────────────────────────────────┐
│                         USER INTERFACE                       │
│                                                             │
│       Flask Web UI                 Rich CLI                  │
│           │                           │                      │
└───────────┼───────────────────────────┼──────────────────────┘
            │                           │
            └─────────────┬─────────────┘
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                       PIPELINE LAYER                        │
│                                                             │
│  01 Face Detection                                          │
│          ↓                                                  │
│  02 Embedding                                                │
│          ↓                                                  │
│  03 Google Lens Search                                       │
│          ↓                                                  │
│  04 Candidate Verification                                  │
│          ↓                                                  │
│  05 Blockchain Registration + Re-verification               │
└─────────────────────────────────────────────────────────────┘
            │
            ▼
┌─────────────────────────────────────────────────────────────┐
│                     EXTERNAL COMPONENTS                     │
│                                                             │
│  InsightFace      SerpApi / Google Lens      Polygon Amoy    │
│  catbox.moe       Candidate Websites        Smart Contract  │
└─────────────────────────────────────────────────────────────┘
```

---



---

# Data Flow

The complete system follows a linear verification pipeline with a candidate-verification loop:

```mermaid
flowchart LR
    A["Face Image"] --> B["01 · Face Detection"]
    B --> C["02 · ArcFace Embedding<br/>512-D Vector"]
    C --> D["03 · Reverse Image Search<br/>Google Lens / SerpApi"]
    D --> E["Candidate Results"]
    E --> F["04 · Candidate Verification"]
    F --> G{"Similarity ≥ Threshold?"}
    G -- "No" --> E
    G -- "Yes" --> H["Verified Match"]
    H --> I["Canonical Metadata"]
    I --> J["SHA-256 Fingerprint"]
    J --> K["05 · Polygon Amoy"]
    K --> L["Read On-Chain Record"]
    L --> M{"Local Hash = On-Chain Hash?"}
    M -- "Yes" --> N["VERIFIED"]
    M -- "No" --> O["TAMPERED"]
```

## Data Transformation

```text
┌────────────────────┐
│     Face Image     │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│ Face Detection     │
│ bbox + confidence  │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│ ArcFace Embedding  │
│ 512-D normalized   │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│ Google Lens Search │
│ visual candidates  │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│ Candidate Images   │
│ + source metadata  │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│ Face Verification  │
│ cosine similarity  │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│ Verified Match     │
│ URL / title /      │
│ platform / score   │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│ Canonical JSON     │
│ deterministic      │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│ SHA-256            │
│ fingerprint        │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│ Polygon Amoy       │
│ ContentRegistry    │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│ On-chain Hash      │
└─────────┬──────────┘
          │
          ▼
┌────────────────────┐
│ Local ↔ Chain      │
│ Comparison         │
└──────┬───────┬─────┘
       │       │
       ▼       ▼
   VERIFIED  TAMPERED
```

---

# System Architecture Graph

```mermaid
graph TB
    subgraph UI["USER INTERFACE"]
        WEB["Flask Web UI"]
        CLI["Rich CLI"]
    end

    subgraph PIPE["PIPELINE"]
        FD["Face Detector"]
        EMB["Embedding Normalizer"]
        SEARCH["Lens Searcher"]
        PARSE["Result Parser"]
        RANK["Candidate Ranking"]
        EXT["Content Extractor"]
        SIM["Similarity Engine"]
        CAN["Canonicalizer"]
        HASH["SHA-256 Hasher"]
        REG["Blockchain Registry"]
        VER["Blockchain Verifier"]
    end

    subgraph SERVICES["EXTERNAL SERVICES"]
        IF["InsightFace / ONNX"]
        CB["catbox.moe"]
        SA["SerpApi / Google Lens"]
        SITES["Candidate Websites<br/>& Social Platforms"]
        POLY["Polygon Amoy RPC"]
    end

    WEB --> FD
    CLI --> FD
    FD --> IF
    FD --> EMB
    EMB --> SEARCH
    SEARCH --> CB
    CB --> SA
    SA --> PARSE
    PARSE --> RANK
    RANK --> EXT
    EXT --> SITES
    EXT --> SIM
    SIM --> CAN
    CAN --> HASH
    HASH --> REG
    REG --> POLY
    POLY --> VER
    VER --> WEB
    VER --> CLI
```

---

# End-to-End Sequence

```mermaid
sequenceDiagram
    actor User
    participant UI as Web UI / CLI
    participant Face as InsightFace
    participant Host as catbox.moe
    participant Lens as SerpApi / Google Lens
    participant Sites as Candidate Sites
    participant Chain as Polygon Amoy

    User->>UI: Upload face image
    UI->>Face: Detect face
    Face-->>UI: bbox + confidence + embedding

    UI->>Host: Upload query image
    Host-->>UI: Public image URL

    UI->>Lens: Reverse-image search
    Lens-->>UI: Visual matches

    UI->>Sites: Fetch candidate image
    Sites-->>UI: Candidate image bytes

    UI->>Face: Detect candidate face(s)
    Face-->>UI: Candidate embedding(s)

    UI->>UI: Calculate cosine similarity
    UI->>UI: Select strongest verified match

    UI->>UI: Build canonical payload
    UI->>UI: SHA-256 fingerprint

    UI->>Chain: register(bytes32 hash)
    Chain-->>UI: Transaction receipt

    UI->>Chain: verify / getRecord(hash)
    Chain-->>UI: On-chain record

    UI->>UI: Compare local hash ↔ chain hash
    UI-->>User: Verified / Tampered
```

---

# Blockchain Verification Graph

```mermaid
flowchart TD
    A["Matched Post Metadata"] --> B["Canonical JSON"]
    B --> C["SHA-256"]
    C --> D["bytes32"]
    D --> E["ContentRegistry.register()"]
    E --> F["Polygon Amoy"]
    F --> G["On-chain Record"]
    G --> H["Re-compute Local Hash"]
    H --> I{"Hashes Equal?"}
    I -->|Yes| J["Verified Integrity"]
    I -->|No| K["Tampering Detected"]
```

The blockchain stores the **fingerprint**, not the original image. This keeps the integrity layer separate from the source data:

```text
SOURCE DATA
    │
    ├── URL
    ├── Platform
    ├── Title
    ├── Image URL
    └── Similarity
          │
          ▼
    CANONICAL JSON
          │
          ▼
      SHA-256
          │
          ▼
    BLOCKCHAIN
```

The blockchain therefore acts as the **integrity anchor**: it verifies that the fingerprint being checked matches the fingerprint that was registered. It does not, by itself, prove that the original web source was truthful.

---

# Pipeline State Diagram

```mermaid
stateDiagram-v2
    [*] --> Uploaded
    Uploaded --> FaceDetection
    FaceDetection --> Embedding
    Embedding --> WebSearch
    WebSearch --> Verification
    Verification --> Blockchain
    Blockchain --> ReVerification
    ReVerification --> Verified
    ReVerification --> Tampered

    FaceDetection --> Error
    Embedding --> Error
    WebSearch --> Error
    Verification --> Error
    Blockchain --> Error

    Verified --> [*]
    Tampered --> [*]
    Error --> [*]
```

The web interface surfaces these states through streamed events:

```text
step_started
      ↓
step_progress
      ↓
step_done
      ↓
...
      ↓
pipeline_done
```

---
# Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| Face Detection | InsightFace `buffalo_l` | Detect faces locally |
| Face Recognition | ArcFace | Generate 512-D face embeddings |
| ML Runtime | ONNX Runtime | CPU inference |
| Image Processing | OpenCV + Pillow | Image loading and processing |
| Web Discovery | Google Lens via SerpApi | Genuine reverse-image search |
| Temporary Image Hosting | catbox.moe | Public image URL for Lens |
| Similarity | Cosine Similarity | Candidate face comparison |
| Fingerprinting | SHA-256 | Deterministic content fingerprint |
| Blockchain | Polygon Amoy | Tamper-evident record |
| Smart Contract | Solidity 0.8.20 | Hash registration and verification |
| Blockchain Client | web3.py | Polygon interaction |
| Backend | Flask | Web API and streaming pipeline |
| Frontend | HTML + CSS + JavaScript | Interactive web experience |
| CLI | Rich | Terminal visualization |
| Testing | pytest | Automated unit tests |

---

# Project Structure

```text
hhgoa_t3/
│
├── app/
│   ├── face/
│   │   ├── detector.py
│   │   ├── embedder.py
│   │   └── similarity.py
│   │
│   ├── search/
│   │   ├── lens.py
│   │   ├── parser.py
│   │   └── ranking.py
│   │
│   ├── content/
│   │   ├── extractor.py
│   │   ├── canonicalizer.py
│   │   ├── hashing.py
│   │   └── perceptual.py
│   │
│   ├── blockchain/
│   │   ├── client.py
│   │   ├── registry.py
│   │   └── verifier.py
│   │
│   ├── web/
│   │   ├── routes.py
│   │   ├── pipeline.py
│   │   ├── templates/
│   │   │   └── index.html
│   │   └── static/
│   │       ├── js/app.js
│   │       └── css/style.css
│   │
│   ├── cli/
│   │   └── display.py
│   │
│   ├── config.py
│   └── main.py
│
├── contracts/
│   ├── ContentRegistry.sol
│   ├── abi.json
│   └── bytecode.hex
│
├── scripts/
│   ├── deploy.py
│   └── test_diagnostics.py
│
├── tests/
│   ├── test_hashing.py
│   ├── test_face.py
│   ├── test_search.py
│   └── test_blockchain.py
│
├── samples/
├── uploads/
├── run_web.py
├── start.bat
├── requirements.txt
├── .env.example
└── README.md
```

---

# Getting Started

## 1. Clone the repository

```bash
git clone https://github.com/<YOUR_USERNAME>/<YOUR_REPOSITORY>.git
cd <YOUR_REPOSITORY>
```

## 2. Create a virtual environment

### Windows

```bash
python -m venv .venv
.venv\Scripts\activate
```

### macOS / Linux

```bash
python3 -m venv .venv
source .venv/bin/activate
```

## 3. Install dependencies

```bash
pip install -r requirements.txt
```

On the first run, InsightFace may download the required model files.

---

# Environment Configuration

Create a `.env` file in the project root:

```env
SERPAPI_KEY=your_serpapi_key_here

PRIVATE_KEY=your_polygon_wallet_private_key
CONTRACT_ADDRESS=0x082F1e254E3E68fd6b15Df24642607dfCEc47252

POLYGON_RPC_URL=https://rpc-amoy.polygon.technology
CHAIN_ID=80002

FACE_MATCH_THRESHOLD=0.40
PROBABLE_MATCH_THRESHOLD=0.30

MAX_CANDIDATES=30
MAX_CANDIDATES_TO_VERIFY=12
SEARCH_TIMEOUT=30
```

### Credentials

You need:

1. A SerpApi key for Google Lens searches.
2. A Polygon Amoy wallet private key for blockchain transactions.
3. Testnet POL for gas.
4. The deployed contract address, or your own deployment.

**Never commit `.env` or a private key to GitHub.**

---

# Run the Web Application

```bash
python run_web.py
```

Then open:

```text
http://127.0.0.1:5000
```

The web interface provides:

- image upload / drag and drop
- live five-stage pipeline progress
- face detection results
- embedding information
- web search candidates
- face similarity verification
- blockchain registration
- on-chain verification
- optional tamper demonstration

The frontend consumes the Flask pipeline through streamed **Server-Sent Events (SSE)**.

---

# Run from the CLI

## Standard run

```bash
python -m app.main --image samples/test.jpg
```

## With custom threshold

```bash
python -m app.main \
    --image samples/test.jpg \
    --threshold 0.60
```

## Skip blockchain

```bash
python -m app.main \
    --image samples/test.jpg \
    --skip-blockchain
```

## Offline demonstration

Mock search results can be used without a live SerpApi request:

```bash
python -m app.main \
    --image samples/test.jpg \
    --mock-search \
    --skip-blockchain \
    --tamper-demo
```

## Verbose mode

```bash
python -m app.main \
    --image samples/test.jpg \
    --verbose
```

---

# CLI Options

| Option | Description |
|---|---|
| `--image` | Input face image |
| `--threshold` | High-confidence face match threshold |
| `--probable-threshold` | Probable match threshold |
| `--strict` | Disable probable-match fallback |
| `--skip-blockchain` | Skip blockchain registration |
| `--tamper-demo` | Demonstrate hash tampering detection |
| `--max-verify` | Maximum candidates to verify |
| `--verbose` / `-v` | Enable verbose output |
| `--mock-search` | Use local/mock search results |

---

# API

## `GET /`

Serves the web interface.

## `GET /api/health`

Health check:

```json
{
  "status": "ok"
}
```

## `POST /api/analyze`

Main analysis endpoint.

### Form data

| Field | Type | Required |
|---|---|---|
| `image` | File | Yes |
| `tamper_demo` | `true` / `false` | No |
| `skip_blockchain` | `true` / `false` | No |
| `mock_search` | `true` / `false` | No |
| `threshold` | Float | No |

The response contains the pipeline state for:

```text
face_detection
embedding
web_search
verification
blockchain
```

---

# Live Pipeline

The web interface streams progress events so users can see the system working instead of waiting on a blank loading screen.

```text
step_started
      ↓
step_progress
      ↓
step_done
      ↓
...
      ↓
pipeline_done
```

This makes the end-to-end process directly observable during demonstrations.

---

# Face Matching

The system uses cosine similarity between normalized ArcFace embeddings.

```text
               query embedding
                      │
                      │
                      ▼
               cosine similarity
                      ▲
                      │
               candidate embedding
```

The project defines three confidence tiers:

| Tier | Meaning |
|---|---|
| HIGH | Meets the configured high-confidence threshold |
| PROBABLE | Meets the configured probable-match threshold |
| UNMATCHED | Below the probable threshold |

Thresholds are configurable through environment variables and CLI arguments.

> **Important:** similarity thresholds are application-specific. They should be validated against real same-person and different-person examples before being treated as a definitive identity guarantee.

---

# Search Strategy

Search results are not accepted blindly.

The search layer:

1. uploads the query image to obtain a public URL
2. calls Google Lens through SerpApi
3. parses visual/exact/knowledge results
4. deduplicates candidate URLs
5. prioritizes social platforms
6. downloads candidate images
7. re-detects faces
8. compares candidate embeddings to the query embedding
9. selects the strongest verified candidate

Supported social-platform prioritization includes:

```text
Instagram
Facebook
X / Twitter
LinkedIn
Threads
TikTok
YouTube
Pinterest
```

---

# Blockchain Design

## Smart Contract

`contracts/ContentRegistry.sol`

The contract stores a `Record` for each fingerprint:

```solidity
struct Record {
    bytes32 hash;
    address registrant;
    uint256 timestamp;
    uint256 blockNumber;
    bool exists;
}
```

### Functions

```solidity
register(bytes32 contentHash)
```

Registers a fingerprint.

```solidity
verify(bytes32 contentHash)
```

Checks whether a fingerprint exists on-chain.

```solidity
getRecord(bytes32 contentHash)
```

Returns the stored record.

```solidity
totalRecords()
```

Returns the number of registered records.

---

# Deployed Contract

The project documentation specifies the following Polygon Amoy deployment:

```text
Contract:
0x082F1e254E3E68fd6b15Df24642607dfCEc47252

Network:
Polygon Amoy

Chain ID:
80002
```

Explorer:

```text
https://amoy.polygonscan.com/address/0x082F1e254E3E68fd6b15Df24642607dfCEc47252
```

---

# Cryptographic Integrity

The blockchain does **not** store the original image.

Instead, the system creates a deterministic fingerprint.

```text
Matched Data
     ↓
Canonical JSON
     ↓
SHA-256
     ↓
bytes32
     ↓
Polygon
```

The canonicalizer uses:

- sorted JSON keys
- deterministic encoding
- UTF-8
- no unnecessary whitespace
- similarity rounded to four decimal places

This ensures the same payload produces the same fingerprint.

---

# Tamper Demonstration

The application can intentionally modify a field in the discovered record and calculate its fingerprint again.

```text
Original Data
     ↓
Hash A ──────────────┐
                     │
                Compare
                     │
Modified Data        │
     ↓               │
Hash B ──────────────┘
```

Expected result:

```text
Hash A != Hash B
        ↓
Tampering detected
```

This is a visual demonstration of the integrity property provided by the blockchain fingerprint.

---

# Testing

Run the complete test suite:

```bash
pytest
```

Run with coverage:

```bash
pytest --cov=app --cov-report=term-missing
```

Run an individual test module:

```bash
pytest tests/test_hashing.py -v
```

The included tests cover:

- canonical JSON determinism
- SHA-256 hashing
- `bytes32` conversion
- cosine similarity
- similarity thresholds
- confidence tiers
- SerpApi result parsing
- URL deduplication
- social ranking
- blockchain verification states

---

# Diagnostics

A full-system diagnostic script is provided:

```bash
python scripts/test_diagnostics.py
```

It checks areas including:

```text
Environment variables
SerpApi configuration
RPC connectivity
Wallet balance
Contract deployment
InsightFace detection
Embedding generation
Hashing / canonicalization
```

---

# Free-Tier Architecture

This project was designed around a **free-tier / low-cost development constraint**.

### Search

SerpApi free usage is limited, so each real query should be treated as a valuable search operation.

### Blockchain

Polygon Amoy is a testnet, allowing development and demonstration without production mainnet costs.

### Compute

Face detection runs locally through ONNX Runtime using CPU inference.

### Image Hosting

catbox.moe is used to expose the input image through a public URL for reverse-image search.

---

# Important Limitations

Identity Signal is a technical demonstration, not a guarantee of real-world identity.

### Face Recognition

- The current pipeline processes the best/primary face from the input image.
- Similarity thresholds can produce false positives or false negatives.
- A similarity score should not be interpreted as legal or absolute proof of identity.

### Reverse Image Search

- Google Lens returns visually related/indexed content.
- Private, deleted, blocked, or unindexed content may not appear.
- Social platforms can block automated image retrieval.
- A reverse-image result alone does not prove that the person is the same.

### Privacy

The search flow temporarily uploads the input image to `catbox.moe` because Google Lens requires a publicly accessible image URL in this implementation.

Do **not** use sensitive or confidential face images in environments where public temporary hosting is unacceptable.

### Blockchain

- Only the fingerprint is stored on-chain.
- Polygon Amoy is a testnet.
- Testnet data should not be treated as production-grade archival infrastructure.
- Blockchain storage does not make incorrect source data correct; it preserves the integrity of the fingerprint that was registered.

---

# Security Notes

### Never commit secrets

Your `.gitignore` should contain:

```gitignore
.env
uploads/
__pycache__/
.pytest_cache/
.venv/
```

### Private keys

The Polygon wallet private key should exist only in your local environment.

Never place it in:

- source code
- README files
- screenshots
- frontend JavaScript
- GitHub commits
- screen recordings

### Uploaded Images

Uploaded files should be treated as sensitive. The current architecture uses a public temporary image host for reverse-image search, so image handling should be reviewed before any production deployment.

---

# Design

The frontend is intentionally designed as a **human-facing verification experience**, not a generic admin dashboard.

The visual direction combines:

```text
Dark forest-green
+
Warm editorial surfaces
+
High-contrast typography
+
Technical metadata
+
Real imagery
+
Subtle scanning / verification motion
```

The core UX revolves around:

```text
FACE
  →
SIGNAL
  →
SEARCH
  →
MATCH
  →
PROOF
```

---

# Roadmap

Potential next improvements include:

- concurrent candidate verification
- stronger threshold calibration with a validation dataset
- privacy-preserving image search infrastructure
- additional reverse-search providers
- persistent verification history
- richer blockchain records/events
- production-grade object storage
- automatic upload cleanup
- request rate limiting
- stronger source provenance tracking
- multi-face input support
- perceptual hash integration for detecting re-uploaded/cropped content

---

# HH Goa 2026 — Task 3

This project was created for:

**HH Goa 2026 Shortlisting Task 3 — Face Identification & Blockchain Verification**

Required pipeline:

```text
Face Scan
    ↓
Web / Social Media Search
    ↓
Matching Post
    ↓
Blockchain Fingerprint
    ↓
Re-verification
```

Identity Signal implements that flow end-to-end with local face recognition, genuine reverse-image search, candidate face verification, deterministic SHA-256 fingerprinting, and Polygon Amoy registration.

---

# Demo

### End-to-End Flow

```text
1. Upload a face image
2. Detect the face
3. Generate the ArcFace embedding
4. Search the web using Google Lens
5. Rank candidate pages
6. Verify candidate faces
7. Select the strongest verified match
8. Canonicalize the discovered data
9. Generate SHA-256 fingerprint
10. Register fingerprint on Polygon Amoy
11. Read the record back from chain
12. Re-compute and compare the local fingerprint
```

### Suggested screen-recording sequence

```text
Upload
  ↓
Face Detected
  ↓
Embedding Generated
  ↓
Search Results
  ↓
Match Found
  ↓
Blockchain Registration
  ↓
Verified
  ↓
Tamper Demonstration
```

---

# License

This project is released under the **MIT License**.

See [`LICENSE`](LICENSE) for details.

---

# Credits

Built with:

- InsightFace
- ArcFace
- ONNX Runtime
- Google Lens / SerpApi
- Flask
- web3.py
- Solidity
- Polygon Amoy
- Python
- Rich

---

## Built for the signal, not the noise.

**Face → Web → Blockchain**
