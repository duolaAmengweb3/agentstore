---
slug: kukapay-token-minter-mcp
name: Token Minter
author: kukapay
category: data
icon: "\U0001FA99"
official: false
score: 7
tagline_en: ERC-20 minting across 21 chains
tagline_zh: 21 链 ERC-20 铸币 MCP
metrics:
  githubStars: 22
  lastPush: '2025-04-28T12:09:32Z'
  archived: false
  _history:
    - t: '2026-12-10T21:50:49.821Z'
      v: 220
    - t: '2026-12-11T13:17:47.983Z'
      v: 220
    - t: '2026-12-12T09:04:16.148Z'
      v: 220
    - t: '2026-12-13T03:45:57.878Z'
      v: 220
    - t: '2026-12-13T20:46:30.585Z'
      v: 220
    - t: '2026-12-14T12:01:34.703Z'
      v: 220
    - t: '2026-12-15T13:37:55.401Z'
      v: 220
    - t: '2026-12-16T08:18:39.589Z'
      v: 220
    - t: '2026-12-16T20:41:55.383Z'
      v: 220
    - t: '2026-12-17T04:21:27.426Z'
      v: 220
    - t: '2026-12-17T12:14:53.104Z'
      v: 220
    - t: '2026-12-17T21:43:38.303Z'
      v: 220
  lastAutoUpdated: '2026-12-17T21:43:38.303Z'
  weeklyGrowthPct: 0
fetch:
  github: kukapay/token-minter-mcp
readme:
  about: >-
    An MCP server providing tools for AI agents to mint ERC-20 tokens,
    supporting 21 blockchains.
  features:
    - Deploy new ERC-20 tokens with customizable parameters.
    - 'Query token metadata (name, symbol, decimals, total supply).'
    - Initiate token transfers (returns transaction hash without confirmation).
    - Retrieve transaction details by hash.
    - Check native token balance of the current account.
    - Access token metadata via URI.
    - Interactive prompt for deployment guidance.
  examples:
    - 'Token deployment initiated on Arbitrum (chainId: 42161)!'
    - 'Name: RewardToken'
    - 'Symbol: RWD'
    - 'Decimals: 6'
    - 'Initial Supply: 5000000 tokens'
    - 'Transaction Hash: 0xabc123...'
    - 'Note: Use ''getTransactionInfo'' to check deployment status.'
    - 'Account Balance on Polygon (chainId: 137):'
  installCmd: |-
    git clone https://github.com/kukapay/token-minter-mcp.git
       cd token-minter-mcp/server
  lastFetched: '2026-12-17T21:43:49.294Z'
repoInfo:
  language: JavaScript
  license: MIT
  topics: []
  contributors: 2
  openIssues: 4
  archived: false
  createdAt: '2025-03-19T14:18:31Z'
  defaultBranch: main
summary_en: >-
  Lets the agent mint ERC-20s for you — uncommon need. Fits memecoin-launchpad
  agents.
summary_zh: '让 agent 帮你发 ERC-20,不常见需求。适合做 memecoin launchpad agent。'
---


## Token Minter

Mint ERC-20 across 21 chains via MCP

> 21 链 ERC-20 铸币 MCP
