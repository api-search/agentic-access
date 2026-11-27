---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: linea-prices-api-openapi.yml
  format: yaml
  label: Linea Prices API
  slug: linea-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linea/openapi/linea-prices-api-openapi.yml
- filename: linea-tokens-api-openapi.yml
  format: yaml
  label: Linea Tokens API
  slug: linea-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linea/openapi/linea-tokens-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Linea Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Linea exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Linea
provider_slug: linea
slug: linea-agentic-access
source_filename: linea-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/linea-prices-api-openapi.yml, openapi/linea-tokens-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /prices/{contractAddress}\n  method: get\n  operationId: PricesController_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prices\n  method: get\n  operationId: PricesController_findMany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /tokens\n  method: get\n  operationId: TokensController_findTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tokens/{contractAddress}\n  method: get\n  operationId: TokensController_findOne\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tokens/{contractAddress}/supply/total\n  method: get\n  operationId: LineaSupplyController_getTotalSupply\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tokens/{contractAddress}/supply/circulating\n  method: get\n  operationId: LineaSupplyController_getCirculatingSupply\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/linea/agentic-access/linea-agentic-access.yml
summary_line: 6 operations
tags:
- Blockchain
- Ethereum
- Layer 2
- zkEVM
- Web3
- DeFi
- Smart Contracts
- JSON-RPC
- Tokens
- ConsenSys
---
