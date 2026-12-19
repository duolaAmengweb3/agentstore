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
    - t: '2026-12-16T20:41:54.713Z'
      v: 50
    - t: '2026-12-17T04:21:26.846Z'
      v: 50
    - t: '2026-12-17T12:14:52.451Z'
      v: 50
    - t: '2026-12-17T21:43:37.663Z'
      v: 50
    - t: '2026-12-18T03:40:59.827Z'
      v: 50
    - t: '2026-12-18T11:53:31.301Z'
      v: 50
    - t: '2026-12-18T17:16:46.152Z'
      v: 50
    - t: '2026-12-18T21:30:32.693Z'
      v: 50
    - t: '2026-12-19T03:37:11.902Z'
      v: 50
    - t: '2026-12-19T11:23:35.389Z'
      v: 50
    - t: '2026-12-19T16:25:52.167Z'
      v: 50
    - t: '2026-12-19T20:48:44.168Z'
      v: 50
  lastAutoUpdated: '2026-12-19T20:48:44.168Z'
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
  lastFetched: '2026-12-19T20:48:55.395Z'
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
