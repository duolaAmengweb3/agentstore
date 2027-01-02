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
  githubStars: 1413
  weeklyGrowthPct: 11
  lastPush: '2026-12-10T18:19:47Z'
  archived: false
  _history:
    - t: '2026-12-29T22:59:28.902Z'
      v: 12750
    - t: '2026-12-30T04:40:23.092Z'
      v: 12810
    - t: '2026-12-30T13:32:58.721Z'
      v: 12960
    - t: '2026-12-30T23:26:12.361Z'
      v: 13150
    - t: '2026-12-31T04:45:55.345Z'
      v: 13160
    - t: '2026-12-31T13:47:57.136Z'
      v: 13340
    - t: '2026-12-31T23:03:06.908Z'
      v: 13460
    - t: '2027-01-01T05:00:36.964Z'
      v: 13540
    - t: '2027-01-01T14:23:07.102Z'
      v: 13690
    - t: '2027-01-01T23:09:49.822Z'
      v: 13930
    - t: '2027-01-02T04:34:42.940Z'
      v: 13950
    - t: '2027-01-02T12:55:02.913Z'
      v: 14130
  lastAutoUpdated: '2027-01-02T12:55:02.913Z'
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
  lastFetched: '2027-01-02T12:55:12.931Z'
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
  openIssues: 13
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
