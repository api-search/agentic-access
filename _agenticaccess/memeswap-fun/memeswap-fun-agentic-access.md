---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 7
api_specs:
- filename: memeswap-fun-research-api-openapi.yml
  format: yaml
  label: MemeSwap Research API
  slug: memeswap-fun-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memeswap-fun/openapi/memeswap-fun-research-api-openapi.yml
- filename: memeswap-fun-routing-api-openapi.yml
  format: yaml
  label: MemeSwap Routing API
  slug: memeswap-fun-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memeswap-fun/openapi/memeswap-fun-routing-api-openapi.yml
- filename: memeswap-fun-solana-rpc-api-openapi.yml
  format: yaml
  label: MemeSwap Solana RPC API
  slug: memeswap-fun-solana-rpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/memeswap-fun/openapi/memeswap-fun-solana-rpc-api-openapi.yml
consequence_counts:
  read: 7
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MemeSwap Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'MemeSwap exposes 9 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MemeSwap
provider_slug: memeswap-fun
slug: memeswap-fun-agentic-access
source_filename: memeswap-fun-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/memeswap-fun-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 7\n    acting: 2\n  by_consequence:\n    read: 7\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/tokens\n  method: get\n  operationId: listTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/token/{chain}/{address}\n  method: get\n  operationId: getToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/chains\n  method: get\n\
  \  operationId: listChains\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/portfolio\n  method: get\n  operationId: readPortfolio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/quote\n  method: get\n  operationId: getSwapQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/build\n  method: post\n  operationId: buildSwapTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/xquote\n  method: get\n  operationId:\
  \ getCrossChainQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/xstatus\n  method: get\n  operationId: getCrossChainStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/solrpc\n  method: post\n  operationId: callBoundedSolanaRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/memeswap-fun/agentic-access/memeswap-fun-agentic-access.yml
summary_line: 9 operations · 2 acting
tags:
- Cryptocurrency
- Meme Coins
- Swap
- Bridge
- Non-Custodial
- iPhone App
---
