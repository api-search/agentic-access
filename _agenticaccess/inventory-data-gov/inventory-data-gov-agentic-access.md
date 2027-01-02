---
acting_count: 0
action_class_counts:
  connected: 21
api_specs:
- filename: inventory-data-gov-dataset-api-openapi.yml
  format: yaml
  label: Data.gov Inventory Dataset API
  slug: inventory-data-gov-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inventory-data-gov/openapi/inventory-data-gov-dataset-api-openapi.yml
- filename: inventory-data-gov-harvest-record-api-openapi.yml
  format: yaml
  label: Data.gov Inventory Harvest Record API
  slug: inventory-data-gov-harvest-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inventory-data-gov/openapi/inventory-data-gov-harvest-record-api-openapi.yml
- filename: inventory-data-gov-keywords-api-openapi.yml
  format: yaml
  label: Data.gov Inventory Keywords API
  slug: inventory-data-gov-keywords-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inventory-data-gov/openapi/inventory-data-gov-keywords-api-openapi.yml
- filename: inventory-data-gov-location-api-openapi.yml
  format: yaml
  label: Data.gov Inventory Location API
  slug: inventory-data-gov-location-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inventory-data-gov/openapi/inventory-data-gov-location-api-openapi.yml
- filename: inventory-data-gov-locations-api-openapi.yml
  format: yaml
  label: Data.gov Inventory Locations API
  slug: inventory-data-gov-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inventory-data-gov/openapi/inventory-data-gov-locations-api-openapi.yml
- filename: inventory-data-gov-organizations-api-openapi.yml
  format: yaml
  label: Data.gov Inventory Organizations API
  slug: inventory-data-gov-organizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inventory-data-gov/openapi/inventory-data-gov-organizations-api-openapi.yml
- filename: inventory-data-gov-publishers-api-openapi.yml
  format: yaml
  label: Data.gov Inventory Publishers API
  slug: inventory-data-gov-publishers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inventory-data-gov/openapi/inventory-data-gov-publishers-api-openapi.yml
- filename: inventory-data-gov-search-api-openapi.yml
  format: yaml
  label: Data.gov Inventory Search API
  slug: inventory-data-gov-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inventory-data-gov/openapi/inventory-data-gov-search-api-openapi.yml
- filename: inventory-data-gov-stats-api-openapi.yml
  format: yaml
  label: Data.gov Inventory Stats API
  slug: inventory-data-gov-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inventory-data-gov/openapi/inventory-data-gov-stats-api-openapi.yml
- filename: inventory-data-gov-open-search-api-openapi.yml
  format: yaml
  label: Data.gov Inventory Open Search API
  slug: inventory-data-gov-open-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/inventory-data-gov/openapi/inventory-data-gov-open-search-api-openapi.yml
consequence_counts:
  read: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Data.gov Inventory Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'Data.gov Inventory exposes 21 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Data.gov Inventory
provider_slug: inventory-data-gov
slug: inventory-data-gov-agentic-access
source_filename: inventory-data-gov-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: generated\nsource: openapi/inventory-data-gov-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 21\n  by_consequence:\n    read: 21\n  human_in_the_loop_required: 0\noperations:\n- path: /api/dataset/{slug_or_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/keywords\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/location/{location_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/locations/search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/opensearch/health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/organizations\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/publishers\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/dataset/{slug_or_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/harvest_record/{record_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/harvest_record/{record_id}/raw\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/harvest_record/{record_id}/transformed\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keywords\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /api/v1/location/{location_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/locations/search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/opensearch/health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/organizations\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/publishers\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/inventory-data-gov/agentic-access/inventory-data-gov-agentic-access.yml
summary_line: 21 operations
tags:
- Open Data
- CKAN
- Data Catalog
- DCAT
- Government Data
- Federal Government
- United States
---
