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
  pypiMonthly: 80
  _history:
    - t: '2026-12-25T04:17:57.632Z'
      v: 149
    - t: '2026-12-25T12:57:12.231Z'
      v: 149
    - t: '2026-12-25T22:23:41.142Z'
      v: 149
    - t: '2026-12-26T04:16:05.011Z'
      v: 152
    - t: '2026-12-26T12:18:09.448Z'
      v: 152
    - t: '2026-12-26T21:18:11.361Z'
      v: 152
    - t: '2026-12-27T03:56:23.279Z'
      v: 156
    - t: '2026-12-27T12:32:19.522Z'
      v: 156
    - t: '2026-12-27T21:48:52.849Z'
      v: 156
    - t: '2026-12-28T04:23:03.033Z'
      v: 160
    - t: '2026-12-28T15:24:10.888Z'
      v: 160
    - t: '2026-12-29T01:25:55.034Z'
      v: 160
  lastAutoUpdated: '2026-12-29T01:25:55.034Z'
  lastPush: '2025-04-21T08:32:58Z'
  archived: false
  weeklyGrowthPct: 7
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
  lastFetched: '2026-12-29T01:26:06.248Z'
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
