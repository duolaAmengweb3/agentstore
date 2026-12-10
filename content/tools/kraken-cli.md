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
  githubStars: 936
  weeklyGrowthPct: 10
  lastPush: '2026-12-10T18:19:47Z'
  archived: false
  _history:
    - t: '2026-12-05T15:03:33.287Z'
      v: 8490
    - t: '2026-12-05T23:44:31.347Z'
      v: 8510
    - t: '2026-12-06T05:27:17.481Z'
      v: 8540
    - t: '2026-12-06T15:04:42.826Z'
      v: 8560
    - t: '2026-12-06T23:50:27.948Z'
      v: 8610
    - t: '2026-12-07T05:49:19.219Z'
      v: 8630
    - t: '2026-12-07T18:13:19.459Z'
      v: 8720
    - t: '2026-12-08T09:30:17.531Z'
      v: 8840
    - t: '2026-12-08T22:57:43.929Z'
      v: 8970
    - t: '2026-12-09T09:09:03.965Z'
      v: 9050
    - t: '2026-12-10T02:11:40.579Z'
      v: 9230
    - t: '2026-12-10T21:50:48.640Z'
      v: 9360
  lastAutoUpdated: '2026-12-10T21:50:48.640Z'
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
  lastFetched: '2026-12-10T21:51:00.401Z'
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
  openIssues: 8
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
