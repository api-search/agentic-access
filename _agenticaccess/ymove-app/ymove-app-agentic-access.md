---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 19
api_specs:
- filename: ymove-app-account-api-openapi.yml
  format: yaml
  label: Your Move Account API
  slug: ymove-app-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ymove-app/openapi/ymove-app-account-api-openapi.yml
- filename: ymove-app-exercises-api-openapi.yml
  format: yaml
  label: Your Move Exercises API
  slug: ymove-app-exercises-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ymove-app/openapi/ymove-app-exercises-api-openapi.yml
- filename: ymove-app-form-analysis-api-openapi.yml
  format: yaml
  label: Your Move Form Analysis API
  slug: ymove-app-form-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ymove-app/openapi/ymove-app-form-analysis-api-openapi.yml
- filename: ymove-app-meal-plans-api-openapi.yml
  format: yaml
  label: Your Move Meal Plans API
  slug: ymove-app-meal-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ymove-app/openapi/ymove-app-meal-plans-api-openapi.yml
- filename: ymove-app-nutrition-api-openapi.yml
  format: yaml
  label: Your Move Nutrition API
  slug: ymove-app-nutrition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ymove-app/openapi/ymove-app-nutrition-api-openapi.yml
- filename: ymove-app-programs-api-openapi.yml
  format: yaml
  label: Your Move Programs API
  slug: ymove-app-programs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ymove-app/openapi/ymove-app-programs-api-openapi.yml
- filename: ymove-app-recipes-api-openapi.yml
  format: yaml
  label: Your Move Recipes API
  slug: ymove-app-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ymove-app/openapi/ymove-app-recipes-api-openapi.yml
- filename: ymove-app-workouts-api-openapi.yml
  format: yaml
  label: Your Move Workouts API
  slug: ymove-app-workouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ymove-app/openapi/ymove-app-workouts-api-openapi.yml
consequence_counts:
  read: 19
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Your Move Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 27
overview: 'Your Move exposes 27 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Your Move
provider_slug: ymove-app
slug: ymove-app-agentic-access
source_filename: ymove-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/ymove-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    connected: 19\n    acting: 8\n  by_consequence:\n    read: 19\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /exercises\n  method: get\n  operationId: listExercises\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exercises/exercise-types\n  method: get\n  operationId: listExerciseTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exercises/muscle-groups\n\
  \  method: get\n  operationId: listMuscleGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exercises/{id}/body-map\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exercises/equipment\n  method: get\n  operationId: listEquipment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exercises/{id}\n  method: get\n  operationId: getExercise\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workouts/generate\n  method: get\n  operationId: generateWorkout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /programs/generate\n  method: get\n  operationId: generateProgram\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /posture/analyze\n  method: post\n  operationId: analyzePosture\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /upgrade\n  method: get\n  operationId: getUpgradeInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /upgrade\n  method: post\n  operationId: upgradeSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /foods\n  method: get\n  operationId: searchFoods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /foods/{id}\n  method: get\n  operationId: getFood\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /foods/barcode/{upc}\n  method: get\n  operationId: getFoodByBarcode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /foods/log/text\n  method: post\n  operationId: analyzeFoodText\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /foods/log/photo\n  method: post\n  operationId: analyzeFoodPhoto\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /foods/log/audio\n  method: post\n  operationId: analyzeFoodAudio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /foods/glycemic/ingredients\n  method: post\n  operationId: analyzeIngredientsGlycemic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /foods/glycemic/waiver\n  method: get\n  operationId: getGlycemicWaiver\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /foods/glycemic/waiver\n  method: post\n  operationId: acceptGlycemicWaiver\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /foods/glycemic/photo\n  method: post\n  operationId: analyzeMealGlycemic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recipes/search\n  method: get\n  operationId: searchRecipes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipes/{id}\n  method: get\n  operationId: getRecipe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipes/diets\n  method: get\n  operationId: listDietTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /recipes/meal-types\n  method: get\n  operationId: listMealTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mealplans/generate\n  method: get\n  operationId: generateMealPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ymove-app/agentic-access/ymove-app-agentic-access.yml
summary_line: 27 operations · 8 acting
tags:
- Fitness
- Video
- Nutrition
- White Label
---
