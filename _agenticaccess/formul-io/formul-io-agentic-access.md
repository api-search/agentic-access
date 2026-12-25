---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 9
api_specs:
- filename: formul-io-calculators-api-openapi.yml
  format: yaml
  label: Formul.io Calculators API
  slug: formul-io-calculators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formul-io/openapi/formul-io-calculators-api-openapi.yml
- filename: formul-io-ingredients-api-openapi.yml
  format: yaml
  label: Formul.io Ingredients API
  slug: formul-io-ingredients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formul-io/openapi/formul-io-ingredients-api-openapi.yml
- filename: formul-io-public-api-openapi.yml
  format: yaml
  label: Formul.io Public API
  slug: formul-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formul-io/openapi/formul-io-public-api-openapi.yml
- filename: formul-io-recipes-api-openapi.yml
  format: yaml
  label: Formul.io Recipes API
  slug: formul-io-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/formul-io/openapi/formul-io-recipes-api-openapi.yml
consequence_counts:
  read: 9
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Formul.io Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Formul.io exposes 11 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Formul.io
provider_slug: formul-io
slug: formul-io-agentic-access
source_filename: formul-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/formul-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 9\n    acting: 2\n  by_consequence:\n    read: 9\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /allergens\n  method: get\n  operationId: listAllergens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculators\n  method: get\n  operationId: listCalculators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculators/{type}/calculate\n  method:\
  \ post\n  operationId: runCalculation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ingredients/search\n  method: get\n  operationId: searchIngredients\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ingredients/{id}\n  method: get\n  operationId: getIngredient\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/recipes\n  method:\
  \ get\n  operationId: listPublicRecipes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipes\n  method: get\n  operationId: listRecipes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipes\n  method: post\n  operationId: createRecipe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recipes/{id}\n  method: get\n  operationId: getRecipe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipes/{id}/calculate\n  method: post\n  operationId:\
  \ calculateRecipe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/formul-io/agentic-access/formul-io-agentic-access.yml
summary_line: 11 operations · 2 acting
tags:
- Company
- Confectionery
- Food Science
- Recipe Formulation
- Water Activity
- Shelf Life
- MCP
- Food and Beverage
---
