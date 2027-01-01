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
    - t: '2026-12-28T15:24:10.732Z'
      v: 50
    - t: '2026-12-29T01:25:54.601Z'
      v: 50
    - t: '2026-12-29T14:26:02.729Z'
      v: 50
    - t: '2026-12-29T22:59:29.607Z'
      v: 50
    - t: '2026-12-30T04:40:23.746Z'
      v: 50
    - t: '2026-12-30T13:32:59.370Z'
      v: 50
    - t: '2026-12-30T23:26:13.031Z'
      v: 50
    - t: '2026-12-31T04:45:56.051Z'
      v: 50
    - t: '2026-12-31T13:47:57.799Z'
      v: 50
    - t: '2026-12-31T23:03:07.639Z'
      v: 50
    - t: '2027-01-01T05:00:37.606Z'
      v: 50
    - t: '2027-01-01T14:23:07.766Z'
      v: 50
  lastAutoUpdated: '2027-01-01T14:23:07.766Z'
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
  lastFetched: '2027-01-01T14:23:19.409Z'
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
