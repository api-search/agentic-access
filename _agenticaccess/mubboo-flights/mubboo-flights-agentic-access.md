---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: mubboo-flights-context-api-openapi.yml
  format: yaml
  label: Mubboo Flights Context API
  slug: mubboo-flights-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mubboo-flights/openapi/mubboo-flights-context-api-openapi.yml
- filename: mubboo-flights-markdown-api-openapi.yml
  format: yaml
  label: Mubboo Flights Markdown API
  slug: mubboo-flights-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mubboo-flights/openapi/mubboo-flights-markdown-api-openapi.yml
- filename: mubboo-flights-routes-api-openapi.yml
  format: yaml
  label: Mubboo Flights Routes API
  slug: mubboo-flights-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mubboo-flights/openapi/mubboo-flights-routes-api-openapi.yml
- filename: mubboo-flights-travel-api-openapi.yml
  format: yaml
  label: Mubboo Flights Travel API
  slug: mubboo-flights-travel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mubboo-flights/openapi/mubboo-flights-travel-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Mubboo Flights Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Mubboo Flights exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Mubboo Flights
provider_slug: mubboo-flights
slug: mubboo-flights-agentic-access
source_filename: mubboo-flights-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/mubboo-flights-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/markdown\n  method: get\n  operationId: getMarkdownPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/travel/places\n  method: get\n  operationId: searchAirportsAndCities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/routes/{market}/{origin}/{destination}/price\n\
  \  method: get\n  operationId: getRoutePriceObservation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/routes/{market}/{origin}/{destination}/monthly-prices\n  method: get\n  operationId: getMonthlyRoutePriceObservations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/context/capabilities\n  method: get\n  operationId: getTravelContextCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mubboo-flights/agentic-access/mubboo-flights-agentic-access.yml
summary_line: 5 operations
tags:
- Company
- Flights
- Travel
- Search
- Comparison
---
