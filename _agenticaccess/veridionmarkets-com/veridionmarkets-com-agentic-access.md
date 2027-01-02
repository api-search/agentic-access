---
acting_count: 0
action_class_counts:
  connected: 15
api_specs:
- filename: veridionmarkets-com-coverage-api-openapi.yml
  format: yaml
  label: Veridion Markets Coverage API
  slug: veridionmarkets-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veridionmarkets-com/openapi/veridionmarkets-com-coverage-api-openapi.yml
- filename: veridionmarkets-com-disclosures-api-openapi.yml
  format: yaml
  label: Veridion Markets Disclosures API
  slug: veridionmarkets-com-disclosures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veridionmarkets-com/openapi/veridionmarkets-com-disclosures-api-openapi.yml
- filename: veridionmarkets-com-executive-api-openapi.yml
  format: yaml
  label: Veridion Markets Executive API
  slug: veridionmarkets-com-executive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veridionmarkets-com/openapi/veridionmarkets-com-executive-api-openapi.yml
- filename: veridionmarkets-com-exports-api-openapi.yml
  format: yaml
  label: Veridion Markets Exports API
  slug: veridionmarkets-com-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veridionmarkets-com/openapi/veridionmarkets-com-exports-api-openapi.yml
- filename: veridionmarkets-com-insiders-api-openapi.yml
  format: yaml
  label: Veridion Markets Insiders API
  slug: veridionmarkets-com-insiders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veridionmarkets-com/openapi/veridionmarkets-com-insiders-api-openapi.yml
- filename: veridionmarkets-com-lobbying-api-openapi.yml
  format: yaml
  label: Veridion Markets Lobbying API
  slug: veridionmarkets-com-lobbying-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veridionmarkets-com/openapi/veridionmarkets-com-lobbying-api-openapi.yml
- filename: veridionmarkets-com-members-api-openapi.yml
  format: yaml
  label: Veridion Markets Members API
  slug: veridionmarkets-com-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veridionmarkets-com/openapi/veridionmarkets-com-members-api-openapi.yml
- filename: veridionmarkets-com-service-api-openapi.yml
  format: yaml
  label: Veridion Markets Service API
  slug: veridionmarkets-com-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veridionmarkets-com/openapi/veridionmarkets-com-service-api-openapi.yml
- filename: veridionmarkets-com-stablecoin-reserves-api-openapi.yml
  format: yaml
  label: Veridion Markets Stablecoin reserves API
  slug: veridionmarkets-com-stablecoin-reserves-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veridionmarkets-com/openapi/veridionmarkets-com-stablecoin-reserves-api-openapi.yml
- filename: veridionmarkets-com-status-api-openapi.yml
  format: yaml
  label: Veridion Markets Status API
  slug: veridionmarkets-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veridionmarkets-com/openapi/veridionmarkets-com-status-api-openapi.yml
consequence_counts:
  read: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Veridion Markets Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'Veridion Markets exposes 15 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Veridion Markets
provider_slug: veridionmarkets-com
slug: veridionmarkets-com-agentic-access
source_filename: veridionmarkets-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/veridionmarkets-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 15\n  by_consequence:\n    read: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/executive\n  method: get\n  operationId: listExecutiveTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/executive/{transaction_id}\n  method: get\n  operationId: getExecutiveTransaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insiders\n\
  \  method: get\n  operationId: listInsiderTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lobbying\n  method: get\n  operationId: listLobbyingFilings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lobbying/export\n  method: get\n  operationId: getLobbyingExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/lobbying/chip-policy\n  method: get\n  operationId: getLobbyingChipPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stablecoins\n  method: get\n  operationId: listStablecoinReserveReports\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/disclosures\n  method: get\n  operationId: listDisclosures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/disclosures/{disclosure_id}/history\n  method: get\n  operationId: getDisclosureHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/disclosures/{disclosure_id}\n  method: get\n  operationId: getDisclosureById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/coverage\n  method: get\n  operationId: getCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/members\n  method: get\n  operationId: listMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/export\n  method: get\n  operationId: getBulkExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1\n  method: get\n  operationId: getServiceIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/veridionmarkets-com/agentic-access/veridionmarkets-com-agentic-access.yml
summary_line: 15 operations
tags:
- Finance
- Stock Market
- Government Data
- Insider Trading
---
