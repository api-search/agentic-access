---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: free-cocktail-api-filter-api-openapi.yml
  format: yaml
  label: Free Cocktail API Filter API
  slug: free-cocktail-api-filter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free-cocktail-api/openapi/free-cocktail-api-filter-api-openapi.yml
- filename: free-cocktail-api-lookup-api-openapi.yml
  format: yaml
  label: Free Cocktail API Lookup API
  slug: free-cocktail-api-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free-cocktail-api/openapi/free-cocktail-api-lookup-api-openapi.yml
- filename: free-cocktail-api-search-api-openapi.yml
  format: yaml
  label: Free Cocktail API Search API
  slug: free-cocktail-api-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free-cocktail-api/openapi/free-cocktail-api-search-api-openapi.yml
- filename: free-cocktail-api-discovery-api-openapi.yml
  format: yaml
  label: Free Cocktail API Discovery API
  slug: free-cocktail-api-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free-cocktail-api/openapi/free-cocktail-api-discovery-api-openapi.yml
- filename: free-cocktail-api-lists-api-openapi.yml
  format: yaml
  label: Free Cocktail API Lists API
  slug: free-cocktail-api-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/free-cocktail-api/openapi/free-cocktail-api-lists-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Free Cocktail API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Free Cocktail API exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Free Cocktail API
provider_slug: free-cocktail-api
slug: free-cocktail-api-agentic-access
source_filename: free-cocktail-api-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/free-cocktail-api-discovery-api-openapi.yml, openapi/free-cocktail-api-filter-api-openapi.yml,\n  openapi/free-cocktail-api-lists-api-openapi.yml, openapi/free-cocktail-api-lookup-api-openapi.yml,\n  openapi/free-cocktail-api-search-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /{apiKey}/random.php\n  method: get\n  operationId: randomCocktailV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{apiKey}/popular.php\n  method: get\n  operationId:\
  \ popularCocktailsV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{apiKey}/latest.php\n  method: get\n  operationId: latestCocktailsV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{apiKey}/recent.php\n  method: get\n  operationId: recentCocktailsV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{apiKey}/filter.php\n  method: get\n  operationId: filterV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{apiKey}/list.php\n  method: get\n  operationId: listFiltersV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /{apiKey}/lookup.php\n  method: get\n  operationId: lookupV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{apiKey}/search.php\n  method: get\n  operationId: searchV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/free-cocktail-api/agentic-access/free-cocktail-api-agentic-access.yml
summary_line: 8 operations
tags:
- Beverages
- Cocktails
- Drinks
- Ingredients
- Recipes
---
