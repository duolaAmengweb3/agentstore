---
slug: kraken-cli
name: Kraken CLI
author: krakenfx
category: cex
icon: "\U0001F991"
official: true
score: 9.1
tagline_en: >-
  Rust single-binary CLI with built-in MCP, NDJSON output — first truly
  AI-native CLI
tagline_zh: 'Rust 单文件二进制,内置 MCP,NDJSON 输出 — 首个真正 AI-native 的 CLI'
metrics:
  githubStars: 1085
  weeklyGrowthPct: 10
  lastPush: '2026-12-10T18:19:47Z'
  archived: false
  _history:
    - t: '2026-12-14T12:01:32.953Z'
      v: 9870
    - t: '2026-12-15T13:37:53.875Z'
      v: 10060
    - t: '2026-12-16T08:18:38.481Z'
      v: 10270
    - t: '2026-12-16T20:41:53.985Z'
      v: 10420
    - t: '2026-12-17T04:21:26.215Z'
      v: 10460
    - t: '2026-12-17T12:14:51.630Z'
      v: 10520
    - t: '2026-12-17T21:43:36.982Z'
      v: 10630
    - t: '2026-12-18T03:40:59.141Z'
      v: 10660
    - t: '2026-12-18T11:53:30.565Z'
      v: 10710
    - t: '2026-12-18T17:16:45.476Z'
      v: 10770
    - t: '2026-12-18T21:30:31.749Z'
      v: 10810
    - t: '2026-12-19T03:37:11.262Z'
      v: 10850
  lastAutoUpdated: '2026-12-19T03:37:11.262Z'
fetch:
  github: krakenfx/kraken-cli
readme:
  about: >-
    Trade Kraken from your terminal or connect it to Grok Bot, Claude, Cursor,
    and Codex. One install covers crypto, xStocks\*, forex, and futures with
    built-in MCP, structured JSON output, and live-price paper trading that
    needs no account.
  examples:
    - kraken ticker BTCUSD
    - kraken orderbook BTCUSD --count 10
    - PAPER_FEE_RATE=0.004
    - export KRAKEN_WORKSPACE=sandbox
    - kraken paper buy BTCUSD 0.01
    - kraken workspace status
    - unset KRAKEN_WORKSPACE
    - '}'
  installCmd: >-
    curl --proto '=https' --tlsv1.2 -LsSf
    https://github.com/krakenfx/kraken-cli/releases/latest/download/kraken-cli-installer.sh
    | sh

    source "$HOME/.cargo/env"

    kraken ticker BTCUSD
  lastFetched: '2026-12-19T03:37:21.441Z'
repoInfo:
  language: Rust
  license: MIT
  topics:
    - ai-agents
    - algorithmic-trading
    - claude
    - claude-code
    - cli
    - codex
    - crypto
    - cryptocurrency
  contributors: 5
  openIssues: 12
  archived: false
  createdAt: '2026-03-06T22:18:12Z'
  defaultBranch: main
summary_en: >-
  The developer experience benchmark for CEX agent tools. Zero-dependency Rust
  binary, NDJSON output (machine-first), built-in stdio MCP, danger-action
  confirmation by default. Covers crypto + 79 tokenized stocks + forex + 317
  perp contracts. Worth studying as a reference architecture.
summary_zh: >-
  整个 CEX 圈开发者体验天花板。Rust 零依赖单文件、NDJSON 输出(machine-first)、内置 stdio
  MCP、默认模式下危险操作要确认。覆盖 crypto / 股票 / 外汇 / 永续 317 合约。架构值得抄。
---


## Kraken CLI

The first AI-native CLI for crypto, stocks, forex

> 首个 AI 原生 CLI,覆盖加密 / 股票 / 外汇
