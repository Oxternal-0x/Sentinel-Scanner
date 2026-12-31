# Sentinel Scanner

Autonomous multi-chain **EVM smart contract security, EVM bytecode, and regulatory compliance scanner**. Sentinel continuously monitors regulatory updates (SEC / MiCA), on-chain activity, mempool signals, and ecosystem news—fetching verified Solidity source or raw EVM bytecode across Ethereum, Polygon, Arbitrum, Optimism, and BNB Chain to generate structured risk & remediation reports, governance badges, Telegram alerts, and a Farcaster Mini App heatmap.

---

## Architecture

```mermaid
flowchart LR
    A["Regulatory & Signal Feeds (SEC, MiCA, Neynar, CryptoPanic)"] -->|"Rules & Triggers"| B["Compliance & Event Router (compliance_engine.py, event_router.py)"]
    B -->|"Watchlist Manifest"| C["On-Chain Radar & Mempool (indexer.py, mempool_monitor.py)"]
    C -->|"Target Contracts"| D["Source & Bytecode Fetch (etherscan.py, bytecode_analyzer.py)"]
    D -->|"AST / Opcodes / Fuzzing"| E["Audit & Fuzzing Judge (audit_service.py, fuzzing_engine.py)"]
    E -->|"Pass/Fail + Remediation"| F["SQLite Vault & Badges (database.py, badge_service.py)"]
    F --> G["Dashboard, Telegram Bot & Farcaster Mini App"]
```

---

## Key Capabilities & Module Map

| Module | Responsibility |
|---|---|
| `main.py` / `audit_service.py` | End-to-end audit orchestration, LLM/local-Ollama reasoning judge, and structured JSON remediation reports |
| `etherscan.py` / `bytecode_analyzer.py` | Multi-chain block-explorer source retrieval with raw EVM opcode/bytecode fallback for unverified contracts |
| `fuzzing_engine.py` | Property & edge-case fuzzing harness for high-value target functions |
| `law_fetcher.py` / `legal_diff.py` / `compliance_engine.py` / `jurisdiction.py` | Regulatory text ingestion, diff detection, and jurisdiction-aware compliance rule evaluation |
| `indexer.py` / `mempool_monitor.py` / `sentiment_monitor.py` | High-TVL target indexing, anomalous mempool watching, and social/news exploit signal correlation |
| `event_router.py` / `dashboard.py` | Webhook-driven re-audit server (`/webhook/onchain-change`, `/webhook/farcaster-news`, `/webhook/cryptopanic-news`) and risk heatmap UI |
| `database.py` / `governance_report.py` / `badge_service.py` | Local SQLite audit vault, protocol governance summaries, and SVG compliance status badges |
| `telegram_bot.py` / `telegram_notifier.py` / `notifier.py` | Real-time alert dispatch and interactive Telegram query commands |
| `miniapp/` | Next.js Farcaster Mini App (`@farcaster/miniapp-sdk`) exposing the live Sentinel protocol risk heatmap |

---

## 🚀 Quick Start (Mac mini / Unix)
1. Clone & install:
```bash
git clone https://github.com/Oxternal-0x/Sentinel-Scanner.git
cd Sentinel-Scanner
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

2. Configure env:
```bash
cat > .env <<'EOF'
OPENAI_API_KEY=<your_key>
OPENAI_MODEL=gpt-4o
ETHERSCAN_API_KEY=<your_key>
POLYGONSCAN_API_KEY=<your_key>
ARBISCAN_API_KEY=<your_key>
OPTIMISM_API_KEY=<your_key>
BSCSCAN_API_KEY=<your_key>

# Optional: Telegram notifications
TELEGRAM_BOT_TOKEN=<your_bot_token>
TELEGRAM_CHAT_ID=<your_chat_id>
EOF
```

### Optional: Use Local Ollama Instead of Hosted OpenAI
For local reasoning models (for example `deepseek-r1:7b` or `llama3.2:3b`), run Ollama with CORS origins:

```bash
OLLAMA_ORIGINS="https://yourdomain.com,app://farcaster" ollama serve
```

Then set:

```bash
DEEPSEEK_BASE_URL=http://127.0.0.1:11434/v1
DEEPSEEK_API_KEY=ollama
DEEPSEEK_MODEL=deepseek-r1:7b
COMPLIANCE_MODEL=deepseek-r1:7b
```

If you need remote access from Warpcast/public clients, tunnel Ollama:

```bash
ngrok http 11434
```

And point `DEEPSEEK_BASE_URL` to your generated `https://<id>.ngrok-free.app/v1`.

3. Test manually:
```bash
python3 main.py
```

4. Test autonomous features:
```bash
python3 test_autonomous.py
```

5. Set up autonomous mode (runs daily at 9 AM):
```bash
# Run the setup script
./setup_autonomous.sh

# Or manually edit crontab:
crontab -e
# Add: 0 9 * * * /usr/bin/python3 /Users/yourname/Sentinel-Scanner/main.py
```

6. Set up Telegram notifications (optional):
   - Create bot: Message [@BotFather](https://t.me/botfather) on Telegram
   - Get chat ID: Message your bot, then visit `https://api.telegram.org/bot<TOKEN>/getUpdates`
   - Add tokens to `.env` above

## Event-Driven Mode (Webhooks + Watchers)
Sentinel can run in webhook-driven mode so audits only trigger when events happen.

1. Start server:
```bash
python3 dashboard.py
```

2. Configure watcher scope in `.env`:
- `WATCHLIST_PERCENTILE=0.10`
- `WATCHLIST_MAX_TARGETS=25`
- `WEBHOOK_MIN_REAUDIT_SECONDS=300`

3. Protect endpoints (recommended):
- Set `WEBHOOK_SHARED_SECRET=...`
- Send it as `X-Sentinel-Webhook-Token` from webhook providers

4. Webhook endpoints:
- `POST /webhook/onchain-change` (Alchemy/QuickNode contract activity)
- `POST /webhook/farcaster-news` (Neynar/Farcaster casts)
- `POST /webhook/cryptopanic-news` (news triggers)
- `GET /api/watchlist` (current watched protocols + addresses)
- `GET /api/webhook-config` (provider mapping + security readiness)

5. Example test calls:
```bash
curl -X POST http://127.0.0.1:8080/webhook/onchain-change \
  -H "Content-Type: application/json" \
  -d '{"event":{"address":"0x0000000000000000000000000000000000000000"}}'
```

```bash
curl -X POST http://127.0.0.1:8080/webhook/farcaster-news \
  -H "Content-Type: application/json" \
  -d '{"cast":{"text":"Potential exploit discussion around Aave and Lido"}}'
```

6. Handshake checklist for tunnel deployment:
- Set `PUBLIC_WEBHOOK_BASE_URL=https://your-tunnel.com`
- Check config:
```bash
curl https://your-tunnel.com/api/webhook-config
```
- Register providers:
  - Alchemy -> `https://your-tunnel.com/webhook/onchain-change`
  - Neynar -> `https://your-tunnel.com/webhook/farcaster-news`
  - CryptoPanic -> `https://your-tunnel.com/webhook/cryptopanic-news`
- Use keyword triggers on Neynar: `exploit`, `rug`, `audit`
- If using auth, include `X-Sentinel-Webhook-Token: <WEBHOOK_SHARED_SECRET>` in provider webhook headers

## Mini App (Farcaster) Setup
Sentinel's dashboard now supports Farcaster Mini App primitives directly from `dashboard.py`.

1. Run the dashboard server:
```bash
python3 dashboard.py
```

2. Expose it on your public domain and set `.env` values:
- `FARCASTER_HOME_URL`
- `FARCASTER_ICON_URL`
- `FARCASTER_FRAME_IMAGE_URL`

3. Confirm manifest endpoint:
- `https://yourdomain.com/.well-known/farcaster.json`

4. Claim domain ownership in Warpcast:
- Warpcast mobile -> `Settings` -> `Developer` -> `Domains`
- Then fill:
  - `FARCASTER_ACCOUNT_ASSOCIATION_HEADER`
  - `FARCASTER_ACCOUNT_ASSOCIATION_PAYLOAD`
  - `FARCASTER_ACCOUNT_ASSOCIATION_SIGNATURE`

5. Shareability:
- The dashboard HTML includes `fc:frame` metadata with `launch_frame` so casts can launch the app.

6. Identity:
- The page calls `sdk.actions.ready()` after load and supports `sdk.actions.signIn()` for Farcaster-authenticated identity.

### React / Next.js Alternative
If you move to React/Next, install the same SDK in that app:
```bash
npm install @farcaster/miniapp-sdk
```
And call:
```ts
import { sdk } from "@farcaster/miniapp-sdk";
await sdk.actions.ready();
```

### Included Next.js Mini App
This repo includes a starter frontend in `miniapp/` with:
- `sdk.actions.ready()` + `sdk.actions.signIn()` wiring
- `fc:frame` metadata in `app/head.tsx`
- `/.well-known/farcaster.json` route
- Proxy endpoint at `/api/heatmap` for Sentinel backend data

Run it with:
```bash
cd miniapp
npm install
cp .env.example .env.local
npm run dev
```

---

## Author
Built by **Oxternal-0x**.
