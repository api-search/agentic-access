---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: antalyatransfers-co-fx-api-openapi.yml
  format: yaml
  label: AntalyaTransfers.co Fx API
  slug: antalyatransfers-co-fx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antalyatransfers-co/openapi/antalyatransfers-co-fx-api-openapi.yml
- filename: antalyatransfers-co-locations-api-openapi.yml
  format: yaml
  label: AntalyaTransfers.co Locations API
  slug: antalyatransfers-co-locations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antalyatransfers-co/openapi/antalyatransfers-co-locations-api-openapi.yml
- filename: antalyatransfers-co-pricing-api-openapi.yml
  format: yaml
  label: AntalyaTransfers.co Pricing API
  slug: antalyatransfers-co-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antalyatransfers-co/openapi/antalyatransfers-co-pricing-api-openapi.yml
- filename: antalyatransfers-co-status-api-openapi.yml
  format: yaml
  label: AntalyaTransfers.co Status API
  slug: antalyatransfers-co-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/antalyatransfers-co/openapi/antalyatransfers-co-status-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: AntalyaTransfers.co Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'AntalyaTransfers.co exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AntalyaTransfers.co
provider_slug: antalyatransfers-co
slug: antalyatransfers-co-agentic-access
source_filename: antalyatransfers-co-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/antalyatransfers-co-fx-api-openapi.yml, openapi/antalyatransfers-co-locations-api-openapi.yml,\n  openapi/antalyatransfers-co-pricing-api-openapi.yml, openapi/antalyatransfers-co-status-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/fx/rates\n  method: get\n  operationId: getFxRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/locations/popular\n  method: get\n  operationId: listPopularLocations\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/locations/search\n  method: get\n  operationId: searchLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pricing/estimate\n  method: post\n  operationId: estimatePrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/antalyatransfers-co/agentic-access/antalyatransfers-co-agentic-access.yml
summary_line: 5 operations
tags:
- Transportation
- Travel
- Booking
- Turkey
- Taxi
---
