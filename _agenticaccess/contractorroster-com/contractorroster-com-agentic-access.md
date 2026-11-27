---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 4
api_specs:
- filename: contractorroster-com-billing-api-openapi.yml
  format: yaml
  label: ContractorRoster Billing API
  slug: contractorroster-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contractorroster-com/openapi/contractorroster-com-billing-api-openapi.yml
- filename: contractorroster-com-contractors-api-openapi.yml
  format: yaml
  label: ContractorRoster Contractors API
  slug: contractorroster-com-contractors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contractorroster-com/openapi/contractorroster-com-contractors-api-openapi.yml
- filename: contractorroster-com-coverage-api-openapi.yml
  format: yaml
  label: ContractorRoster Coverage API
  slug: contractorroster-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contractorroster-com/openapi/contractorroster-com-coverage-api-openapi.yml
- filename: contractorroster-com-reference-api-openapi.yml
  format: yaml
  label: ContractorRoster Reference API
  slug: contractorroster-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/contractorroster-com/openapi/contractorroster-com-reference-api-openapi.yml
consequence_counts:
  physical: 1
  read: 4
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ContractorRoster Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/topup
operation_count: 6
overview: 'ContractorRoster exposes 6 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 1 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ContractorRoster
provider_slug: contractorroster-com
slug: contractorroster-com-agentic-access
source_filename: contractorroster-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/contractorroster-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 4\n    acting: 2\n  by_consequence:\n    read: 4\n    write: 1\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/coverage\n  method: get\n  operationId: getCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/states\n  method: get\n  operationId: listStates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/trades\n\
  \  method: get\n  operationId: listTrades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contractors\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/topup\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/usage\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/contractorroster-com/agentic-access/contractorroster-com-agentic-access.yml
summary_line: 6 operations · 2 acting
tags:
- Company
- Contractors
- Business Data
- Licensing Records
- Lead Generation
- Data Enrichment
- MCP
- Construction
---
