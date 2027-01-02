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
    - t: '2026-12-29T14:25:59.854Z'
      v: 260
    - t: '2026-12-29T22:59:26.920Z'
      v: 260
    - t: '2026-12-30T04:40:21.151Z'
      v: 260
    - t: '2026-12-30T13:32:56.749Z'
      v: 250
    - t: '2026-12-30T23:26:10.565Z'
      v: 250
    - t: '2026-12-31T04:45:53.475Z'
      v: 250
    - t: '2026-12-31T13:47:55.166Z'
      v: 250
    - t: '2026-12-31T23:03:04.953Z'
      v: 250
    - t: '2027-01-01T05:00:34.917Z'
      v: 250
    - t: '2027-01-01T14:23:05.222Z'
      v: 250
    - t: '2027-01-01T23:09:47.961Z'
      v: 250
    - t: '2027-01-02T04:34:41.132Z'
      v: 250
  lastAutoUpdated: '2027-01-02T04:34:41.132Z'
  weeklyGrowthPct: -4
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
  lastFetched: '2027-01-02T04:34:51.737Z'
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
