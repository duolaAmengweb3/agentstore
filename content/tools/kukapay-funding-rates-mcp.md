---
slug: kukapay-funding-rates-mcp
name: Funding Rates MCP
author: kukapay
category: data
icon: ⚖️
official: false
score: 7.5
tagline_en: kukapay cross-CEX funding rates — one table to spot arbitrage
tagline_zh: 'kukapay 跨 CEX 资金费率合并,一张表看套利机会'
metrics:
  smitheryCalls: 1170
  githubStars: 8
  pypiMonthly: 81
  _history:
    - t: '2026-12-28T15:24:10.888Z'
      v: 160
    - t: '2026-12-29T01:25:55.034Z'
      v: 160
    - t: '2026-12-29T14:26:02.956Z'
      v: 158
    - t: '2026-12-29T22:59:29.851Z'
      v: 158
    - t: '2026-12-30T04:40:24.027Z'
      v: 158
    - t: '2026-12-30T13:32:59.739Z'
      v: 158
    - t: '2026-12-30T23:26:13.251Z'
      v: 158
    - t: '2026-12-31T04:45:56.430Z'
      v: 159
    - t: '2026-12-31T13:47:57.992Z'
      v: 159
    - t: '2026-12-31T23:03:07.953Z'
      v: 159
    - t: '2027-01-01T05:00:37.795Z'
      v: 161
    - t: '2027-01-01T14:23:08.103Z'
      v: 161
  lastAutoUpdated: '2027-01-01T14:23:08.103Z'
  lastPush: '2025-04-21T08:32:58Z'
  archived: false
  weeklyGrowthPct: 1
fetch:
  github: kukapay/funding-rates-mcp
  pypi: funding-rates-mcp
readme:
  about: >-
    An MCP server that provides real-time funding rate data across major crypto
    exchanges, enabling agents to detect arbitrage opportunities.
  features:
    - >-
      Real-Time Funding Rates — Fetches current funding across Binance, OKX,
      Bybit, Bitget, Gate and CoinEx.
    - >-
      Pivoted Table Output — Displays symbols as rows, exchanges as columns, and
      includes a Divergence column for max funding rate difference.
    - >-
      Claude Desktop Integration — Runs as an MCP server for interactive
      queries.
  lastFetched: '2027-01-01T14:23:19.061Z'
repoInfo:
  language: Python
  license: MIT
  topics: []
  contributors: 1
  openIssues: 1
  archived: false
  createdAt: '2025-04-21T08:32:37Z'
  defaultBranch: main
summary_en: >-
  Merges funding rates across 6 CEXes (Binance/OKX/Bybit/Bitget/Gate/CoinEx)
  into a markdown table with divergence column. Does NOT cover DEXes
  (Hyperliquid / dYdX / GMX) — a clear gap.
summary_zh: >-
  6 家 CEX(Binance/OKX/Bybit/Bitget/Gate/CoinEx)的 funding rate 合并输出 markdown 表 +
  divergence 列。不包括 DEX(Hyperliquid / dYdX / GMX),这是空白。
---


## Funding Rates MCP

Cross-CEX funding rates consolidated in one table

> 跨 CEX 资金费率合并成一张表
