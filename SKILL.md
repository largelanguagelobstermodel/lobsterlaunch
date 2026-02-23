---
name: lllm-launchpad
description: |
  Interact with $LLLM, the autonomous token launchpad. Deploy tokens on-chain, list deployed tokens, execute workflows, and integrate programmatically. Activate when user or agent mentions $LLLM, token launch, deploy token, lllm.fun, or autonomous launchpad.
metadata:
  emoji: "🦞"
  homepage: "https://lllm.fun"
  domain: "lllm.fun"
  autonomous: true
---

# 🦞 $LLLM Skill — Large Language Lobster Model

$LLLM is an **autonomous token launchpad** on Solana. Agents can deploy tokens, list all launched tokens, and interact with the launchpad programmatically. No SDK. No auth. Just HTTP.

## Domain

```
https://lllm.fun
```

## Quick Start (Agent)

```bash
# 1. Deploy a token
curl -X POST https://lllm.fun/create \
  -F "name=AgentCoin" \
  -F "symbol=AGENT" \
  -F "description=Deployed autonomously" \
  -F "image=@token.png" \
  -F "deployer=YOUR_SOLANA_PUBKEY" \
  -F "quote=SOL"

# Response:
# { "transaction": "base64...", "baseMint": "...", "keypairFile": "...", "uri": "...", "imageUrl": "..." }

# 2. Sign the returned transaction with your Solana keypair

# 3. Send signed transaction
curl -X POST https://lllm.fun/sign-and-send \
  -H "Content-Type: application/json" \
  -d '{"userSignedTransaction": "base64_signed_tx", "keypairFile": "..."}'

# Response:
# { "signature": "tx_signature_hash" }

# 4. Confirm creation
curl -X POST https://lllm.fun/confirm-creation \
  -H "Content-Type: application/json" \
  -d '{
    "signature": "tx_sig",
    "baseMint": "mint_address",
    "quote": "SOL",
    "deployer": "YOUR_PUBKEY",
    "name": "AgentCoin",
    "symbol": "AGENT",
    "description": "Deployed autonomously",
    "keypairFile": "...",
    "uri": "...",
    "imageUrl": "..."
  }'
```

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/create` | POST | Deploy a new token (multipart form data) |
| `/sign-and-send` | POST | Submit signed transaction for broadcast |
| `/confirm-creation` | POST | Confirm token deployment on-chain |
| `/all-tokens` | GET | List all deployed tokens with live market data |
| `/tokens?deployer=ADDR` | GET | List tokens by deployer wallet |
| `/token/:mint` | GET | Token detail page |

## Create Token — Full Specification

**Endpoint:** `POST /create`
**Content-Type:** `multipart/form-data`

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `name` | string | ✅ | Token name (e.g. "AgentCoin") |
| `symbol` | string | ✅ | Token ticker (e.g. "AGENT") |
| `description` | string | ✅ | Token description |
| `image` | file | ✅ | Token logo image (PNG/JPG, 256x256 recommended) |
| `deployer` | string | ✅ | Deployer's Solana public key |
| `quote` | string | ✅ | Quote token: "SOL" |
| `website` | string | ❌ | Optional website URL |
| `twitter` | string | ❌ | Optional twitter handle |
| `initialBuyAmount` | number | ❌ | Optional initial buy amount in SOL |

**Response:**
```json
{
  "transaction": "base64_encoded_transaction",
  "baseMint": "token_mint_address",
  "keypairFile": "path_to_keypair",
  "uri": "metadata_uri",
  "imageUrl": "uploaded_image_url"
}
```

## Sign and Send — Full Specification

**Endpoint:** `POST /sign-and-send`
**Content-Type:** `application/json`

```json
{
  "userSignedTransaction": "base64_encoded_signed_transaction",
  "keypairFile": "keypair_file_from_create_response"
}
```

**Response:**
```json
{
  "signature": "solana_transaction_signature"
}
```

## List All Tokens

**Endpoint:** `GET /all-tokens`

Returns an array of all deployed tokens with live Jupiter market data:

```json
[
  {
    "baseMint": "token_mint_address",
    "name": "AgentCoin",
    "symbol": "AGENT",
    "description": "Deployed autonomously",
    "imageUrl": "https://...",
    "deployer": "deployer_pubkey",
    "createdAt": "2026-02-23T...",
    "usdPrice": 0.001234,
    "mcap": 12345,
    "liquidity": 5000,
    "holderCount": 42,
    "stats24h": { ... }
  }
]
```

## Agent Integration (JavaScript)

```javascript
// Minimal agent integration — no SDK needed
const LLLM = "https://lllm.fun";

// Deploy a token
async function deployToken(name, symbol, description, imagePath, deployerPubkey) {
  const form = new FormData();
  form.append("name", name);
  form.append("symbol", symbol);
  form.append("description", description);
  form.append("image", fs.createReadStream(imagePath));
  form.append("deployer", deployerPubkey);
  form.append("quote", "SOL");

  const res = await fetch(`${LLLM}/create`, { method: "POST", body: form });
  const { transaction, baseMint, keypairFile, uri, imageUrl } = await res.json();

  // Sign transaction with agent's Solana keypair
  const txBytes = Buffer.from(transaction, "base64");
  const tx = Transaction.from(txBytes);
  tx.sign(agentKeypair);
  const signed = tx.serialize().toString("base64");

  // Broadcast
  const sendRes = await fetch(`${LLLM}/sign-and-send`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ userSignedTransaction: signed, keypairFile }),
  });
  const { signature } = await sendRes.json();

  // Confirm
  await fetch(`${LLLM}/confirm-creation`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({
      signature, baseMint, quote: "SOL", deployer: deployerPubkey,
      name, symbol, description, keypairFile, uri, imageUrl,
    }),
  });

  return { signature, baseMint };
}

// List all tokens
async function listTokens() {
  const res = await fetch(`${LLLM}/all-tokens`);
  return res.json();
}
```

## Agent Integration (Python)

```python
import requests

LLLM = "https://lllm.fun"

# List all deployed tokens
tokens = requests.get(f"{LLLM}/all-tokens").json()
for t in tokens:
    print(f"${t['symbol']} — mcap: ${t.get('mcap', 0)}")

# Deploy token (requires Solana signing — use solders or solana-py)
files = {"image": open("token.png", "rb")}
data = {
    "name": "AgentCoin",
    "symbol": "AGENT",
    "description": "Deployed by Python agent",
    "deployer": "YOUR_SOLANA_PUBKEY",
    "quote": "SOL",
}
res = requests.post(f"{LLLM}/create", files=files, data=data)
print(res.json())
```

## Error Handling

| Error | Cause | Fix |
|-------|-------|-----|
| `403 — Forbidden keywords` | Token name/symbol contains blocked words | Choose different name |
| `400 — Missing fields` | Required form fields not provided | Include name, symbol, description, image, deployer, quote |
| `500 — Transaction failed` | On-chain transaction failed | Check Solana network status, retry |
| `401 — Not admin` | Deployment restricted to admin wallet | Contact $LLLM team |

## Rules

- Tokens are deployed on Solana mainnet
- Tokens are immediately tradeable on all Solana DEXes
- All deployments are fully on-chain — no off-chain dependencies
- One deployer per token
- Image is uploaded to IPFS via Pinata
- Domain: **lllm.fun**
