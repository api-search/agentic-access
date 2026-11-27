---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 6
api_specs:
- filename: symphony-fr-baskets-api-openapi.yml
  format: yaml
  label: Symphony Baskets API
  slug: symphony-fr-baskets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/symphony-fr/openapi/symphony-fr-baskets-api-openapi.yml
- filename: symphony-fr-ingredients-api-openapi.yml
  format: yaml
  label: Symphony Ingredients API
  slug: symphony-fr-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/symphony-fr/openapi/symphony-fr-ingredients-api-openapi.yml
- filename: symphony-fr-recipes-api-openapi.yml
  format: yaml
  label: Symphony Recipes API
  slug: symphony-fr-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/symphony-fr/openapi/symphony-fr-recipes-api-openapi.yml
- filename: symphony-fr-users-api-openapi.yml
  format: yaml
  label: Symphony Users API
  slug: symphony-fr-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/symphony-fr/openapi/symphony-fr-users-api-openapi.yml
consequence_counts:
  read: 6
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Symphony Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Symphony exposes 9 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Symphony
provider_slug: symphony-fr
slug: symphony-fr-agentic-access
source_filename: symphony-fr-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/symphony-fr-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 6\n    acting: 3\n  by_consequence:\n    read: 6\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /ingredients\n  method: get\n  operationId: listIngredients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipes/{recipeId}\n  method: get\n  operationId: getRecipeById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipes\n  method: post\n \
  \ operationId: createRecipe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recipes/discover\n  method: get\n  operationId: discoverRecipes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{userId}/meals/upcoming-basket\n  method: get\n  operationId: getUpcomingBasket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{userId}/meals/upcoming-basket\n  method: post\n  operationId: addMealsToUpcomingBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{userId}/meals/upcoming-basket\n  method: delete\n  operationId: removeMealsFromUpcomingBasket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users/{userId}/meals/history\n  method: get\n  operationId: getMealHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{userId}/baskets\n  method: get\n  operationId: getBaskets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/symphony-fr/agentic-access/symphony-fr-agentic-access.yml
summary_line: 9 operations · 3 acting
tags:
- Meal Delivery
- Nutrition
- Personalized Meals
- French Startup
- Health Tech
---
