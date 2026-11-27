---
acting_count: 0
action_class_counts:
  connected: 12
api_specs:
- filename: corkandcurve-com-bookable-api-openapi.yml
  format: yaml
  label: Cork & Curve Bookable API
  slug: corkandcurve-com-bookable-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corkandcurve-com/openapi/corkandcurve-com-bookable-api-openapi.yml
- filename: corkandcurve-com-festivals-api-openapi.yml
  format: yaml
  label: Cork & Curve Festivals API
  slug: corkandcurve-com-festivals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corkandcurve-com/openapi/corkandcurve-com-festivals-api-openapi.yml
- filename: corkandcurve-com-meta-api-openapi.yml
  format: yaml
  label: Cork & Curve Meta API
  slug: corkandcurve-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corkandcurve-com/openapi/corkandcurve-com-meta-api-openapi.yml
- filename: corkandcurve-com-places-api-openapi.yml
  format: yaml
  label: Cork & Curve Places API
  slug: corkandcurve-com-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corkandcurve-com/openapi/corkandcurve-com-places-api-openapi.yml
- filename: corkandcurve-com-site-api-openapi.yml
  format: yaml
  label: Cork & Curve Site API
  slug: corkandcurve-com-site-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/corkandcurve-com/openapi/corkandcurve-com-site-api-openapi.yml
consequence_counts:
  read: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Cork & Curve Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Cork & Curve exposes 12 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Cork & Curve
provider_slug: corkandcurve-com
slug: corkandcurve-com-agentic-access
source_filename: corkandcurve-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/corkandcurve-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 12\n  by_consequence:\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/health\n  method: get\n  operationId: health_api_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cities\n  method: get\n  operationId: cities_api_v1_cities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/places\n  method: get\n\
  \  operationId: places_api_v1_places_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/plan/{country}/{city}\n  method: get\n  operationId: plan_api_v1_plan__country___city__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/places/{country}/{city}/{kind}/{slug}\n  method: get\n  operationId: place_api_v1_places__country___city___kind___slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/festivals\n  method: get\n  operationId: festivals_api_v1_festivals_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/experiences\n  method:\
  \ get\n  operationId: experiences_api_v1_experiences_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stays/{country}/{city}\n  method: get\n  operationId: stays_api_v1_stays__country___city__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cars/{country}/{city}\n  method: get\n  operationId: cars_api_v1_cars__country___city__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dishes\n  method: get\n  operationId: dishes_api_v1_dishes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/itineraries/{country}/{city}\n  method: get\n\
  \  operationId: itineraries_api_v1_itineraries__country___city__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/expand/search\n  method: get\n  operationId: expand_search_api_expand_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/corkandcurve-com/agentic-access/corkandcurve-com-agentic-access.yml
summary_line: 12 operations
tags:
- Company
- Wine
- Travel
- Travel Guides
- Publishing
- Food and Beverage
- MCP
---
