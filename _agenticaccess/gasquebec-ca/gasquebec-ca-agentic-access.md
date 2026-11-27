---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: gasquebec-ca-cities-api-openapi.yml
  format: yaml
  label: Gas Québec Cities API
  slug: gasquebec-ca-cities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasquebec-ca/openapi/gasquebec-ca-cities-api-openapi.yml
- filename: gasquebec-ca-fair-price-api-openapi.yml
  format: yaml
  label: Gas Québec Fair Price API
  slug: gasquebec-ca-fair-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasquebec-ca/openapi/gasquebec-ca-fair-price-api-openapi.yml
- filename: gasquebec-ca-health-api-openapi.yml
  format: yaml
  label: Gas Québec Health API
  slug: gasquebec-ca-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasquebec-ca/openapi/gasquebec-ca-health-api-openapi.yml
- filename: gasquebec-ca-search-api-openapi.yml
  format: yaml
  label: Gas Québec Search API
  slug: gasquebec-ca-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasquebec-ca/openapi/gasquebec-ca-search-api-openapi.yml
- filename: gasquebec-ca-stations-api-openapi.yml
  format: yaml
  label: Gas Québec Stations API
  slug: gasquebec-ca-stations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/gasquebec-ca/openapi/gasquebec-ca-stations-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Gas Québec Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Gas Québec exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Gas Québec
provider_slug: gasquebec-ca
slug: gasquebec-ca-agentic-access
source_filename: gasquebec-ca-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/gasquebec-ca-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cities\n  method: get\n  operationId: listCities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cities/{slug}\n  method: get\n  operationId: getCityPrices\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stations/nearby\n  method: get\n  operationId: findNearbyStations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/fair-price\n  method: get\n  operationId: getFairPrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/gasquebec-ca/agentic-access/gasquebec-ca-agentic-access.yml
summary_line: 6 operations
tags:
- Company
---
