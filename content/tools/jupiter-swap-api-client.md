---
slug: jupiter-swap-api-client
name: Jupiter Swap API Client
author: jup-ag
category: dex
icon: "\U0001FA90"
official: true
score: 8.3
tagline_en: Jupiter official Rust SDK (Swap API V6) — quote → swap two-phase execution
tagline_zh: 'Jupiter 官方 Rust SDK(Swap API V6):quote → swap 两阶段执行'
metrics:
  githubStars: 204
  lastPush: '2026-12-17T21:08:56Z'
  archived: true
  _history:
    - t: '2026-12-19T03:37:10.937Z'
      v: 2040
    - t: '2026-12-19T11:23:34.456Z'
      v: 2040
    - t: '2026-12-19T16:25:50.991Z'
      v: 2040
    - t: '2026-12-19T20:48:43.265Z'
      v: 2040
    - t: '2026-12-20T03:19:18.868Z'
      v: 2040
    - t: '2026-12-20T11:30:04.089Z'
      v: 2040
    - t: '2026-12-20T16:42:20.404Z'
      v: 2040
    - t: '2026-12-20T21:00:09.254Z'
      v: 2040
    - t: '2026-12-21T03:41:17.783Z'
      v: 2040
    - t: '2026-12-21T14:00:36.242Z'
      v: 2040
    - t: '2026-12-21T23:58:30.102Z'
      v: 2040
    - t: '2026-12-22T05:57:41.166Z'
      v: 2040
  lastAutoUpdated: '2026-12-22T05:57:41.166Z'
  weeklyGrowthPct: 0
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
  lastFetched: '2026-12-22T05:57:50.572Z'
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
  If your agent is in Rust, use this directly. Otherwise stick to Jupiter's HTTP
  API or Solana Agent Kit.
summary_zh: '如果你的 agent 是 Rust,直接用这个。否则走 Jupiter HTTP API / Solana Agent Kit 即可。'
---


## Jupiter Swap API Client

Rust client for Jupiter Swap API V6 — quote + execute

> Jupiter Swap V6 Rust 客户端 — 报价 + 执行
