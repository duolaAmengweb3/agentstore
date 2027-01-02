---
slug: kukapay-hyperliquid-info-mcp
name: Hyperliquid Info MCP
author: kukapay
category: data
icon: ⚡
official: false
score: 7.5
tagline_en: kukapay Hyperliquid info query — 27 stars
tagline_zh: 'kukapay HL 信息查询,27 star'
metrics:
  smitheryCalls: 1023
  githubStars: 30
  lastPush: '2025-05-31T08:00:16Z'
  archived: false
  _history:
    - t: '2026-12-29T22:59:29.625Z'
      v: 300
    - t: '2026-12-30T04:40:23.732Z'
      v: 300
    - t: '2026-12-30T13:32:59.303Z'
      v: 300
    - t: '2026-12-30T23:26:13.028Z'
      v: 300
    - t: '2026-12-31T04:45:56.032Z'
      v: 300
    - t: '2026-12-31T13:47:57.810Z'
      v: 300
    - t: '2026-12-31T23:03:07.641Z'
      v: 300
    - t: '2027-01-01T05:00:37.599Z'
      v: 300
    - t: '2027-01-01T14:23:07.752Z'
      v: 300
    - t: '2027-01-01T23:09:50.437Z'
      v: 300
    - t: '2027-01-02T04:34:43.748Z'
      v: 300
    - t: '2027-01-02T12:55:03.508Z'
      v: 300
  lastAutoUpdated: '2027-01-02T12:55:03.508Z'
  weeklyGrowthPct: 0
fetch:
  github: kukapay/hyperliquid-info-mcp
readme:
  about: >-
    An MCP server that provides real-time data and insights from the Hyperliquid
    perp DEX for use in bots, dashboards, and analytics.
  features:
    - 'User Data Queries:'
    - >-
      get_user_state — Fetch user positions, margin, and withdrawable balance
      for perpetuals or spot markets.
    - get_user_open_orders — Retrieve all open orders for a user account.
    - >-
      get_user_trade_history — Get trade fill history with details like symbol,
      size, and price.
    - >-
      get_user_funding_history — Query funding payment history with customizable
      time ranges.
    - get_user_fees — Fetch user-specific fee structures (maker/taker rates).
    - >-
      get_user_staking_summary & get_user_staking_rewards — Access staking
      details and rewards.
    - >-
      get_user_order_by_oid & get_user_order_by_cloid — Retrieve specific order
      details by order ID or client order ID.
  lastFetched: '2027-01-02T12:55:14.192Z'
repoInfo:
  language: Python
  license: MIT
  topics: []
  contributors: 1
  openIssues: 0
  archived: false
  createdAt: '2025-05-31T07:59:59Z'
  defaultBranch: main
summary_en: >-
  Wraps HL public endpoints (mids / candles / L2 book). Read-only. Slightly more
  active than mektigboy's version.
summary_zh: Hyperliquid 公开数据(mids / candles / L2 book)封装。只读。比 mektigboy 的版本活跃度高一点。
---


## Hyperliquid Info MCP

Hyperliquid public data wrapped for LLMs

> HL 公开数据封装给 LLM
