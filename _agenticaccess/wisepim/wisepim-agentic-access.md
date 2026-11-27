---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: wisepim-gtin-api-openapi.yml
  format: yaml
  label: WISEPIM Open Data API GTIN API
  slug: wisepim-gtin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wisepim/openapi/wisepim-gtin-api-openapi.yml
- filename: wisepim-hs-codes-api-openapi.yml
  format: yaml
  label: WISEPIM Open Data API HS codes API
  slug: wisepim-hs-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wisepim/openapi/wisepim-hs-codes-api-openapi.yml
- filename: wisepim-marketplace-fees-api-openapi.yml
  format: yaml
  label: WISEPIM Open Data API Marketplace fees API
  slug: wisepim-marketplace-fees-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wisepim/openapi/wisepim-marketplace-fees-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: WISEPIM Open Data API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'WISEPIM Open Data API exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WISEPIM Open Data API
provider_slug: wisepim
slug: wisepim-agentic-access
source_filename: wisepim-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-03'\nmethod: generated\nsource: openapi/wisepim-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /gtin/{code}\n  method: get\n  operationId: validateGtin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gtin/check-digit/{digits}\n  method: get\n  operationId: gtinCheckDigit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gtin\n  method: get\n  operationId: validateGtinBatch\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hs-codes/search\n  method: get\n  operationId: searchHsCodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hs-codes\n  method: get\n  operationId: listHsChapters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /hs-codes/{code}\n  method: get\n  operationId: getHsCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace-fees\n  method: get\n  operationId: listFeeMarketplaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /marketplace-fees/calculate\n  method: get\n  operationId: calculateMarketplaceFees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace-fees/compare\n  method: get\n  operationId: compareMarketplaceFees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace-fees/{marketplace}\n  method: get\n  operationId: getMarketplaceFees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/wisepim/agentic-access/wisepim-agentic-access.yml
summary_line: 10 operations
tags:
- Product Information Management
- Artificial Intelligence
- E-Commerce
- Catalog Enrichment
- Translation
- Wholesale
- Retail
---
