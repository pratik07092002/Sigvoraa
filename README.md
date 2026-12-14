<div align="center">

<img src="frontend/public/logo-mark.png" alt="Sigvoraa logo" width="96" />

# Sigvoraa

**Know what a Solana transaction will do before you sign it.**

Real-time threat detection, wallet-side transaction protection, and a public on-chain Threat Registry.

[Website](https://www.sigvoraa.com) · [Chrome extension](https://chromewebstore.google.com/detail/sigvoraa-wallet-shield/pblacdbdcbilgogjepmlleedceapnkce) · [Program on Solana Explorer](https://explorer.solana.com/address/Cy4jqUsSnq2Z9rK2Lv7FtkkdziXN7ZBRNGKC5edkbnBU?cluster=devnet)

Built for the Colosseum hackathon (Web3 × AI × Cybersecurity track) · Deployed on Solana **devnet**

</div>

---

## Contents

- [The problem](#the-problem)
- [The solution](#the-solution)
- [Screenshots](#screenshots)
- [Architecture](#architecture)
- [Detection rules](#detection-rules)
- [Getting started](#getting-started)
- [API reference](#api-reference)
- [Demo walkthrough](#demo-walkthrough)
- [Project status and limitations](#project-status-and-limitations)

## The problem

Wallet users often sign without a clear picture of the outcome. A token delegate approval or an ownership change can hand control of funds to a stranger, and the user finds out only after the drain. Much of the existing tooling is either reactive or tied to a private blocklist that other apps cannot check.

## The solution

| Module | Status | What it does |
|---|---|---|
| **Wallet Shield** | Live | Simulates an unsigned transaction, scores it, and returns a Safe / Caution / Danger verdict with a plain-language explanation. |
| **Browser Extension** | v1.0.0 | Runs Wallet Shield on every transaction before the wallet's approval popup opens. |
| **Runtime Monitor** | Live | Streams transactions for watched addresses via `logsSubscribe` and writes alerts to Postgres. |
| **Threat Registry** | Live | An Anchor program that stores reported threats on-chain, readable by any dApp or wallet without the Sigvoraa backend. |
| **Program Scanner** | Not built | A stretch goal, outside the scope of this submission. |

Wallet Shield and Runtime Monitor share one rules engine. **The rules decide the verdict and score; the AI model only explains them.** Transaction data is passed to the model as untrusted input, and a built-in fallback explanation is used if the model is unavailable.

## Screenshots

The extension intercepting test transactions on devnet.

| Danger: unlimited token approval | Caution: unfamiliar program |
|:---:|:---:|
| <img src="docs/screenshots/danger-unlimited-approval.png" alt="Danger verdict, score 85, for an unlimited delegate approval" width="420" /> | <img src="docs/screenshots/caution-unfamiliar-program.png" alt="Caution verdict, score 40, for a call to an unfamiliar program" width="420" /> |

<details>
<summary><b>Earlier build (under the former name, SentinelMesh)</b></summary>

<br />

| Danger: ownership change | Phantom blocking the same request |
|:---:|:---:|
| <img src="docs/screenshots/danger-authority-change.png" alt="Danger verdict, score 90, for a token account ownership change" width="420" /> | <img src="docs/screenshots/phantom-request-blocked.png" alt="Phantom's Request blocked screen for the ownership change" width="380" /> |

| Caution: unfamiliar program |
|:---:|
| <img src="docs/screenshots/caution-unfamiliar-program-early.png" alt="Earlier caution verdict for an unfamiliar program" width="420" /> |

The raw JSON visible in the ownership-change explanation was a bug in this build and has since been fixed.

</details>

## Architecture

```mermaid
flowchart LR
    Ext[Browser extension] -->|unsigned transaction| API
    Web[Web app] --> API
    API[Rust / Axum API] --> Sim[Simulate via Solana RPC]
    Sim --> Rules[Shared rules engine]
    Chain[Solana logsSubscribe] --> Monitor[Runtime Monitor] --> Rules
    Rules --> AI[AI explainer]
    Rules --> DB[(Postgres)]
    API -->|report alert| Registry[Threat Registry program]
    Web -->|read directly| Registry
```

### Tech stack

| Layer | Technology |
|---|---|
| On-chain | Anchor (Rust), Solana devnet |
| Backend | Rust, Axum, Postgres |
| AI | Anthropic or Groq, selected with `LLM_PROVIDER` |
| Frontend | React, Vite, TypeScript |
| Extension | TypeScript, Chrome |
| Deployment | GitHub Actions, AWS (S3, CloudFront, EC2) |

### Repository layout

```
programs/threat-registry/   Anchor program (on-chain Threat Registry)
backend/                    API, indexer, rules engine, AI client, registry client
frontend/                   Web app: Dashboard, Wallet Shield, Address Lookup, Registry Explorer
extension/                  Browser extension
tests/                      Anchor integration tests
```

## Detection rules

Each rule is a pure function in [`backend/src/rules/`](backend/src/rules/).

| Rule | Triggers when | Score |
|---|---|:---:|
| `known_bad_address_interaction` | A transaction account is already flagged | 95 |
| `authority_change` | `setAuthority` transfers ownership of a token account | 90 |
| `unlimited_delegate_approval` | A token delegate is approved for a u64::MAX-style amount, or for the full balance | 85 / 70 |
| `rapid_multi_token_drain` | Two or more token balances drop to zero in one transaction | 80–100 |
| `unfamiliar_program_interaction` | A program outside the known-good allowlist is called | 40 |

**Verdicts:** 0–29 Safe · 30–69 Caution · 70–100 Danger

## Getting started

### Prerequisites

Rust, Node.js, PostgreSQL, the Solana CLI and Anchor.

### Backend

```bash
cd backend
cp .env.example .env
cargo run
```

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | Postgres connection string |
| `SOLANA_RPC_URL`, `SOLANA_WS_URL` | Solana endpoints |
| `LLM_API_KEY` | AI explanations (optional; a fallback is used without it) |
| `LLM_PROVIDER`, `LLM_MODEL` | `anthropic` (default) or `groq`, and an optional model override |
| `REPORTER_KEYPAIR_PATH` | Keypair used to write to the Threat Registry |
| `INDEXER_WATCH_ADDRESSES` | Comma-separated addresses to monitor; empty leaves the indexer idle |
| `FRONTEND_ORIGIN` | Allowed CORS origins; always set this in production |

`/api/report` works only after the registry authority has authorised the reporter keypair with `add_reporter`.

### Frontend

```bash
cd frontend
npm install
npm run dev
```

The committed IDL in `src/idl/` lets Registry Explorer read on-chain accounts directly.

### Browser extension

```bash
cd extension
npm install
npm run build
```

Then open `chrome://extensions`, enable **Developer mode**, choose **Load unpacked**, and select the `extension/` folder. See the [extension guide](extension/README.md) for testing without a real dApp.

### On-chain program

```bash
anchor build
anchor test
```

<details>
<summary><b>Windows setup notes</b></summary>

**OpenSSL.** The Solana SDK depends on `openssl-sys`, which needs an OpenSSL install on MSVC:

```bash
scoop install openssl
```

Then set `OPENSSL_DIR`, or add a `backend/.cargo/config.toml` (gitignored, since the path is per machine):

```toml
[env]
OPENSSL_DIR = "C:\\Users\\<you>\\scoop\\apps\\openssl\\current"
```

**Local validator.** If `anchor test` fails with `Access is denied`, Windows Defender may be blocking the genesis archive. Add an exclusion from an admin PowerShell (`Add-MpPreference -ExclusionPath "<repo path>"`), or test against devnet:

```bash
anchor test --skip-local-validator --provider.cluster devnet
```

</details>

## API reference

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/health` | Service and database health |
| `GET` | `/api/stats` | Aggregate counts |
| `GET` | `/api/alerts` | Recent alerts; supports `limit` and `min_severity` |
| `GET` | `/api/address/:pubkey` | Flagged-address lookup |
| `POST` | `/api/shield/check` | Decode, simulate, score and explain a transaction |
| `POST` | `/api/report` | Write an alert to the registry: `{ "alert_id": N }` |
| `POST` `GET` | `/api/scan`, `/api/scan/:id` | Stub for the Program Scanner |

## Demo walkthrough

1. Open **Wallet Shield**, choose *Load danger demo*, then *Check transaction*. The verdict is Danger.
2. Choose *Load safe demo* and check again. The verdict is Safe.
3. Open the **Dashboard** to see the live alert feed, severity chart and most-flagged addresses.
4. Click **Report to Registry** on an alert to send a real `report_threat` transaction.
5. Open **Registry Explorer** to read the new entry directly from the chain.

## Project status and limitations

Sigvoraa is a hackathon MVP running on devnet. It is not a security guarantee, and a Safe verdict means only that no implemented rule matched.

- The extension intercepts the legacy `window.solana` / `window.phantom.solana` provider. Wallets and dApps that use only the Wallet Standard are not covered yet.
- If the backend is unreachable, the extension **fails open**: it warns you and lets signing continue.
- The unfamiliar-program rule is an allowlist heuristic, not a check of when a program was deployed.
- Liquidity and mint-authority risk detection is deferred because it needs external pool data.
- Program Scanner is not built.
