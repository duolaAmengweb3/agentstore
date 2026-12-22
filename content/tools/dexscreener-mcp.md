---
slug: dexscreener-mcp
name: DexScreener MCP
author: openSVM
category: data
icon: "\U0001F4CA"
official: false
score: 7.7
tagline_en: 'DexScreener MCP — pair data + charts + new-pool discovery, free API'
tagline_zh: 'DexScreener MCP:pair 数据 + K 线 + 新池发现,免费 API'
metrics:
  githubStars: 25
  lastPush: '2025-01-06T14:59:12Z'
  archived: false
  _history:
    - t: '2026-12-19T03:37:09.190Z'
      v: 250
    - t: '2026-12-19T11:23:33.068Z'
      v: 250
    - t: '2026-12-19T16:25:49.401Z'
      v: 250
    - t: '2026-12-19T20:48:41.736Z'
      v: 250
    - t: '2026-12-20T03:19:17.472Z'
      v: 250
    - t: '2026-12-20T11:30:02.436Z'
      v: 250
    - t: '2026-12-20T16:42:18.573Z'
      v: 250
    - t: '2026-12-20T21:00:07.585Z'
      v: 250
    - t: '2026-12-21T03:41:16.193Z'
      v: 250
    - t: '2026-12-21T14:00:34.603Z'
      v: 250
    - t: '2026-12-21T23:58:28.351Z'
      v: 250
    - t: '2026-12-22T05:57:39.665Z'
      v: 250
  lastAutoUpdated: '2026-12-22T05:57:39.665Z'
  weeklyGrowthPct: 0
fetch:
  github: openSVM/dexscreener-mcp-server
readme:
  about: >-
    An MCP server implementation for accessing the DexScreener API, providing
    real-time access to DEX pair data, token information, and market statistics
    across multiple blockchains.
  features:
    - Rate-limited API access (respects DexScreener's rate limits)
    - Comprehensive error handling
    - Type-safe interfaces
    - Support for all DexScreener API endpoints
    - Integration tests
  installCmd: |-
    npm install
    npm run build
    npm run setup
  lastFetched: '2026-12-22T05:57:49.041Z'
repoInfo:
  language: JavaScript
  license: Unlicense
  topics: []
  contributors: 1
  openIssues: 1
  archived: false
  createdAt: '2025-01-05T14:23:42Z'
  defaultBranch: main
summary_en: >-
  DexScreener is the best free DEX-data layer, though risk labels come from
  GoPlus (not their own). Use it when the agent looks up a pair or hunts new
  pools.
summary_zh: 'DexScreener 是 DEX 数据免费层最好用的,但它自带 GoPlus 风控标记(不是自研)。agent 查某个币对 / 找新池用它。'
---


## DexScreener MCP

DexScreener pairs + charts + new pool feed

> DexScreener 交易对 + K 线 + 新池
