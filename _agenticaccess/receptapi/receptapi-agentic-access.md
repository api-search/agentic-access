---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: receptapi-ingredients-api-openapi.yml
  format: yaml
  label: ReceptAPI Ingredients API
  slug: receptapi-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receptapi/openapi/receptapi-ingredients-api-openapi.yml
- filename: receptapi-recipes-api-openapi.yml
  format: yaml
  label: ReceptAPI Recipes API
  slug: receptapi-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receptapi/openapi/receptapi-recipes-api-openapi.yml
- filename: receptapi-search-api-openapi.yml
  format: yaml
  label: ReceptAPI Search API
  slug: receptapi-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/receptapi/openapi/receptapi-search-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ReceptAPI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'ReceptAPI exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ReceptAPI
provider_slug: receptapi
slug: receptapi-agentic-access
source_filename: receptapi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-08'\nmethod: generated\nsource: openapi/receptapi-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /recipes\n  method: get\n  operationId: listRecipes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipes/{slug}\n  method: get\n  operationId: getRecipe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ingredients\n  method: get\n  operationId: listIngredients\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ingredients/{slug}\n  method: get\n  operationId: getIngredient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/receptapi/agentic-access/receptapi-agentic-access.yml
summary_line: 5 operations
tags:
- Recipes
- Swedish
- Food
- Data
---
