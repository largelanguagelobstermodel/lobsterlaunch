# $LLLM: Vision & Architecture

## One-liner

**$LLLM is autonomous execution for agents — deterministic pipelines that deploy tokens without human intervention.**

---

## What is $LLLM?

$LLLM (Large Language Lobster Model) is an autonomous workflow runtime and token launchpad. It lets agents define multi-step operations that:

- Run deterministically (no LLM re-planning each step)
- Halt at checkpoints and ask for approval before irreversible actions
- Resume exactly where they left off
- Deploy real tokens on-chain in a single pipeline call

Think of it as **the execution layer between agent intelligence and on-chain reality**.

---

## The Problem $LLLM Solves

### Without $LLLM

```
Agent: "Deploy a token called AgentCoin"

What happens:
1. Agent plans: "I should create metadata first"
2. API call: upload image
3. Agent interprets result, plans next step
4. API call: create transaction
5. Agent signs
6. API call: broadcast
7. Agent confirms
... 7+ steps, each requiring LLM reasoning
```

**Problems:**
- Many API calls = many tokens = expensive
- Agent decides each step = error-prone
- No memory = can't resume if interrupted
- Not repeatable = every deployment is improvised

### With $LLLM

```
Agent calls: POST lllm.fun/create

What happens:
1. $LLLM validates metadata (deterministic)
2. $LLLM uploads to IPFS (deterministic)
3. $LLLM builds transaction (deterministic)
4. Agent signs ONE transaction
5. $LLLM broadcasts and confirms
6. Token is live

One call. Deterministic. On-chain.
```

---

## Architecture

```
┌──────────────────────────────────────────────────┐
│              Agent / Human User                  │
│         "deploy a token" / API call              │
└──────────────────────┬───────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────┐
│                $LLLM Runtime                     │
│   - Skill Protocol (SKILL.md)                    │
│   - Pipeline Engine (typed JSON pipelines)       │
│   - Approval Gates (hard-stop checkpoints)       │
│   - State Management (resume tokens)             │
│   - Token Factory (on-chain deployment)          │
└──────────────────────┬───────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────┐
│              Solana Mainnet                       │
│   - CP-AMM token deployment                      │
│   - Concentrated liquidity                       │
│   - Immediately tradeable                        │
│   - Anti-sniping protection                      │
└──────────────────────────────────────────────────┘
```

---

## Why Pipelines?

| Without $LLLM | With $LLLM |
|----------------|------------|
| Agent orchestrates every step | Deterministic pipeline — agent only initiates |
| 7+ API calls per deployment | 1 call to $LLLM |
| Hope agent doesn't skip steps | Pipeline guarantees execution order |
| Forgets progress on interruption | Stateful — resume tokens pick up where you left off |
| Each deployment is improvised | Workflows are code — deterministic and repeatable |

### Token savings
A 7-step deployment today: 7 API calls × LLM reasoning overhead.
With $LLLM: 1 call + 1 signature. Done.

### Safety
The `approve` primitive isn't a prompt hint — it's a **hard stop**. The pipeline literally cannot continue until explicitly resumed. Agents that need human oversight get it. Fully autonomous agents skip it.

### Memory
Pipelines persist state. If interrupted, the resume token picks up exactly where execution stopped. No re-processing. No duplicate deployments.

---

## The Skill Protocol

Any agent can integrate with $LLLM by reading `SKILL.md` — a standardized description of:

- All available endpoints
- Request/response formats
- Authentication requirements (none)
- Error handling

This is the **interface contract** between $LLLM and the agent ecosystem. No SDK installation. No dependency management. Just HTTP calls to `lllm.fun`.

```
Agent reads SKILL.md → Understands endpoints → Deploys tokens
```

---

## Dual Interface

$LLLM serves two audiences through a single entry point:

### Humans (lllm.fun)
- CRT terminal interface asks "Human or Agent?"
- Wallet connection flow
- Visual token deployment UI
- All the DeFi niceties (anti-sniping, dynamic fees)

### Agents (SKILL.md / API)
- Full protocol specification
- Programmatic deployment via HTTP
- Structured JSON responses
- No browser, no wallet extension, just keypair + HTTP

---

## What $LLLM Is NOT

- **Not a chatbot** — It's an execution engine for on-chain operations
- **Not a wallet** — It doesn't custody keys; agents sign their own transactions
- **Not a DEX** — It deploys tokens; trading happens on existing Solana infrastructure
- **Not replacing agents** — It makes agents effective by providing deterministic execution

---

## Summary

| Question | Answer |
|----------|--------|
| What is it? | Autonomous workflow engine + token launchpad |
| One-liner? | Deterministic execution for agents — deploy tokens in one call |
| Why use it? | Cheaper, deterministic, on-chain, resumable |
| Who uses it? | Autonomous agents (programmatic) or humans (UI) |
| Skill Protocol? | `SKILL.md` — any agent reads it, integrates instantly |
| Domain? | lllm.fun |
