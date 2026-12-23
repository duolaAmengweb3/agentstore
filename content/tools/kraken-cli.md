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
  githubStars: 1151
  weeklyGrowthPct: 5
  lastPush: '2026-12-10T18:19:47Z'
  archived: false
  _history:
    - t: '2026-12-20T03:19:19.169Z'
      v: 10910
    - t: '2026-12-20T11:30:04.440Z'
      v: 10910
    - t: '2026-12-20T16:42:20.789Z'
      v: 10920
    - t: '2026-12-20T21:00:09.778Z'
      v: 10920
    - t: '2026-12-21T03:41:18.195Z'
      v: 10930
    - t: '2026-12-21T14:00:36.567Z'
      v: 11020
    - t: '2026-12-21T23:58:30.391Z'
      v: 11130
    - t: '2026-12-22T05:57:41.498Z'
      v: 11150
    - t: '2026-12-22T13:36:34.930Z'
      v: 11250
    - t: '2026-12-22T22:41:48.613Z'
      v: 11370
    - t: '2026-12-23T04:31:13.017Z'
      v: 11390
    - t: '2026-12-23T12:59:23.896Z'
      v: 11510
  lastAutoUpdated: '2026-12-23T12:59:23.896Z'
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
  lastFetched: '2026-12-23T12:59:35.897Z'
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
