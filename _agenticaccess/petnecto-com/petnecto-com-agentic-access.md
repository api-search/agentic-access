---
acting_count: 0
action_class_counts:
  connected: 12
api_specs:
- filename: petnecto-com-about-api-openapi.yml
  format: yaml
  label: Petnecto About API
  slug: petnecto-com-about-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petnecto-com/openapi/petnecto-com-about-api-openapi.yml
- filename: petnecto-com-breeds-api-openapi.yml
  format: yaml
  label: Petnecto Breeds API
  slug: petnecto-com-breeds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petnecto-com/openapi/petnecto-com-breeds-api-openapi.yml
- filename: petnecto-com-filters-api-openapi.yml
  format: yaml
  label: Petnecto Filters API
  slug: petnecto-com-filters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petnecto-com/openapi/petnecto-com-filters-api-openapi.yml
- filename: petnecto-com-freshness-api-openapi.yml
  format: yaml
  label: Petnecto Freshness API
  slug: petnecto-com-freshness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petnecto-com/openapi/petnecto-com-freshness-api-openapi.yml
- filename: petnecto-com-pets-api-openapi.yml
  format: yaml
  label: Petnecto Pets API
  slug: petnecto-com-pets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petnecto-com/openapi/petnecto-com-pets-api-openapi.yml
- filename: petnecto-com-rescues-api-openapi.yml
  format: yaml
  label: Petnecto Rescues API
  slug: petnecto-com-rescues-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petnecto-com/openapi/petnecto-com-rescues-api-openapi.yml
- filename: petnecto-com-search-api-openapi.yml
  format: yaml
  label: Petnecto Search API
  slug: petnecto-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petnecto-com/openapi/petnecto-com-search-api-openapi.yml
- filename: petnecto-com-shelters-api-openapi.yml
  format: yaml
  label: Petnecto Shelters API
  slug: petnecto-com-shelters-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petnecto-com/openapi/petnecto-com-shelters-api-openapi.yml
- filename: petnecto-com-sources-api-openapi.yml
  format: yaml
  label: Petnecto Sources API
  slug: petnecto-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/petnecto-com/openapi/petnecto-com-sources-api-openapi.yml
consequence_counts:
  read: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Petnecto Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Petnecto exposes 12 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Petnecto
provider_slug: petnecto-com
slug: petnecto-com-agentic-access
source_filename: petnecto-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/petnecto-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 12\n  by_consequence:\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/pets\n  method: get\n  operationId: find_pets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: get\n  operationId: search_by_description\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pets/{id}/similar\n  method: get\n  operationId:\
  \ similar_pets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pets/{id}\n  method: get\n  operationId: get_pet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pets/lookup\n  method: get\n  operationId: lookup_pet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/rescues/{id}\n  method: get\n  operationId: get_rescue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/shelters\n  method: get\n  operationId: find_shelters_near\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/sources\n  method: get\n  operationId: list_sources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/freshness\n  method: get\n  operationId: source_freshness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/filters\n  method: get\n  operationId: list_filters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/about\n  method: get\n  operationId: about_this_service\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/breeds\n  method: get\n  operationId: resolve_breed\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/petnecto-com/agentic-access/petnecto-com-agentic-access.yml
summary_line: 12 operations
tags:
- Pet Adoption
- Shelter Listings
- Open Data
- JSON:API
- AI Assistant
---
