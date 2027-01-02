---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: bevsignal-io-coverage-api-openapi.yml
  format: yaml
  label: BevSignal Coverage API
  slug: bevsignal-io-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bevsignal-io/openapi/bevsignal-io-coverage-api-openapi.yml
- filename: bevsignal-io-history-api-openapi.yml
  format: yaml
  label: BevSignal History API
  slug: bevsignal-io-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bevsignal-io/openapi/bevsignal-io-history-api-openapi.yml
- filename: bevsignal-io-inventory-api-openapi.yml
  format: yaml
  label: BevSignal Inventory API
  slug: bevsignal-io-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bevsignal-io/openapi/bevsignal-io-inventory-api-openapi.yml
- filename: bevsignal-io-products-api-openapi.yml
  format: yaml
  label: BevSignal Products API
  slug: bevsignal-io-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bevsignal-io/openapi/bevsignal-io-products-api-openapi.yml
- filename: bevsignal-io-stores-api-openapi.yml
  format: yaml
  label: BevSignal Stores API
  slug: bevsignal-io-stores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bevsignal-io/openapi/bevsignal-io-stores-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: BevSignal Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'BevSignal exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: BevSignal
provider_slug: bevsignal-io
slug: bevsignal-io-agentic-access
source_filename: bevsignal-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/bevsignal-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/coverage\n  method: get\n  operationId: getCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/history\n  method: get\n  operationId: getHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inventory\n  method: get\n  operationId: getInventory\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products\n  method: get\n  operationId: searchProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/products/{retailer}/{product_id}\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stores\n  method: get\n  operationId: searchStores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/bevsignal-io/agentic-access/bevsignal-io-agentic-access.yml
summary_line: 6 operations
tags:
- Company
- Alcohol
- Beverages
- Retail
- Pricing Data
- Market Data
- MCP
- Canada
- Inventory
---
