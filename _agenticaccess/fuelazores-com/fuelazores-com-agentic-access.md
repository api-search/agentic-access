---
acting_count: 0
action_class_counts:
  connected: 3
api_specs:
- filename: fuelazores-com-articles-api-openapi.yml
  format: yaml
  label: FuelAzores Articles API
  slug: fuelazores-com-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuelazores-com/openapi/fuelazores-com-articles-api-openapi.yml
- filename: fuelazores-com-history-api-openapi.yml
  format: yaml
  label: FuelAzores History API
  slug: fuelazores-com-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuelazores-com/openapi/fuelazores-com-history-api-openapi.yml
- filename: fuelazores-com-prices-api-openapi.yml
  format: yaml
  label: FuelAzores Prices API
  slug: fuelazores-com-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fuelazores-com/openapi/fuelazores-com-prices-api-openapi.yml
consequence_counts:
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FuelAzores Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 3
overview: 'FuelAzores exposes 3 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FuelAzores
provider_slug: fuelazores-com
slug: fuelazores-com-agentic-access
source_filename: fuelazores-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/fuelazores-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 3\n  by_consequence:\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/prices\n  method: get\n  operationId: get_fuel_prices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/history\n  method: get\n  operationId: get_price_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/articles\n  method: get\n  operationId: find_fuel_articles\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fuelazores-com/agentic-access/fuelazores-com-agentic-access.yml
summary_line: 3 operations
tags:
- Energy
- Fuel
- Prices
- Portugal
---
