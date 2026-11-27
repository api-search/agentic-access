---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: gasfeepredictor-com-l2-api-openapi.yml
  format: yaml
  label: Gas Fee Predictor L2 API
  slug: gasfeepredictor-com-l2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasfeepredictor-com/openapi/gasfeepredictor-com-l2-api-openapi.yml
- filename: gasfeepredictor-com-mainnet-api-openapi.yml
  format: yaml
  label: Gas Fee Predictor Mainnet API
  slug: gasfeepredictor-com-mainnet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasfeepredictor-com/openapi/gasfeepredictor-com-mainnet-api-openapi.yml
- filename: gasfeepredictor-com-price-api-openapi.yml
  format: yaml
  label: Gas Fee Predictor Price API
  slug: gasfeepredictor-com-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasfeepredictor-com/openapi/gasfeepredictor-com-price-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Gas Fee Predictor Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Gas Fee Predictor exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Gas Fee Predictor
provider_slug: gasfeepredictor-com
slug: gasfeepredictor-com-agentic-access
source_filename: gasfeepredictor-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/gasfeepredictor-com-l2-api-openapi.yml, openapi/gasfeepredictor-com-mainnet-api-openapi.yml,\n  openapi/gasfeepredictor-com-openapi.json, openapi/gasfeepredictor-com-price-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /api/l2-gas\n  method: get\n  operationId: getApiL2Gas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/l2-gas-history\n  method: get\n  operationId: getApiL2GasHistory\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dashboard\n  method: get\n  operationId: getApiDashboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gas-predictions\n  method: get\n  operationId: getApiGasPredictions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gas-history\n  method: get\n  operationId: getApiGasHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dashboard\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/eth-price\n  method: get\n  operationId:\
  \ getApiEthPrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/gasfeepredictor-com/agentic-access/gasfeepredictor-com-agentic-access.yml
summary_line: 7 operations
tags:
- Company
- Ethereum
- Gas
- Utility
- Free
---
