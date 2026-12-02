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
  githubStars: 8
  lastPush: '2025-05-06T08:53:13Z'
  archived: false
  _history:
    - t: '2026-11-27T01:24:41.878Z'
      v: 80
    - t: '2026-11-27T15:58:52.428Z'
      v: 80
    - t: '2026-11-28T00:58:02.215Z'
      v: 80
    - t: '2026-11-28T14:55:55.931Z'
      v: 80
    - t: '2026-11-28T23:15:11.864Z'
      v: 80
    - t: '2026-11-29T05:09:27.641Z'
      v: 80
    - t: '2026-11-29T14:54:55.120Z'
      v: 80
    - t: '2026-11-29T23:37:54.596Z'
      v: 80
    - t: '2026-11-30T05:47:24.157Z'
      v: 80
    - t: '2026-11-30T18:06:19.829Z'
      v: 80
    - t: '2026-12-01T13:49:53.837Z'
      v: 80
    - t: '2026-12-02T14:48:06.371Z'
      v: 80
  lastAutoUpdated: '2026-12-02T14:48:06.371Z'
  weeklyGrowthPct: 0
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
  lastFetched: '2026-12-02T14:48:19.272Z'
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
