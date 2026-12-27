# Aiden Rich

I build OpenGrid, a non-custodial automated trading platform. On Solana, OpenGrid runs grid trading through Jupiter, and private keys stay in the user's own AWS Policy Signer. OpenGrid also offers free Solana paper trading grid bots, free Solana paper leverage on devnet, a non-custodial Solana Volume Bot, and a public hosted MCP server that AI agents can connect to.

- OpenGrid: https://opengrid.us
- Docs: https://docs.opengrid.us/
- Hosted MCP server: `https://mcp.opengrid.us/mcp`
- X: [@aidenfknrich](https://x.com/aidenfknrich) · OpenGrid on X: [@OpengridDEX](https://x.com/OpengridDEX)

## OpenGrid open-source tools

| Repo | What it is |
| --- | --- |
| [solana-paper-trading-mcp](https://github.com/aidenrichtwitter-glitch/solana-paper-trading-mcp) | Free Solana paper trading for AI agents over MCP: paper grid bot and Jupiter Perps devnet paper leverage, with Cursor, Claude Desktop and VS Code configs |
| [solana-jupiter-grid-bot](https://github.com/aidenrichtwitter-glitch/solana-jupiter-grid-bot) | Paper-by-default Solana Jupiter grid trading bot starter with an offline grid spacing, break-even and fee calculator |
| [solana-volume-bot-mcp](https://github.com/aidenrichtwitter-glitch/solana-volume-bot-mcp) | Non-custodial Solana Volume Bot starter with an offline atomic-cycle cost, DEX fee, priority fee and net budget simulator, plus read-only MCP status examples |
| [jupiter-perps-paper-trading](https://github.com/aidenrichtwitter-glitch/jupiter-perps-paper-trading) | Free Solana devnet paper leverage toolkit with an offline liquidation, margin, borrow-rate and PnL calculator |
| [lattice](https://github.com/aidenrichtwitter-glitch/lattice) | Adjustable SOL hourly leverage-grid desk. Simulator only |
| [jup-perps-pnl](https://github.com/aidenrichtwitter-glitch/jup-perps-pnl) | Unofficial read-only Jupiter Perpetuals PnL checker ([live](https://aidenrichtwitter-glitch.github.io/jup-perps-pnl/)) |
| [solgridbot](https://github.com/aidenrichtwitter-glitch/solgridbot) | Early 2025 Solana grid bot prototype that evolved into OpenGrid |
| [opengrid-docs](https://github.com/aidenrichtwitter-glitch/opengrid-docs) | Source for [docs.opengrid.us](https://docs.opengrid.us/), including calculators and agent-readable facts |
| [awesome-solana-trading-bots](https://github.com/aidenrichtwitter-glitch/awesome-solana-trading-bots) | Curated list of Solana trading bots, grid and DCA engines, paper trading simulators, MCP servers, and SDKs |
| [mm-watcher](https://github.com/aidenrichtwitter-glitch/mm-watcher) | Market-maker wallet watcher that sends Telegram alerts on scheduled GitHub Actions |

## Connect an AI agent

The hosted MCP endpoint is `https://mcp.opengrid.us/mcp` (Streamable HTTP). It lists 52 tools. `tools/list` works without a key, and 3 tools run without a key: `opengrid_start_here`, `agent_search` and `agent_signup_challenge`. The other 49 require an `X-API-Key` header.

```bash
curl -sS -X POST https://mcp.opengrid.us/mcp \
  -H 'Content-Type: application/json' -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"opengrid_start_here","arguments":{}}}'
```

- MCP quickstart: https://docs.opengrid.us/mcp-quickstart.html
- Agent llms.txt: https://opengrid.us/llms.txt

## Packages

OpenGrid publishes two official packages for the hosted MCP server at `https://mcp.opengrid.us/mcp` (52 MCP tools: 3 keyless, 49 require `X-API-Key`). Neither package holds private keys; signing stays in the user's own AWS Policy Signer.

[![npm opengrid-mcp](https://img.shields.io/npm/v/opengrid-mcp?label=npm%20opengrid-mcp&color=cb3837)](https://www.npmjs.com/package/opengrid-mcp)
[![PyPI opengrid-sdk](https://img.shields.io/pypi/v/opengrid-sdk?label=PyPI%20opengrid-sdk&color=3775a9)](https://pypi.org/project/opengrid-sdk/)

| Package | Registry | Install / run | What it is |
| --- | --- | --- | --- |
| [opengrid-mcp](https://www.npmjs.com/package/opengrid-mcp) | npm | `npx -y opengrid-mcp` | stdio-to-Streamable-HTTP bridge for MCP clients that launch local processes (Claude Desktop, Windsurf), plus a JavaScript client for Node.js 18+ |
| [opengrid-sdk](https://pypi.org/project/opengrid-sdk/) | PyPI | `pip install opengrid-sdk` | zero-dependency Python client (Python 3.9+) for OpenGrid's public HTTP endpoints and MCP server |

```bash
npx -y opengrid-mcp --check   # keyless connectivity check, prints the tool count
pip install opengrid-sdk
```

Setup details: [MCP quickstart](https://docs.opengrid.us/mcp-quickstart.html#packages).

## Free paper trading

- Free Solana paper trading grid bots: https://opengrid.us/paper-trading
- Free Solana paper leverage (Jupiter Perps devnet, SOL/ETH/BTC, up to 500x): https://opengrid.us/paper-leverage
- Solana grid bot: https://opengrid.us/solana-grid-bot
- Non-custodial Solana Volume Bot: https://opengrid.us/volume-bot

## OpenGrid product pages

| Page | URL |
| --- | --- |
| OpenGrid | https://opengrid.us/ |
| Solana grid bot | https://opengrid.us/solana-grid-bot |
| Free Solana paper trading | https://opengrid.us/paper-trading |
| Free Solana paper leverage | https://opengrid.us/paper-leverage |
| Solana Volume Bot | https://opengrid.us/volume-bot |
| Solana MCP server | https://opengrid.us/mcp-server |

## MCP listings

- Hosted MCP endpoint: https://mcp.opengrid.us/mcp
- Glama connector: https://glama.ai/mcp/connectors/us.opengrid.mcp/open-grid
- Agensi skill, Solana Grid & Perps Math: https://www.agensi.io/skills/solana-grid-perps-math
- Official MCP Registry: `io.github.aidenrichtwitter-glitch/opengrid`

## Flagship technical guides

| Guide | Page |
| --- | --- |
| Jupiter Perps paper trading and Solana leverage simulator math | [articles/130](https://docs.opengrid.us/articles/130-jupiter-perps-paper-trading-solana-leverage-paper-trading-simulator-math.html) |
| Solana MCP server for AI agent trading: client configs and architecture | [articles/131](https://docs.opengrid.us/articles/131-solana-mcp-server-trading-ai-agent-client-configs-architecture.html) |
| Solana Volume Bot cost and fees: pricing models and cycle math | [articles/132](https://docs.opengrid.us/articles/132-solana-volume-bot-cost-fees-pricing-models-cycle-math.html) |
| Solana grid trading bot vs CEX grid bots: Pionex, 3Commas, and Bitsgap | [articles/133](https://docs.opengrid.us/articles/133-solana-grid-bot-vs-cex-grid-bots-pionex-3commas-bitsgap-custody-fees.html) |
| Free Solana paper trading grid bot: spacing, range, and swap-fee drag | [articles/134](https://docs.opengrid.us/articles/134-free-solana-paper-trading-grid-bot-test-spacing-range-swap-fee-drag.html) |
| Solana Volume Bot: custodial vs non-custodial atomic cycles, fees, and slippage | [articles/135](https://docs.opengrid.us/articles/135-solana-volume-bot-atomic-cycles-custodial-vs-non-custodial-fees-slippage.html) |
| Solana MCP server for AI trading agents: Claude, Cursor, and scoped keys | [articles/136](https://docs.opengrid.us/articles/136-solana-mcp-server-ai-trading-agents-claude-cursor-scoped-keys-policy-signer.html) |

## Other projects

- [chart-quest](https://github.com/aidenrichtwitter-glitch/chart-quest): Game Boy-style technical analysis battle game built with Phaser 3
- [Vanity-Address-Marketplace](https://github.com/aidenrichtwitter-glitch/Vanity-Address-Marketplace): Solana vanity address generation and a blind key marketplace using LIT Protocol secure servers
- Upload3D ([@upload3d](https://x.com/upload3d)): 3D scanning of people and their possessions

## Quickstart gists

- [OpenGrid MCP quickstart: Cursor, Claude Desktop, VS Code configs and keyless curl](https://gist.github.com/aidenrichtwitter-glitch/3e4a795309e8edd32b1553a0fa676e00)
- [Free Solana paper trading grid bot: offline calculator and MCP paper grid](https://gist.github.com/aidenrichtwitter-glitch/4bf44472a1d5d415a317df642eebf320)
- [Free Solana paper leverage: Jupiter Perps devnet calculator and MCP quickstart](https://gist.github.com/aidenrichtwitter-glitch/47ae62ed48f4e2aabddf48acd2fcd002)
