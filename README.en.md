# EasyQuant

[中文](README.md) · **English**

[Consumer app](https://trade.goeasyquant.com) · [Website](https://www.goeasyquant.com/en/) · [Admin console](https://console.goeasyquant.com) · [AI research](https://www.goeasyquant.com/en/ai.html) · [AlphaSpec (open source)](https://github.com/openalpha-dev/alphaspec) · [EasyQuant Research (open source)](https://github.com/openalpha-dev/easyquant-research)

EasyQuant is a multi-tenant quantitative trading platform covering both **end-user strategy experience** and **institutional operations**. It also ships an **AI research layer** — an MCP research engine and AlphaSpec, an auditable strategy contract — so ideas produced by LLMs and research agents go through the same gate and the same execution base.

> **Current status: project introduction first, code not public yet.**
> This repository publishes product positioning, architecture and module planning for technical exchange. Code and deployment docs will be released in stages, module by module.
> Capabilities described here reflect the current design and working prototype; some broker and market-data adapters are still being validated and are not all turnkey.

## What you can do (end-user view)

- **Discover and configure strategies**: set parameters from templates or the strategy DSL, read the strategy description and runtime status.
- **Backtest**: run historical backtests and inspect equity curves, drawdowns, trade lists and reports.
- **Track paper trading**: watch signal triggers, orders and positions in a paper environment at low cost.
- **Watch signals and markets**: surface opportunities and risks around your universe (depends on which modules are enabled).
- **AI assistance**: an optional RAG help/knowledge base lowers the learning curve.

## Platform capabilities (operations view)

- **Multi-tenancy and accounts**: tenant isolation, users and permissions, quotas and plans.
- **Strategy governance**: instances, DSL drafts/versions/activation, templates and parameters.
- **Market data management**: multiple feeds, tick/1m bar ingestion, quality scans and backfill jobs.
- **Execution and risk**: paper execution, live gateway skeletons (CTP/QMT/XTP/TORA/OpenCTP and more), pre-trade risk chain, risk events and audit.
- **Operations and observability**: job scheduling, alert center, runtime metrics, Prometheus/Grafana.

## AI research: MCP engine and the AlphaSpec contract

Models, factors and agents propose ideas. Everything between a signal and a real fill — sizing, rebalancing, risk, execution, ledger and reconciliation — is handled by the same system. You do not need to migrate your research stack; just hand over the result.

### EasyQuant Research: an open client for the research engine

Run stock screening, portfolio backtests, timing backtests and factor diagnostics from any agent via MCP, an Agent Skill or the CLI. Results can be written as AlphaSpec drafts and passed to the platform gate.

- **Four capabilities**: screening, portfolio backtest, timing backtest, factor diagnostics — across A-shares, onshore ETFs, US/HK equities and futures.
- **Three integration paths**: MCP server, Agent Skill, CLI/Python — works with Claude Code, Cursor, Codex, WorkBuddy and similar agents.
- **Research only**: no order or account tools. Results become strategy drafts; they never create or start a strategy.
- **Reproducible**: every result carries `spec_hash`, `data_asof` and `caveats`.

```bash
pip install "easyquant-research[mcp]"

easyquant-research fields --market cn_stock --search roe   # offline field lookup, no quota used
easyquant-research screen --condition "(roe_yearly > 15) * (close > MA(close, 60))"
easyquant-research-mcp                                     # expose the tools to your agent
```

Repository: [openalpha-dev/easyquant-research](https://github.com/openalpha-dev/easyquant-research) (Apache-2.0)

### AlphaSpec: an auditable contract between AI and live trading

A strategy is not code; it is a declarative JSON document — which indicators, what entry and exit conditions, how stops and sizing work, which market to trade. The specification, validator, indicator catalog and examples are open source under Apache-2.0.

- **Validated up front**: know whether the document is structurally valid before running anything.
- **LLM-friendly**: constrained by JSON Schema, so generated documents are structurally legal.
- **Diffable**: see exactly which parameter changed between two versions.
- **Review a document, not code**: no executable code means no injection surface.
- **Look-ahead blocked at validation**: using unclosed data for a higher timeframe is rejected on submit.

Four contracts, each with a JSON Schema: strategy artifact, daily score, gate result and execution evidence.

```bash
pip install alphaspec

alphaspec validate strategy.json           # offline validation
alphaspec submit strategy.json --evaluate  # submit and request platform evaluation
alphaspec evidence --artifact 42           # what actually happened in production
```

Repository: [openalpha-dev/alphaspec](https://github.com/openalpha-dev/alphaspec) (Apache-2.0)

### The gate: AI generates at scale, so the gate gets stricter

An AI can produce hundreds of candidates at once, and searching itself manufactures good-looking backtests. The gate therefore never trusts self-reported numbers — the platform recomputes everything under one set of rules.

- **Platform-chosen window**: in-sample plus a recent out-of-sample period; submitters cannot pick the range.
- **Out-of-sample check**: out-of-sample performance may not be materially weaker.
- **Multiple-comparison correction**: Deflated Sharpe adjustment by declared trial count — the more you tried, the higher the bar.
- **Realistic fills**: T+1, price limits, board lots and minimum commission are applied.
- **Passing only reaches paper**: the resulting paper strategy is created disabled and started by a human.

A low pass rate is the point. Whether a signal comes from a researcher, a rule or an AI, it takes the same path and the same gate.

### Permission model

| Capability | Agent | Notes |
|---|---|---|
| Read market data, factors, indicator catalog | Open | Same data permissions as the logged-in user |
| Submit strategy documents, upload daily scores | Open | Schema and rule validation on submit; illegal documents are rejected |
| Backtest and gate evaluation | Platform recompute | Window chosen by the platform; no self-reported numbers; daily quota |
| Read execution evidence | Open | On-time runs, reject reasons and advice, target deviation, slippage, fills |
| Promote to paper strategy | Must pass the gate | Only platform-approved strategies; created disabled |
| Start or stop a strategy | Not available | Confirmed by a human in the console |
| Place orders, change account-level risk | Never | Orders only come from running strategies and pass the same pre-trade risk chain |

## Architecture

The platform shares one research-trading-ledger core across the consumer portal, admin console, mini program and agents.

![EasyQuant platform architecture](images/fig3-architecture.svg)

## Research-to-execution loop

EasyQuant is not only about producing signals; it connects validation, execution, bookkeeping and review after the signal.

![EasyQuant research-to-execution loop](images/fig4-closed-loop.svg)

Typical data flow:

```text
market feed/tick -> ingest & aggregate (1m bar) -> strategy evaluation (DSL/template)
      -> pre-trade risk -> paper/live execution -> orders/fills/positions/cash -> monitoring & review
```

## Below the waterline

The hard part of a quant system is usually not the signal: data quality, execution paths, risk constraints, ledger consistency and observability are.

![EasyQuant engineering below the signal](images/fig2-below-waterline.svg)

## Supported markets

The consumer app groups markets into four buckets. Switching a group also switches the account, menus, and the markets available for strategies and universes. The A-share group is always on; the other three are controlled by feature flags.

| Group | Markets | Settlement | Direction | Lot | Price limits | Account | Data |
|---|---|---|---|---|---|---|---|
| A-shares | `cn_stock` `cn_etf` `cn_convbond` | Stocks and ETFs T+1; convertible bonds T+0 | Long only | 100 shares / 100 units / 10 bonds | 10% / 20% / 30%; no fills at the limit | CNY cash, fully funded | Daily + 60/30/15/5-minute; forward / backward / no adjustment |
| US equities | `us_equity` | T+0 intraday round trips | Long only (shorting not enabled) | 1 share | None | USD account, portfolio converted to CNY | Daily (minute bars not enabled); S&P 500 benchmark by default |
| HK equities | `hk_stock` | T+0 | Long only | Per instrument master data (100 / 200 / 4000 shares…) | Exchange rules | HKD account | Daily; Hang Seng benchmark by default |
| Futures | `cn_future` | T+0, multiple opens and closes per day | Long and short | From 1 contract, P&L by contract multiplier | Per contract | CNY margin account, daily mark-to-market | Daily (dominant continuous, roll-adjusted); ~90 products, 5 years |

> Settlement, lot size, tick size, commission, stamp duty and slippage come from execution and cost configuration — the same values used by backtests, paper fills and previews, adjustable per account. Capability rows reflect what the engine actually supports, not feature flags; that is why US shorting and US/HK minute bars are marked unavailable.

### Research engine (MCP) coverage and limits

MCP screening, backtests and factor diagnostics cover A-shares, ETFs, US/HK equities and futures, with different field sets and liquidity gates:

| Market | Fields | Point-in-time liquidity gate | Notes |
|---|---|---|---|
| A-shares | Price/volume + valuation, fundamentals, global factors | None | The only market with factor strategies, dynamic universes and pattern recognition |
| ETF | Price/volume + fund shares/scale + CSI 300 / SSE index | None | Only `ETF_MOM_RA` among global factors |
| US equities | Price/volume only | 20-day average turnover ≥ USD 10M and unadjusted price ≥ USD 5 | Minute bars not enabled |
| HK equities | Price/volume only | 20-day average turnover ≥ HKD 10M and unadjusted price ≥ HKD 1 | Daily |
| Futures | Price/volume only | 20-day average turnover ≥ CNY 1B | Dominant continuous contracts |

> Using an A-share field (e.g. `roe`) in a price/volume-only market makes the condition silently never match, so MCP and the canvas reject it at the entry point. The gate is evaluated per rebalance date using that day's 20-day average turnover and unadjusted price — no future data.

### Other modeled markets

Listed options (`cn_option`) and crypto spot (`crypto_spot`) are modeled in the platform — contract multipliers, margin and 24/7 sessions are in place — but are not yet exposed in the consumer market switcher.

## Modules

| Module | Description |
|---|---|
| Market data ingest | Adapter skeletons for AllTick / Infoway / Sina / Tushare / Coinbase / SimNow and more (availability depends on config and credentials) |
| Market data storage | TimescaleDB for ticks and 1m bars, with aggregation and backfill jobs |
| Strategy engine | DSL (`params / indicators / entry / exit`) evaluated with Ta4j; versioned publish/activate |
| Event-driven execution | Strategy evaluation driven by closed 1m bars; paper and live gateway paths |
| Backtesting | Async backtest jobs, stored results and report queries |
| Risk | Pluggable pre-trade rules and a pre-check chain, with audit records |
| Accounts and cash | Cash accounts, ledger entries, positions, NAV snapshots |
| Factor service | Python (FastAPI) factor service for computation and research extensions |
| Execution gateway | Python (FastAPI) gateway for CTP/QMT/XTP/TORA/OpenCTP and similar (optional) |
| AI help | RAG help built on Spring AI + pgvector (optional) |
| Research MCP | Screening, portfolio/timing backtests and factor diagnostics via MCP, Agent Skill or CLI; research only |
| Strategy contract | AlphaSpec declarative JSON contract, offline validator and platform gate (Apache-2.0) |
| Observability | Actuator / Prometheus / Grafana / job run records |

## Core features

**Strategy and research**

- Declarative DSL (`params / indicators / entry / exit`) with Ta4j indicators, versioned publish and activation
- Factor stack: Python factor service, factor diagnostics (IC, layered returns, decay), factor-plus-rule screening
- Backtests: async jobs, realistic cost model, in-sample/out-of-sample split, parameter sweeps and overfitting checks
- One strategy definition shared by backtest, paper and live — no three-way logic drift

**Execution**

- Evaluation driven by **closed 1m bar events**, not timer polling
- Paper and live modes behind a single order entry point that checks gateway capability and reserves risk budget
- Algo execution: TWAP / VWAP / POV / Iceberg / Sliced, plus TIF, conditional orders and multi-leg combinations
- Broker gateways: CTP / OpenCTP / QMT / XTP / TORA / EMT / PTrade / IBKR

**Risk and ledger**

- Pre-trade rule chain, budget reservation, per-strategy and portfolio circuit breakers, concentration and adaptive thresholds
- Cash accounts, ledger entries, positions, NAV snapshots and daily reconciliation
- Full audit trail: every order traces back to its reason, risk decision and execution result

**Data**

- Multiple market feeds; ticks stored and aggregated into 1m bars by trading session
- Quality scans, gap backfill, adjustment factors, suspension and price-limit detection
- TimescaleDB partitioning and compression; daily queries prune chunks by `trade_date`

**Platform and operations**

- Tenant isolation, RBAC, plan quotas
- Job scheduling with four cluster semantics (singleton / leader / local / sharded), distributed locks and feature flags
- Alert center, Prometheus / Grafana metrics, job run records

**AI research**

- Research MCP: screening, portfolio/timing backtests, factor diagnostics — read-only
- AlphaSpec contract, offline validator and platform gate recomputation
- Tiered permissions: research open, submission gated, order placement never

## Tech stack

- **Backend**: Java 21, Spring Boot 3.4.x, MyBatis-Plus, Flyway, Redis, TimescaleDB/PostgreSQL
- **Admin web**: Vue 3, TypeScript, Vite, Element Plus, ECharts
- **Consumer web**: Vue 3, TypeScript, Vite, Tailwind CSS, ECharts
- **Mini program**: Uni-app (WeChat build)
- **Python services**: FastAPI (factor service / execution gateway)
- **AI and contracts**: Spring AI + pgvector (RAG), MCP (remote research tools), AlphaSpec JSON Schema
- **Infrastructure**: Docker Compose, Prometheus, Grafana, pgAdmin

## Repository layout

> Planned module layout; code will be published in stages.

```text
.
├── backend/
│   ├── easyquant-backend/          # Java multi-module backend (Maven aggregator)
│   │   ├── easyquant-app/          # Spring Boot bootstrap, wiring, resources, tests
│   │   ├── easyquant-bff-admin/    # Admin API
│   │   ├── easyquant-bff-consumer/ # Consumer API
│   │   ├── easyquant-bff-agent/    # Agent / MCP API
│   │   ├── easyquant-strategy-runtime/
│   │   ├── easyquant-execution/
│   │   ├── easyquant-market-data/
│   │   ├── easyquant-platform-core/
│   │   └── ...                     # remaining domain and platform modules
│   ├── easyquant-factor-py/        # Python factor service
│   └── easyquant-execution-py/     # Python execution gateway
├── frontend/
│   ├── easyquant-web/              # Admin console
│   ├── easyquant-consumer-web/     # Consumer portal
│   └── easyquant-uniapp/           # Mini program
├── docs/                           # architecture, product, runbook, roadmap
├── deploy/                         # deployment assets
└── docker-compose.yml              # local/demo orchestration
```

The backend is a Maven multi-module build whose dependency direction is enforced by the build itself (market data, strategy runtime, execution, risk, platform capabilities, BFF).

## Quick start

This stage is about project and architecture presentation; platform code is not public yet and there is no installable package or image.

- **Try online**: [consumer app](https://trade.goeasyquant.com) · [admin console](https://console.goeasyquant.com) (accounts are provisioned by the platform; demo booking available on the website)
- **Use the AI research tools now**: `pip install "easyquant-research[mcp]"`, or `pip install alphaspec` for offline contract validation
- **Read the design notes**: [AI research and AlphaSpec](https://www.goeasyquant.com/en/ai.html) · [blog](https://www.goeasyquant.com/blog/)

Planned at release:

- **One-command Docker demo** (base services + sample data + browsable consumer/admin UI)
- **Local development** (backend / frontend / Python services started per module)
- **Minimal runnable demo** (backtest and paper flow without private feeds or broker credentials)

For early conversations (product direction, architecture, partnership or trial), open a GitHub issue.

## Website and docs

- **Consumer app**: [trade.goeasyquant.com](https://trade.goeasyquant.com) — the individual-user entry point for strategies, backtests, paper tracking and AI research
- **Website**: [www.goeasyquant.com](https://www.goeasyquant.com) · [English](https://www.goeasyquant.com/en/)
- **Product and capabilities**: [AI research and AlphaSpec](https://www.goeasyquant.com/en/ai.html) · [platform](https://www.goeasyquant.com/en/system.html) · [ecosystem and supported gateways](https://www.goeasyquant.com/en/ecosystem.html)
- **Blog**: [www.goeasyquant.com/blog](https://www.goeasyquant.com/blog/)
- **Open source**: [AlphaSpec spec, validator and examples](https://github.com/openalpha-dev/alphaspec) · [EasyQuant Research client](https://github.com/openalpha-dev/easyquant-research)

> While the code is closed, architecture notes, runbooks and user guides are not published in this repository; they will be synced later.

## Who it is for

- Teams building a **quant trading platform or quant SaaS**
- Engineers studying **strategy DSLs, event-driven execution, risk chains and market-data ingestion**
- Teams that want to **connect LLM or agent output to real execution** with gating, audit and a closed ledger
- Developers building a **consumer quant product** on top of an existing base
- Teams that need to deploy and extend research tooling in a private environment

## Roadmap

- Fuller multi-tenant commercialization (plans, quotas, billing, audit)
- More stable real-time data and event-driven paths
- More markets and broker adapters behind a unified execution abstraction
- Stronger backtest/simulation consistency and explainability
- AI research loop: broader market and tool coverage in the research MCP, with execution evidence fed back to agents
- Hardening the gate: multiple-comparison correction, realistic fills and out-of-sample checks

Actual progress follows the website and future repository content.

## Security and compliance

- Never commit keys, tokens, broker credentials or production account data; use `.env.example` as the template.
- Default passwords and sample config are for local development only; change them before deploying.
- Broker and data-feed integrations involve account permissions and compliance requirements; make sure you hold the necessary licenses and authorization.
- This project is not investment advice and promises no returns.

## Disclaimer

This project is for technical research, engineering exchange and system-building reference only. Quantitative, paper and live trading all carry risk; historical backtests do not represent future performance. Any trading losses, data errors, system failures, compliance issues or other damages arising from use of this project are borne by the user.

## Open-source plan

- [x] Publish product introduction and website ([goeasyquant.com](https://www.goeasyquant.com))
- [x] Open source AlphaSpec strategy contract ([Apache-2.0](https://github.com/openalpha-dev/alphaspec))
- [x] Open source EasyQuant Research client ([Apache-2.0](https://github.com/openalpha-dev/easyquant-research))
- [ ] Publish architecture and user documentation
- [ ] Prepare a public demo environment and sample data
- [ ] Release backend / admin / consumer / Python code module by module
- [ ] Provide a minimal runnable Docker demo

Star or watch the repo for progress.

## License

While the platform code is closed, the contents of this repository are “all rights reserved”; contact the owner before commercial use, redistribution or partnership.

The separately open-sourced components use Apache-2.0: [AlphaSpec](https://github.com/openalpha-dev/alphaspec), [EasyQuant Research](https://github.com/openalpha-dev/easyquant-research). A license for the platform code will be added when it is released.
