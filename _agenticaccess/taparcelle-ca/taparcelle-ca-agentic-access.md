---
acting_count: 0
action_class_counts:
  connected: 11
api_specs:
- filename: taparcelle-ca-decisions-api-openapi.yml
  format: yaml
  label: TaParcelle Decisions API
  slug: taparcelle-ca-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taparcelle-ca/openapi/taparcelle-ca-decisions-api-openapi.yml
- filename: taparcelle-ca-demographics-api-openapi.yml
  format: yaml
  label: TaParcelle Demographics API
  slug: taparcelle-ca-demographics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taparcelle-ca/openapi/taparcelle-ca-demographics-api-openapi.yml
- filename: taparcelle-ca-documents-api-openapi.yml
  format: yaml
  label: TaParcelle Documents API
  slug: taparcelle-ca-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taparcelle-ca/openapi/taparcelle-ca-documents-api-openapi.yml
- filename: taparcelle-ca-parcels-api-openapi.yml
  format: yaml
  label: TaParcelle Parcels API
  slug: taparcelle-ca-parcels-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taparcelle-ca/openapi/taparcelle-ca-parcels-api-openapi.yml
- filename: taparcelle-ca-search-api-openapi.yml
  format: yaml
  label: TaParcelle Search API
  slug: taparcelle-ca-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taparcelle-ca/openapi/taparcelle-ca-search-api-openapi.yml
- filename: taparcelle-ca-sectors-api-openapi.yml
  format: yaml
  label: TaParcelle Sectors API
  slug: taparcelle-ca-sectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taparcelle-ca/openapi/taparcelle-ca-sectors-api-openapi.yml
- filename: taparcelle-ca-usage-api-openapi.yml
  format: yaml
  label: TaParcelle Usage API
  slug: taparcelle-ca-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taparcelle-ca/openapi/taparcelle-ca-usage-api-openapi.yml
- filename: taparcelle-ca-zoning-api-openapi.yml
  format: yaml
  label: TaParcelle Zoning API
  slug: taparcelle-ca-zoning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/taparcelle-ca/openapi/taparcelle-ca-zoning-api-openapi.yml
consequence_counts:
  read: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TaParcelle Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'TaParcelle exposes 11 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TaParcelle
provider_slug: taparcelle-ca
slug: taparcelle-ca-agentic-access
source_filename: taparcelle-ca-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/taparcelle-ca-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 11\n  by_consequence:\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/search\n  method: get\n  operationId: v1_search_v1_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/parcels/{lot}\n  method: get\n  operationId: v1_parcel_v1_parcels__lot__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/parcels/{lot}/zoning\n  method:\
  \ get\n  operationId: v1_zoning_v1_parcels__lot__zoning_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/zoning\n  method: get\n  operationId: v1_zoning_at_v1_zoning_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/zoning/zones/{zone_code}\n  method: get\n  operationId: v1_zone_v1_zoning_zones__zone_code__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/decisions/{item_id}\n  method: get\n  operationId: v1_decision_v1_decisions__item_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/decisions\n  method: get\n  operationId: v1_decisions_v1_decisions_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sectors/{code_geo}\n  method: get\n  operationId: v1_sector_v1_sectors__code_geo__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/demographics/{code_geo}\n  method: get\n  operationId: v1_demographics_v1_demographics__code_geo__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents/{doc_id}\n  method: get\n  operationId: v1_document_v1_documents__doc_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: v1_usage_v1_usage_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/taparcelle-ca/agentic-access/taparcelle-ca-agentic-access.yml
summary_line: 11 operations
tags:
- RealEstate
- DataAggregation
- Quebec
- Property
- API
---
