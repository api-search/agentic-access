---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: checkpoint402-com-blockchain-api-openapi.yml
  format: yaml
  label: Checkpoint402 Blockchain API
  slug: checkpoint402-com-blockchain-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkpoint402-com/openapi/checkpoint402-com-blockchain-api-openapi.yml
- filename: checkpoint402-com-defi-api-openapi.yml
  format: yaml
  label: Checkpoint402 Defi API
  slug: checkpoint402-com-defi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkpoint402-com/openapi/checkpoint402-com-defi-api-openapi.yml
- filename: checkpoint402-com-sanctions-api-openapi.yml
  format: yaml
  label: Checkpoint402 Sanctions API
  slug: checkpoint402-com-sanctions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkpoint402-com/openapi/checkpoint402-com-sanctions-api-openapi.yml
- filename: checkpoint402-com-sec-api-openapi.yml
  format: yaml
  label: Checkpoint402 Sec API
  slug: checkpoint402-com-sec-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkpoint402-com/openapi/checkpoint402-com-sec-api-openapi.yml
- filename: checkpoint402-com-tokens-api-openapi.yml
  format: yaml
  label: Checkpoint402 Tokens API
  slug: checkpoint402-com-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkpoint402-com/openapi/checkpoint402-com-tokens-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Checkpoint402 Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Checkpoint402 exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Checkpoint402
provider_slug: checkpoint402-com
slug: checkpoint402-com-agentic-access
source_filename: checkpoint402-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-03'\nmethod: generated\nsource: openapi/checkpoint402-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/tx-explain\n  method: get\n  operationId: txExplainer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/defi-yields\n  method: get\n  operationId: defiYields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/new-tokens\n  method: get\n  operationId: newTokens\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/token-check\n  method: get\n  operationId: tokenCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/company-events\n  method: get\n  operationId: sec8k\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sanctions-screen\n  method: get\n  operationId: ofacScreen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/checkpoint402-com/agentic-access/checkpoint402-com-agentic-access.yml
summary_line: 6 operations
tags:
- Company
- AI Agents
- x402
- Payments
- Cryptocurrency
- DeFi
- Blockchain
- Sanctions Screening
- SEC Filings
- MCP
---
