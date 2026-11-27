---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: propertyindex-ae-account-api-openapi.yml
  format: yaml
  label: PropertyIndex Account API
  slug: propertyindex-ae-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertyindex-ae/openapi/propertyindex-ae-account-api-openapi.yml
- filename: propertyindex-ae-locations-api-openapi.yml
  format: yaml
  label: PropertyIndex Locations API
  slug: propertyindex-ae-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertyindex-ae/openapi/propertyindex-ae-locations-api-openapi.yml
- filename: propertyindex-ae-market-index-api-openapi.yml
  format: yaml
  label: PropertyIndex Market index API
  slug: propertyindex-ae-market-index-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertyindex-ae/openapi/propertyindex-ae-market-index-api-openapi.yml
- filename: propertyindex-ae-rentals-api-openapi.yml
  format: yaml
  label: PropertyIndex Rentals API
  slug: propertyindex-ae-rentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertyindex-ae/openapi/propertyindex-ae-rentals-api-openapi.yml
- filename: propertyindex-ae-sales-api-openapi.yml
  format: yaml
  label: PropertyIndex Sales API
  slug: propertyindex-ae-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/propertyindex-ae/openapi/propertyindex-ae-sales-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PropertyIndex Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'PropertyIndex exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PropertyIndex
provider_slug: propertyindex-ae
slug: propertyindex-ae-agentic-access
source_filename: propertyindex-ae-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-07'\nmethod: generated\nsource: openapi/propertyindex-ae-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/locations\n  method: get\n  operationId: listLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/locations/{id}\n  method: get\n  operationId: getLocation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sales\n  method: get\n  operationId: listSales\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sales/{id}\n  method: get\n  operationId: getSale\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rentals\n  method: get\n  operationId: listRentals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rentals/{id}\n  method: get\n  operationId: getRental\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market-index\n  method: get\n  operationId: listMarketIndexObservations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n\
  \  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/propertyindex-ae/agentic-access/propertyindex-ae-agentic-access.yml
summary_line: 8 operations
tags:
- Company
- Real Estate
- Dubai
- Property Data
- Market Intelligence
---
