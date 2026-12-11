---
slug: kukapay-polymarket-predictions-mcp
name: Polymarket Predictions MCP
author: kukapay
category: data
icon: "\U0001F3AF"
official: false
score: 6.8
tagline_en: 'kukapay''s Polymarket odds query (read-only, no trading)'
tagline_zh: 'kukapay 的 Polymarket 赔率查询(只读,不交易)'
metrics:
  githubStars: 5
  lastPush: '2025-09-23T08:30:54Z'
  archived: false
  _history:
    - t: '2026-12-05T23:44:31.896Z'
      v: 50
    - t: '2026-12-06T05:27:18.182Z'
      v: 50
    - t: '2026-12-06T15:04:43.507Z'
      v: 50
    - t: '2026-12-06T23:50:28.487Z'
      v: 50
    - t: '2026-12-07T05:49:19.813Z'
      v: 50
    - t: '2026-12-07T18:13:20.048Z'
      v: 50
    - t: '2026-12-08T09:30:18.157Z'
      v: 50
    - t: '2026-12-08T22:57:44.599Z'
      v: 50
    - t: '2026-12-09T09:09:04.620Z'
      v: 50
    - t: '2026-12-10T02:11:41.304Z'
      v: 50
    - t: '2026-12-10T21:50:49.386Z'
      v: 50
    - t: '2026-12-11T13:17:47.331Z'
      v: 50
  lastAutoUpdated: '2026-12-11T13:17:47.331Z'
  weeklyGrowthPct: 0
fetch:
  github: kukapay/polymarket-predictions-mcp
readme:
  about: >-
    An MCP server that delivers real-time market odds from Polymarket, enabling
    AI agents and analysts to access, compare, and act on decentralized
    prediction data.
  features:
    - >-
      Event Retrieval — Fetch Polymarket events with details (title,
      description, endDate, volume) and associated markets in a tabulated
      format.
    - >-
      Market Retrieval — Retrieve markets with key fields (question, zipped
      outcomes and outcomePrices, endDate, volume, closed) in a table.
    - >-
      Event Search — Search for events using Polymarket's /public-search
      endpoint with comprehensive query parameters.
    - >-
      Prompt Support — Includes a prompt template for analyzing specific
      markets.
    - >-
      Formatted Outputs — Uses tabulate for clean, readable table outputs and
      handles JSON parsing for outcomes and prices.
  lastFetched: '2026-12-11T13:17:59.293Z'
repoInfo:
  language: Python
  license: MIT
  topics: []
  contributors: 1
  openIssues: 0
  archived: false
  createdAt: '2025-09-23T08:30:36Z'
  defaultBranch: main
summary_en: >-
  Read-only version. For placing orders, use aryankeluskar/polymarket-mcp (the
  54,822-calls one).
summary_zh: '只读版。要下单请用 aryankeluskar/polymarket-mcp(54,822 调用那个)。'
---


## Polymarket Predictions MCP

Odds query wrapper (no trading, read-only)

> 赔率查询封装(只读,不交易)
