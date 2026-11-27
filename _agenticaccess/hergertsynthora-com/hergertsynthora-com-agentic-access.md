---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 2
api_specs:
- filename: hergertsynthora-com-discovery-api-openapi.yml
  format: yaml
  label: Hergert Synthora Discovery API
  slug: hergertsynthora-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hergertsynthora-com/openapi/hergertsynthora-com-discovery-api-openapi.yml
- filename: hergertsynthora-com-polymarket-api-openapi.yml
  format: yaml
  label: Hergert Synthora Polymarket API
  slug: hergertsynthora-com-polymarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hergertsynthora-com/openapi/hergertsynthora-com-polymarket-api-openapi.yml
- filename: hergertsynthora-com-safety-api-openapi.yml
  format: yaml
  label: Hergert Synthora Safety API
  slug: hergertsynthora-com-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hergertsynthora-com/openapi/hergertsynthora-com-safety-api-openapi.yml
- filename: hergertsynthora-com-wallet-enrichment-api-openapi.yml
  format: yaml
  label: Hergert Synthora Wallet Enrichment API
  slug: hergertsynthora-com-wallet-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hergertsynthora-com/openapi/hergertsynthora-com-wallet-enrichment-api-openapi.yml
- filename: hergertsynthora-com-discovery-api-openapi.yml
  format: yaml
  label: Hergert Synthora Discovery API
  slug: hergertsynthora-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hergertsynthora-com/openapi/hergertsynthora-com-discovery-api-openapi.yml
consequence_counts:
  physical: 1
  read: 2
  safety-critical: 2
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Hergert Synthora Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /preflight
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /service
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/polymarket-whales
operation_count: 11
overview: 'Hergert Synthora exposes 11 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 6 write, 1 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hergert Synthora
provider_slug: hergertsynthora-com
slug: hergertsynthora-com-agentic-access
source_filename: hergertsynthora-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/hergertsynthora-com-discovery-api-openapi.yml, openapi/hergertsynthora-com-polymarket-api-openapi.yml,\n  openapi/hergertsynthora-com-safety-api-openapi.yml, openapi/hergertsynthora-com-wallet-enrichment-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 2\n    acting: 9\n  by_consequence:\n    read: 2\n    physical: 1\n    write: 6\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /.well-known/x402.json\n  method: get\n  operationId: discoveryManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /.well-known/agent.json\n  method: get\n  operationId: agentCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/polymarket-whales\n  method: post\n  operationId: polymarket_whales\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/polymarket-odds-movers\n  method: post\n  operationId: polymarket_odds_movers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/polymarket-resolution-watch\n  method: post\n  operationId: polymarket_resolution_watch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dispute-risk\n  method: post\n  operationId: dispute_risk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/insider-radar\n  method: post\n  operationId: insider_radar\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/market-resolution\n  method: post\n  operationId: market_resolution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /service\n  method: post\n  operationId: contractGuard\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /preflight\n  method: post\n  operationId: payToPreflight\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/wallet-enrich\n  method: post\n  operationId: walletEnrich\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/hergertsynthora-com/agentic-access/hergertsynthora-com-agentic-access.yml
summary_line: 11 operations · 9 acting · 2 human-in-the-loop
tags:
- Company
- Agents
- A2A
- MCP
- x402
- Web3
- Sanctions Screening
- Prediction Markets
- OSINT
- Blockchain
- Spain
---
