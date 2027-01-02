---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: yieldprobe-com-x402-api-openapi.yml
  format: yaml
  label: yieldprobe X402 API
  slug: yieldprobe-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/yieldprobe-com/openapi/yieldprobe-com-x402-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: yieldprobe Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'yieldprobe exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: yieldprobe
provider_slug: yieldprobe-com
slug: yieldprobe-com-agentic-access
source_filename: yieldprobe-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/yieldprobe-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/yields\n  method: get\n  operationId: v1_yields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/yields/movers\n  method: get\n  operationId: v1_yields_movers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stables/peg\n  method: get\n  operationId: v1_stables_peg\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/token/{chainId}/{address}/security\n  method: get\n  operationId: v1_token_chainId_address_security\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/yieldprobe-com/agentic-access/yieldprobe-com-agentic-access.yml
summary_line: 4 operations
tags:
- Company
- DeFi
- Cryptocurrency
- Stablecoins
- x402
- AI Agents
- MCP
- Blockchain
---
