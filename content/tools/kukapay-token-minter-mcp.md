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
    - t: '2026-12-21T14:00:38.043Z'
      v: 220
    - t: '2026-12-21T23:58:32.476Z'
      v: 220
    - t: '2026-12-22T05:57:42.618Z'
      v: 220
    - t: '2026-12-22T13:36:36.403Z'
      v: 220
    - t: '2026-12-22T22:41:49.758Z'
      v: 220
    - t: '2026-12-23T04:31:14.237Z'
      v: 220
    - t: '2026-12-23T12:59:25.183Z'
      v: 220
    - t: '2026-12-23T22:29:58.256Z'
      v: 220
    - t: '2026-12-24T04:38:10.674Z'
      v: 220
    - t: '2026-12-24T13:06:15.773Z'
      v: 220
    - t: '2026-12-24T22:25:53.447Z'
      v: 220
    - t: '2026-12-25T04:17:57.953Z'
      v: 220
  lastAutoUpdated: '2026-12-25T04:17:57.953Z'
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
  lastFetched: '2026-12-25T04:18:09.506Z'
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
