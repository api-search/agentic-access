---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 7
api_specs:
- filename: compatair-fr-changefeed-api-openapi.yml
  format: yaml
  label: CompatAir Changefeed API
  slug: compatair-fr-changefeed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compatair-fr/openapi/compatair-fr-changefeed-api-openapi.yml
- filename: compatair-fr-compatibility-api-openapi.yml
  format: yaml
  label: CompatAir Compatibility API
  slug: compatair-fr-compatibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compatair-fr/openapi/compatair-fr-compatibility-api-openapi.yml
- filename: compatair-fr-evidence-api-openapi.yml
  format: yaml
  label: CompatAir Evidence API
  slug: compatair-fr-evidence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compatair-fr/openapi/compatair-fr-evidence-api-openapi.yml
- filename: compatair-fr-search-api-openapi.yml
  format: yaml
  label: CompatAir Search API
  slug: compatair-fr-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/compatair-fr/openapi/compatair-fr-search-api-openapi.yml
consequence_counts:
  read: 7
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CompatAir Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'CompatAir exposes 9 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CompatAir
provider_slug: compatair-fr
slug: compatair-fr-agentic-access
source_filename: compatair-fr-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/compatair-fr-openapi.yml, openapi/compatair-fr-ucp-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 7\n    acting: 2\n  by_consequence:\n    read: 7\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/compatibility\n  method: get\n  operationId: getCompatibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: get\n  operationId: searchKnowledge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/compatibility/receipts/verify\n  method: post\n  operationId: verifyCompatibilityReceipt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/evidence\n  method: get\n  operationId: getCompatibilityEvidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/changefeed\n  method: get\n  operationId: getChangefeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/catalog\n  method: get\n  operationId: searchCatalogProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/products\n  method: get\n  operationId: readCatalogProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search/identify\n  method: get\n  operationId: identifyCatalogProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compatibility/evaluate\n  method: post\n  operationId: evaluateAirCompatibility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/compatair-fr/agentic-access/compatair-fr-agentic-access.yml
summary_line: 9 operations · 2 acting
tags:
- Company
- Air Compressors
- Pneumatic Tools
- Compatibility
- Product Data
- Industrial Equipment
- MCP
- France
---
