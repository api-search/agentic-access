---
acting_count: 0
action_class_counts:
  connected: 12
api_specs:
- filename: freightos-fax-airline-specific-api-openapi.yml
  format: yaml
  label: Freightos FAX Airline Specific API
  slug: freightos-fax-airline-specific-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-fax-airline-specific-api-openapi.yml
- filename: freightos-fax-airlines-specific-api-openapi.yml
  format: yaml
  label: Freightos FAX Airlines Specific API
  slug: freightos-fax-airlines-specific-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-fax-airlines-specific-api-openapi.yml
- filename: freightos-fax-api-openapi.yml
  format: yaml
  label: Freightos Fax API
  slug: freightos-fax-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-fax-api-openapi.yml
- filename: freightos-fax-apis-api-openapi.yml
  format: yaml
  label: Freightos FAX APIs API
  slug: freightos-fax-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-fax-apis-api-openapi.yml
- filename: freightos-fbx-apis-api-openapi.yml
  format: yaml
  label: Freightos FBX APIs API
  slug: freightos-fbx-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-fbx-apis-api-openapi.yml
- filename: freightos-market-updates-api-openapi.yml
  format: yaml
  label: Freightos Market Updates API
  slug: freightos-market-updates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-market-updates-api-openapi.yml
- filename: freightos-my-routes-api-openapi.yml
  format: yaml
  label: Freightos MY ROUTES API
  slug: freightos-my-routes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-my-routes-api-openapi.yml
- filename: freightos-price-forecast-api-openapi.yml
  format: yaml
  label: Freightos Price Forecast API
  slug: freightos-price-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-price-forecast-api-openapi.yml
- filename: freightos-price-stats-api-openapi.yml
  format: yaml
  label: Freightos Price Stats API
  slug: freightos-price-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/freightos/openapi/freightos-price-stats-api-openapi.yml
consequence_counts:
  read: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Freightos Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Freightos exposes 12 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Freightos
provider_slug: freightos
slug: freightos-agentic-access
source_filename: freightos-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/freightos-external-apis-api-openapi.yml, openapi/freightos-price-forecast-api-openapi.yml,\n  openapi/freightos-price-stats-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 12\n  by_consequence:\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /fax/big_regions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fax/global\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fax/scope\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fax_airline_specific/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fax_airline_specific/airline_scope/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fbx/data/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fbx/tickers/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market_updates/\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /time_stats/\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price_forecast/\n  method: get\n  operationId: getPriceForecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price_stats/\n  method: get\n  operationId: getPriceStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price_stats/\n  method: post\n  operationId: postPriceStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/freightos/agentic-access/freightos-agentic-access.yml
summary_line: 12 operations
tags:
- Freight
- Logistics
- Shipping
- Freight Marketplace
- Air Cargo
- Ocean Freight
- Rates
- Booking
---
