---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 9
api_specs:
- filename: storeradar-io-discovery-api-openapi.yml
  format: yaml
  label: StoreRadar Discovery API
  slug: storeradar-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storeradar-io/openapi/storeradar-io-discovery-api-openapi.yml
- filename: storeradar-io-enrichment-api-openapi.yml
  format: yaml
  label: StoreRadar Enrichment API
  slug: storeradar-io-enrichment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storeradar-io/openapi/storeradar-io-enrichment-api-openapi.yml
- filename: storeradar-io-exports-api-openapi.yml
  format: yaml
  label: StoreRadar Exports API
  slug: storeradar-io-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/storeradar-io/openapi/storeradar-io-exports-api-openapi.yml
consequence_counts:
  read: 9
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: StoreRadar Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'StoreRadar exposes 10 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: StoreRadar
provider_slug: storeradar-io
slug: storeradar-io-agentic-access
source_filename: storeradar-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/storeradar-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 9\n    acting: 1\n  by_consequence:\n    read: 9\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stores/search\n  method: get\n  operationId: searchStores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stores/count\n  method: get\n  operationId:\
  \ countStores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stores/describe\n  method: get\n  operationId: describeSegment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /filter_options\n  method: get\n  operationId: listFilterOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stores\n  method: get\n  operationId: getStore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exports\n  method: post\n  operationId: createExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exports\n  method: get\n  operationId: listExports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exports/{id}\n  method: get\n  operationId: getExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exports/full\n  method: get\n  operationId: getFullDatabase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/storeradar-io/agentic-access/storeradar-io-agentic-access.yml
summary_line: 10 operations · 1 acting
tags:
- Company
- Shopify
- Leads
- Data
- CSV
---
