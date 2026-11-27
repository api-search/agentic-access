---
acting_count: 0
action_class_counts:
  connected: 17
api_specs:
- filename: mealdb-categories-php-api-openapi.yml
  format: yaml
  label: TheMealDB Categories.php API
  slug: mealdb-categories-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-categories-php-api-openapi.yml
- filename: mealdb-filter-php-api-openapi.yml
  format: yaml
  label: TheMealDB Filter.php API
  slug: mealdb-filter-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-filter-php-api-openapi.yml
- filename: mealdb-list-php-api-openapi.yml
  format: yaml
  label: TheMealDB List.php API
  slug: mealdb-list-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-list-php-api-openapi.yml
- filename: mealdb-lookup-php-api-openapi.yml
  format: yaml
  label: TheMealDB Lookup.php API
  slug: mealdb-lookup-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-lookup-php-api-openapi.yml
- filename: mealdb-premium-api-openapi.yml
  format: yaml
  label: TheMealDB Premium API
  slug: mealdb-premium-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-premium-api-openapi.yml
- filename: mealdb-random-php-api-openapi.yml
  format: yaml
  label: TheMealDB Random.php API
  slug: mealdb-random-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-random-php-api-openapi.yml
- filename: mealdb-search-php-api-openapi.yml
  format: yaml
  label: TheMealDB Search.php API
  slug: mealdb-search-php-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-search-php-api-openapi.yml
- filename: mealdb-discovery-api-openapi.yml
  format: yaml
  label: TheMealDB Discovery API
  slug: mealdb-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-discovery-api-openapi.yml
- filename: mealdb-filter-api-openapi.yml
  format: yaml
  label: TheMealDB Filter API
  slug: mealdb-filter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-filter-api-openapi.yml
- filename: mealdb-lists-api-openapi.yml
  format: yaml
  label: TheMealDB Lists API
  slug: mealdb-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-lists-api-openapi.yml
- filename: mealdb-lookup-api-openapi.yml
  format: yaml
  label: TheMealDB Lookup API
  slug: mealdb-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-lookup-api-openapi.yml
- filename: mealdb-search-api-openapi.yml
  format: yaml
  label: TheMealDB Search API
  slug: mealdb-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mealdb/openapi/mealdb-search-api-openapi.yml
consequence_counts:
  read: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TheMealDB Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 17
overview: 'TheMealDB exposes 17 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TheMealDB
provider_slug: mealdb
slug: mealdb-agentic-access
source_filename: mealdb-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/mealdb-categories-php-api-openapi.yml, openapi/mealdb-discovery-api-openapi.yml,\n  openapi/mealdb-filter-api-openapi.yml, openapi/mealdb-filter-php-api-openapi.yml, openapi/mealdb-list-php-api-openapi.yml,\n  openapi/mealdb-lists-api-openapi.yml, openapi/mealdb-lookup-api-openapi.yml, openapi/mealdb-lookup-php-api-openapi.yml,\n  openapi/mealdb-premium-api-openapi.yml, openapi/mealdb-random-php-api-openapi.yml, openapi/mealdb-search-api-openapi.yml,\n  openapi/mealdb-search-php-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 17\n  by_consequence:\n    read: 17\n  human_in_the_loop_required: 0\noperations:\n- path: /categories.php\n\
  \  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{apiKey}/random.php\n  method: get\n  operationId: randomMealV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{apiKey}/randomselection.php\n  method: get\n  operationId: randomSelectionV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{apiKey}/popular.php\n  method: get\n  operationId: popularMealsV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{apiKey}/latest.php\n  method: get\n  operationId: latestMealsV2\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{apiKey}/filter.php\n  method: get\n  operationId: filterV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /filter.php\n  method: get\n  operationId: filterMeals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /list.php\n  method: get\n  operationId: listOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{apiKey}/list.php\n  method: get\n  operationId: listFiltersV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{apiKey}/categories.php\n  method: get\n  operationId: categoriesV2\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{apiKey}/lookup.php\n  method: get\n  operationId: lookupV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lookup.php\n  method: get\n  operationId: lookupMeal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /randomselection.php\n  method: get\n  operationId: getRandomSelection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /latest.php\n  method: get\n  operationId: getLatestMeals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /random.php\n  method: get\n  operationId: getRandomMeal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{apiKey}/search.php\n  method: get\n  operationId: searchV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search.php\n  method: get\n  operationId: searchMeals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mealdb/agentic-access/mealdb-agentic-access.yml
summary_line: 17 operations
tags:
- Food
- Recipes
- Meals
- Cooking
- Ingredients
- Cuisine
- Open Data
---
