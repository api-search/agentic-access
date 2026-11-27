---
acting_count: 0
action_class_counts:
  connected: 4
api_specs:
- filename: lionx402-com-heroes-api-openapi.yml
  format: yaml
  label: Lion X402 Heroes API
  slug: lionx402-com-heroes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lionx402-com/openapi/lionx402-com-heroes-api-openapi.yml
consequence_counts:
  read: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Lion X402 Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 4
overview: 'Lion X402 exposes 4 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Lion X402
provider_slug: lionx402-com
slug: lionx402-com-agentic-access
source_filename: lionx402-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/lionx402-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 4\n  by_consequence:\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/x402/wallet-screen-json\n  method: get\n  operationId: api_x402_wallet_screen_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/multi-sanctions-bundle-json\n  method: get\n  operationId: api_x402_multi_sanctions_bundle_json\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/x402/company-research\n  method: get\n  operationId: api_x402_company_research\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/company-enrich\n  method: get\n  operationId: api_x402_company_enrich\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/lionx402-com/agentic-access/lionx402-com-agentic-access.yml
summary_line: 4 operations
tags:
- Blockchain
- Compliance
- Data Enrichment
- Payments
---
