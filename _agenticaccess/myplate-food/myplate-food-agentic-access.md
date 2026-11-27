---
acting_count: 0
action_class_counts:
  connected: 24
api_specs:
- filename: myplate-food-body-metrics-api-openapi.yml
  format: yaml
  label: MyPlate Body metrics API
  slug: myplate-food-body-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myplate-food/openapi/myplate-food-body-metrics-api-openapi.yml
- filename: myplate-food-energy-macros-api-openapi.yml
  format: yaml
  label: MyPlate Energy & macros API
  slug: myplate-food-energy-macros-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myplate-food/openapi/myplate-food-energy-macros-api-openapi.yml
- filename: myplate-food-guideline-tools-api-openapi.yml
  format: yaml
  label: MyPlate Guideline tools API
  slug: myplate-food-guideline-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myplate-food/openapi/myplate-food-guideline-tools-api-openapi.yml
- filename: myplate-food-meta-api-openapi.yml
  format: yaml
  label: MyPlate Meta API
  slug: myplate-food-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myplate-food/openapi/myplate-food-meta-api-openapi.yml
- filename: myplate-food-myplate-plan-api-openapi.yml
  format: yaml
  label: MyPlate MyPlate plan API
  slug: myplate-food-myplate-plan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myplate-food/openapi/myplate-food-myplate-plan-api-openapi.yml
- filename: myplate-food-recipes-api-openapi.yml
  format: yaml
  label: MyPlate Recipes API
  slug: myplate-food-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myplate-food/openapi/myplate-food-recipes-api-openapi.yml
consequence_counts:
  read: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MyPlate Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 24
overview: 'MyPlate exposes 24 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MyPlate
provider_slug: myplate-food
slug: myplate-food-agentic-access
source_filename: myplate-food-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/myplate-food-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    connected: 24\n  by_consequence:\n    read: 24\n  human_in_the_loop_required: 0\noperations:\n- path: /calculate/myplate-plan\n  method: get\n  operationId: calculate_myplate_plan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/calorie-needs\n  method: get\n  operationId: calculate_calorie_needs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/bmr\n  method:\
  \ get\n  operationId: calculate_bmr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/tdee\n  method: get\n  operationId: calculate_tdee\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/calorie-deficit\n  method: get\n  operationId: calculate_calorie_deficit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/macros\n  method: get\n  operationId: calculate_macros\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/protein\n  method: get\n  operationId: calculate_protein\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/ideal-weight\n  method: get\n  operationId: calculate_ideal_weight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/bmi\n  method: get\n  operationId: calculate_bmi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/body-fat\n  method: get\n  operationId: calculate_body_fat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/waist-to-height\n  method: get\n  operationId: calculate_waist_to_height\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /calculate/waist-to-hip\n  method: get\n  operationId: calculate_waist_to_hip\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/lean-body-mass\n  method: get\n  operationId: calculate_lean_body_mass\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/ffmi\n  method: get\n  operationId: calculate_ffmi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/water-intake\n  method: get\n  operationId: calculate_water_intake\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/weight-loss-percentage\n  method: get\n  operationId: calculate_weight_loss_percentage\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/one-rep-max\n  method: get\n  operationId: calculate_one_rep_max\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/glp1-protein\n  method: get\n  operationId: calculate_glp1_protein\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/dach-energy\n  method: get\n  operationId: calculate_dach_energy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calculate/dri\n  method: get\n  operationId: calculate_dri\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipes\n  method: get\n  operationId: search_recipes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recipes/{slug}\n  method: get\n  operationId: get_recipe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: api_index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: openapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/myplate-food/agentic-access/myplate-food-agentic-access.yml
summary_line: 24 operations
tags:
- Food
- Nutrition
- USDA
- Calculator
- Recipes
---
