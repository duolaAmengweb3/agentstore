---
slug: kukapay-crypto-liquidations-mcp
name: Liquidations MCP
author: kukapay
category: data
icon: "\U0001F4A5"
official: false
score: 7
tagline_en: Binance liquidation real-time stream
tagline_zh: Binance 清算实时流
metrics:
  smitheryCalls: 312
  githubStars: 9
  lastPush: '2025-05-06T08:53:13Z'
  archived: false
  _history:
    - t: '2026-12-23T22:29:57.029Z'
      v: 80
    - t: '2026-12-24T04:38:09.309Z'
      v: 80
    - t: '2026-12-24T13:06:12.500Z'
      v: 80
    - t: '2026-12-24T22:25:52.116Z'
      v: 80
    - t: '2026-12-25T04:17:56.564Z'
      v: 80
    - t: '2026-12-25T12:57:11.403Z'
      v: 80
    - t: '2026-12-25T22:23:40.277Z'
      v: 80
    - t: '2026-12-26T04:16:04.111Z'
      v: 80
    - t: '2026-12-26T12:18:08.432Z'
      v: 80
    - t: '2026-12-26T21:18:10.502Z'
      v: 80
    - t: '2026-12-27T03:56:22.227Z'
      v: 80
    - t: '2026-12-27T12:32:18.291Z'
      v: 90
  lastAutoUpdated: '2026-12-27T12:32:18.291Z'
  weeklyGrowthPct: 13
fetch:
  github: kukapay/crypto-liquidations-mcp
readme:
  about: >-
    An MCP server that streams real-time cryptocurrency liquidation events from
    Binance, enabling AI agents to react instantly to high-volatility market
    movements.
  features:
    - >-
      Real-time Liquidation Streaming — Connects to Binance WebSocket to capture
      liquidation events.
    - >-
      Liquidation Data Storage — Maintains an in-memory list of up to 1000
      liquidation events, with no persistent storage.
    - 'Tool — get_latest_liquidations:'
    - Retrieves the latest liquidation events in a Markdown table.
    - 'Columns — Symbol, Side, Price, Quantity, Time (HH:MM:SS format).'
    - Parameters — limit (default 10).
    - 'Prompt — analyze_liquidations:'
    - >-
      Generates a prompt to analyze liquidation trends across all symbols,
      leveraging the get_latest_liquidations tool.
  lastFetched: '2026-12-27T12:32:29.613Z'
repoInfo:
  language: Python
  license: MIT
  topics: []
  contributors: 2
  openIssues: 2
  archived: false
  createdAt: '2025-05-02T07:38:40Z'
  defaultBranch: main
summary_en: >-
  Plugs into Binance's liquidation feed — which coin, which side, how big. 7
  stars, niche but valuable for high-frequency traders.
summary_zh: '接 Binance liquidation feed,看哪个币、哪个方向、多大规模爆仓。7 star,小众但高频交易者有用。'
---


## Liquidations MCP

Real-time Binance liquidation stream

> 实时 Binance 清算流
