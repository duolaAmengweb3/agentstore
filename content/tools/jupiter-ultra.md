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
    - t: '2026-12-18T03:40:58.776Z'
      v: 14493
    - t: '2026-12-18T11:53:30.201Z'
      v: 14493
    - t: '2026-12-18T17:16:45.216Z'
      v: 14493
    - t: '2026-12-18T21:30:31.464Z'
      v: 14493
    - t: '2026-12-19T03:37:10.937Z'
      v: 14493
    - t: '2026-12-19T11:23:34.446Z'
      v: 14493
    - t: '2026-12-19T16:25:51.053Z'
      v: 14493
    - t: '2026-12-19T20:48:43.230Z'
      v: 14493
    - t: '2026-12-20T03:19:18.872Z'
      v: 14493
    - t: '2026-12-20T11:30:04.034Z'
      v: 14493
    - t: '2026-12-20T16:42:20.447Z'
      v: 14493
    - t: '2026-12-20T21:00:09.241Z'
      v: 14493
  lastAutoUpdated: '2026-12-20T21:00:09.241Z'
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
  lastFetched: '2026-12-20T21:00:19.905Z'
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
