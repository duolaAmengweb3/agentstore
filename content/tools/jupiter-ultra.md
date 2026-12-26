---
slug: jupiter-ultra
name: Jupiter Ultra
author: jup-ag
category: dex
icon: "\U0001FA90"
official: true
score: 9
tagline_en: >-
  Jupiter Ultra — Solana best-route aggregation + RFQ, clearing 90% of Solana
  swap volume
tagline_zh: 'Jupiter Ultra:Solana 最佳路由聚合 + RFQ,吞吐 Solana 90% swap 成交'
metrics:
  npmMonthly: 12453
  githubStars: 204
  weeklyGrowthPct: 0
  lastPush: '2026-12-17T21:08:56Z'
  archived: true
  _history:
    - t: '2026-12-22T22:41:48.316Z'
      v: 14493
    - t: '2026-12-23T04:31:12.715Z'
      v: 14493
    - t: '2026-12-23T12:59:23.574Z'
      v: 14493
    - t: '2026-12-23T22:29:56.605Z'
      v: 14493
    - t: '2026-12-24T04:38:08.926Z'
      v: 14493
    - t: '2026-12-24T13:06:12.214Z'
      v: 14493
    - t: '2026-12-24T22:25:51.787Z'
      v: 14493
    - t: '2026-12-25T04:17:56.241Z'
      v: 14493
    - t: '2026-12-25T12:57:11.168Z'
      v: 14493
    - t: '2026-12-25T22:23:39.873Z'
      v: 14493
    - t: '2026-12-26T04:16:03.721Z'
      v: 14493
    - t: '2026-12-26T12:18:08.052Z'
      v: 14493
  lastAutoUpdated: '2026-12-26T12:18:08.052Z'
fetch:
  github: jup-ag/jupiter-swap-api-client
readme:
  about: >-
    The jup-swap-api-client is a Rust client library designed to simplify the
    integration of the Jupiter Swap API, enabling seamless swaps on the Solana
    blockchain.
  examples:
    - >-
      quote::QuoteRequest, swap::SwapRequest,
      transaction_config::TransactionConfig,
    - 'JupiterSwapApiClient,'
    - '};'
    - 'use solana_sdk::pubkey::Pubkey;'
    - >-
      const USDC_MINT: Pubkey =
      pubkey!("EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v");
    - >-
      const NATIVE_MINT: Pubkey =
      pubkey!("So11111111111111111111111111111111111111112");
    - >-
      const TEST_WALLET: Pubkey =
      pubkey!("2AQdpHJ2JpcEgPiATUXjQxA8QmafFegfQwSLWSprPicm");
    - >-
      let jupiter_swap_api_client =
      JupiterSwapApiClient::new("https://quote-api.jup.ag/v6");
  installCmd: |-
    [dependencies]
        jupiter-swap-api-client = { git = "https://github.com/jup-ag/jupiter-swap-api-client.git", package = "jupiter-swap-api-client"}
  lastFetched: '2026-12-26T12:18:18.973Z'
repoInfo:
  language: Rust
  license: null
  topics: []
  contributors: 9
  openIssues: 17
  archived: true
  createdAt: '2023-08-25T00:08:27Z'
  defaultBranch: main
summary_en: >-
  Skipping Jupiter basically means skipping Solana spot. Jupiter docs call
  themselves "built for AI agents and LLM-powered development" with pre-built
  context files + MCP. Default inside Solana Agent Kit.
summary_zh: >-
  不接 Jupiter 基本等于没接 Solana 现货。Jupiter docs 自称"为 AI agent 和开发者同时设计",有 pre-built
  context files + MCP 访问。Solana Agent Kit 默认内置。
---


## Jupiter Ultra

Best-route Solana swaps for AI agents

> Solana 最优路由 swap
