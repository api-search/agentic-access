---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 4
api_specs:
- filename: dexl-io-agents-api-openapi.yml
  format: yaml
  label: DexL Agents API
  slug: dexl-io-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexl-io/openapi/dexl-io-agents-api-openapi.yml
- filename: dexl-io-build-tx-api-openapi.yml
  format: yaml
  label: DexL Build Tx API
  slug: dexl-io-build-tx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexl-io/openapi/dexl-io-build-tx-api-openapi.yml
- filename: dexl-io-tokens-api-openapi.yml
  format: yaml
  label: DexL Tokens API
  slug: dexl-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dexl-io/openapi/dexl-io-tokens-api-openapi.yml
consequence_counts:
  read: 4
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: DexL Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'DexL exposes 7 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: DexL
provider_slug: dexl-io
slug: dexl-io-agentic-access
source_filename: dexl-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/dexl-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 4\n    acting: 3\n  by_consequence:\n    read: 4\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/tokens\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tokens/:contractAddress\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agents/:chain/:agentId\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/build-tx/create-token\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/build-tx/buy\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/build-tx/sell\n  method: post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/dexl-io/agentic-access/dexl-io-agentic-access.yml
summary_line: 7 operations · 3 acting
tags:
- Company
- Cryptocurrency
- Blockchain
- Social FI
- Token Launchpad
- DeFi
- x402
- AI Agents
- MCP
---
