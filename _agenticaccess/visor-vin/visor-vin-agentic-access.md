---
acting_count: 0
action_class_counts:
  connected: 15
api_specs:
- filename: visor-vin-dealers-api-openapi.yml
  format: yaml
  label: Visor Dealers API
  slug: visor-vin-dealers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visor-vin/openapi/visor-vin-dealers-api-openapi.yml
- filename: visor-vin-inventory-api-openapi.yml
  format: yaml
  label: Visor Inventory API
  slug: visor-vin-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visor-vin/openapi/visor-vin-inventory-api-openapi.yml
- filename: visor-vin-search-api-openapi.yml
  format: yaml
  label: Visor Search API
  slug: visor-vin-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visor-vin/openapi/visor-vin-search-api-openapi.yml
- filename: visor-vin-specs-api-openapi.yml
  format: yaml
  label: Visor Specs API
  slug: visor-vin-specs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visor-vin/openapi/visor-vin-specs-api-openapi.yml
- filename: visor-vin-usage-api-openapi.yml
  format: yaml
  label: Visor Usage API
  slug: visor-vin-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/visor-vin/openapi/visor-vin-usage-api-openapi.yml
consequence_counts:
  read: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Visor Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'Visor exposes 15 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Visor
provider_slug: visor-vin
slug: visor-vin-agentic-access
source_filename: visor-vin-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/visor-vin-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 15\n  by_consequence:\n    read: 15\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/listings\n  method: get\n  operationId: publicInventory.listings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inventory.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/facets\n  method: get\n  operationId: publicInventory.facets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inventory.read\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /v1/listings/{listing_id}\n  method: get\n  operationId: publicInventory.listing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inventory.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/vins/{vin}\n  method: get\n  operationId: publicInventory.vin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inventory.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dealers\n  method: get\n  operationId: publicDealers.dealers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - dealers.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dealers/{dealer_id}\n  method: get\n  operationId: publicDealers.dealer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - dealers.read\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dealers/{dealer_id}/listings\n  method: get\n  operationId: publicDealers.dealerListings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inventory.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/understand\n  method: get\n  operationId: publicSearch.searchUnderstand\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inventory.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: publicUsage.usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - usage.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/specs/resolve\n  method: get\n  operationId: publicSpecs.specResolve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    scope:\n    - inventory.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/specs/us/{make}\n  method: get\n  operationId: publicSpecs.specMake\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inventory.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/specs/us/{make}/{model}\n  method: get\n  operationId: publicSpecs.specModel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inventory.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/specs/us/{make}/{model}/{year}\n  method: get\n  operationId: publicSpecs.specYear\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inventory.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/specs/us/{make}/{model}/{year}/{trim}\n  method: get\n  operationId: publicSpecs.specTrim\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inventory.read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/specs/us/{make}/{model}/{year}/{trim}/{configuration}\n  method: get\n  operationId: publicSpecs.specConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - inventory.read\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/visor-vin/agentic-access/visor-vin-agentic-access.yml
summary_line: 15 operations
tags:
- Automotive
- Car Search
- Marketplace
- Data API
- Vehicle Listings
---
