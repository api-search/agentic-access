---
acting_count: 0
action_class_counts:
  connected: 9
api_specs:
- filename: appin60-com-address-api-openapi.yml
  format: yaml
  label: ContractLens Address API
  slug: appin60-com-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-address-api-openapi.yml
- filename: appin60-com-audit-api-openapi.yml
  format: yaml
  label: ContractLens Audit API
  slug: appin60-com-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-audit-api-openapi.yml
- filename: appin60-com-gas-api-openapi.yml
  format: yaml
  label: ContractLens Gas API
  slug: appin60-com-gas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-gas-api-openapi.yml
- filename: appin60-com-monitor-api-openapi.yml
  format: yaml
  label: ContractLens Monitor API
  slug: appin60-com-monitor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-monitor-api-openapi.yml
- filename: appin60-com-payability-api-openapi.yml
  format: yaml
  label: ContractLens Payability API
  slug: appin60-com-payability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-payability-api-openapi.yml
- filename: appin60-com-preview-api-openapi.yml
  format: yaml
  label: ContractLens Preview API
  slug: appin60-com-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-preview-api-openapi.yml
- filename: appin60-com-sample-api-openapi.yml
  format: yaml
  label: ContractLens Sample API
  slug: appin60-com-sample-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-sample-api-openapi.yml
- filename: appin60-com-scan-api-openapi.yml
  format: yaml
  label: ContractLens Scan API
  slug: appin60-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-scan-api-openapi.yml
- filename: appin60-com-token-api-openapi.yml
  format: yaml
  label: ContractLens Token API
  slug: appin60-com-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appin60-com/openapi/appin60-com-token-api-openapi.yml
consequence_counts:
  read: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ContractLens Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'ContractLens exposes 9 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ContractLens
provider_slug: appin60-com
slug: appin60-com-agentic-access
source_filename: appin60-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/appin60-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 9\n  by_consequence:\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /scan\n  method: get\n  operationId: scanContract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /token\n  method: get\n  operationId: checkToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /audit\n  method: get\n  operationId: originAudit\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /monitor\n  method: get\n  operationId: payabilityMonitor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payability\n  method: get\n  operationId: payabilityCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gas\n  method: get\n  operationId: gasNow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /address\n  method: get\n  operationId: addressInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /preview\n  method: get\n  operationId: previewScan\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sample\n  method: get\n  operationId: sampleReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/appin60-com/agentic-access/appin60-com-agentic-access.yml
summary_line: 9 operations
tags:
- Company
- Blockchain
- Smart Contracts
- Security
- Cryptocurrency
- x402
- MCP
- AI Agents
- Ethereum
- Risk Analysis
---
