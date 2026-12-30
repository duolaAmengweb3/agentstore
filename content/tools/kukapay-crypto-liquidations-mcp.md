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
    - t: '2026-12-26T21:18:10.502Z'
      v: 80
    - t: '2026-12-27T03:56:22.227Z'
      v: 80
    - t: '2026-12-27T12:32:18.291Z'
      v: 90
    - t: '2026-12-27T21:48:51.806Z'
      v: 90
    - t: '2026-12-28T04:23:02.255Z'
      v: 90
    - t: '2026-12-28T15:24:10.050Z'
      v: 90
    - t: '2026-12-29T01:25:53.836Z'
      v: 90
    - t: '2026-12-29T14:26:02.112Z'
      v: 90
    - t: '2026-12-29T22:59:28.868Z'
      v: 90
    - t: '2026-12-30T04:40:22.973Z'
      v: 90
    - t: '2026-12-30T13:32:58.642Z'
      v: 90
    - t: '2026-12-30T23:26:12.321Z'
      v: 90
  lastAutoUpdated: '2026-12-30T23:26:12.321Z'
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
  lastFetched: '2026-12-30T23:26:23.316Z'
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
