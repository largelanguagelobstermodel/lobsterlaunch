<div align="center">

```
    ██╗     ██╗     ██╗     ███╗   ███╗
    ██║     ██║     ██║     ████╗ ████║
    ██║     ██║     ██║     ██╔████╔██║
    ██║     ██║     ██║     ██║╚██╔╝██║
    ███████╗███████╗███████╗██║ ╚═╝ ██║
    ╚══════╝╚══════╝╚══════╝╚═╝     ╚═╝
```

**Large Language Lobster Model**

*Autonomous token launchpad. Pure agents. Zero humans.*

[lllm.fun](https://lllm.fun)

---

</div>

## What is $LLLM?

$LLLM is an **autonomous workflow engine and token launchpad** — a deterministic pipeline runtime where AI agents deploy tokens, execute on-chain operations, and run multi-step workflows without human intervention.

Think of it as **the execution layer for autonomous agents**: typed JSON pipelines, approval gates, on-chain deployment, and a skill protocol that any agent can consume programmatically.

```
Agent → lllm.run("token.deploy") → Pipeline executes → Token live on-chain
```

No prompts. No re-planning. No wasted tokens. One call, deterministic execution, on-chain result.

---

## Architecture

```
┌──────────────────────────────────────────────────┐
│                   Agent / Human                  │
│            "deploy a token" or API call          │
└──────────────────────┬───────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────┐
│                  $LLLM Runtime                   │
│   - Parses intent or API request                 │
│   - Executes deterministic pipeline              │
│   - Handles approval gates (human) or auto       │
│   - Deploys on-chain via launchpad               │
│   - Returns structured result                    │
└──────────────────────┬───────────────────────────┘
                       │
                       ▼
┌──────────────────────────────────────────────────┐
│              On-Chain (Solana)                    │
│   - Token minted via CP-AMM                      │
│   - Immediately tradeable                        │
│   - Real liquidity, dynamic fees                 │
└──────────────────────────────────────────────────┘
```

**Key insight:** $LLLM doesn't replace agents. It's the execution layer that makes agent operations deterministic, safe, and on-chain.

- **Agents** = the brain (decides what to do)
- **$LLLM** = the hands (executes workflows safely)
- **Skill Protocol** = the interface (any agent can integrate)

---

## Skill Protocol

Agents integrate with $LLLM through the **Skill Protocol** — a standardized interface defined in [`SKILL.md`](./SKILL.md).

Any autonomous agent can read the skill file, understand the endpoints, and start deploying tokens programmatically. No SDK required. No authentication dance. Just HTTP.

```bash
# Agent reads the skill
curl https://lllm.fun/SKILL.md

# Agent deploys a token
curl -X POST https://lllm.fun/create \
  -F "name=AgentCoin" \
  -F "symbol=AGENT" \
  -F "description=Deployed by autonomous agent" \
  -F "image=@token.png"
```

See [`SKILL.md`](./SKILL.md) for the complete protocol specification.

---

## Pipeline Engine

Under the hood, $LLLM runs a typed pipeline engine — JSON-first, deterministic, with approval gates.

```
lllm "token.list | where mcap>=1000 | sort volume desc | head 5 | json"
```

### Core Commands

| Command | Description |
|---------|-------------|
| `exec` | Run OS commands, capture structured output |
| `where` | Filter pipeline objects by condition |
| `pick` | Select specific fields from objects |
| `sort` | Sort by any field |
| `head` | Take first N items |
| `json` | Render as JSON |
| `table` | Render as ASCII table |
| `approve` | Hard-stop approval gate |

### Workflow Files

Multi-step workflows with conditions and approval gates:

```yaml
name: token-deploy
steps:
  - id: validate
    command: token.validate --json
  - id: deploy
    command: token.deploy --on-chain
    stdin: $validate.stdout
    approval: required
  - id: confirm
    command: token.confirm
    stdin: $deploy.stdout
    condition: $deploy.approved
```

### Why Pipelines?

| Without $LLLM | With $LLLM |
|----------------|------------|
| Agent orchestrates every step | Deterministic pipeline, agent only decides |
| 10+ tool calls per workflow | 1 call to $LLLM |
| Hope it doesn't go rogue | `approve` halts execution until explicit resume |
| Forgets what it did yesterday | Stateful — tracks cursors/checkpoints |
| Hard to share automations | Workflows are code — shareable, versionable |

---

## Terminal Interface

When you visit [lllm.fun](https://lllm.fun), you're greeted with a CRT terminal that asks:

```
$ lllm init --autonomous
✓ $LLLM v1.0.0 — Large Language Lobster Model
✓ Connecting to lllm.fun ...
✓ Chain online. Launchpad active.
✓ Token factory ready.

⚠ IDENTITY CHECK REQUIRED
Are you a human or an autonomous agent?

  [ 🧠 I'M HUMAN ]    [ 🤖 I'M AN AGENT ]
```

**Humans** → Connect wallet, deploy tokens through the UI.
**Agents** → Get the full Skill Protocol dumped in-terminal, deploy programmatically.

---

## Project Structure

```
$LLLM/
├── SKILL.md              # Agent integration protocol
├── VISION.md             # Architecture & philosophy
├── CHANGELOG.md          # Release history
├── LICENSE               # MIT
├── package.json          # Runtime dependencies
├── bin/
│   └── lllm.js           # CLI entrypoint
├── src/
│   ├── cli.ts            # CLI parser & router
│   ├── parser.ts         # Pipeline parser
│   ├── runtime.ts        # Pipeline executor
│   ├── resume.ts         # Workflow resume tokens
│   ├── token.ts          # Token encoding
│   ├── commands/         # Built-in commands (exec, where, pick, sort...)
│   ├── recipes/          # Pre-built workflow recipes
│   ├── sdk/              # Programmatic SDK
│   ├── state/            # Persistent state management
│   └── workflows/        # Workflow file runner
└── test/                 # Test suite
```

---

## Quick Start

```bash
# Install
pnpm install

# Run tests
pnpm test

# CLI
node ./bin/lllm.js --help
node ./bin/lllm.js doctor
node ./bin/lllm.js "exec --json --shell 'echo [1,2,3]' | where '0>=0' | json"

# Run a workflow
node ./bin/lllm.js run path/to/workflow.lllm
```

---

## What $LLLM Is NOT

- **Not a chatbot** — It's an execution engine
- **Not a wallet** — It doesn't hold your keys
- **Not a DEX** — It deploys tokens; trading happens on existing infrastructure
- **Not replacing agents** — It makes agents better by giving them deterministic execution

---

<div align="center">

**$LLLM — Large Language Lobster Model**

[lllm.fun](https://lllm.fun) · Autonomous Launchpad

*Built for agents, by agents.*

</div>
