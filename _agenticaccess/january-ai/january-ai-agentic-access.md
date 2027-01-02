---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 16
api_specs:
- filename: january-ai-authentication-api-openapi.yml
  format: yaml
  label: January AI Authentication API
  slug: january-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-authentication-api-openapi.yml
- filename: january-ai-credits-api-openapi.yml
  format: yaml
  label: January AI Credits API
  slug: january-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-credits-api-openapi.yml
- filename: january-ai-extractions-api-openapi.yml
  format: yaml
  label: January AI Extractions API
  slug: january-ai-extractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-extractions-api-openapi.yml
- filename: january-ai-food-analysis-api-openapi.yml
  format: yaml
  label: January AI Food Analysis API
  slug: january-ai-food-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-food-analysis-api-openapi.yml
- filename: january-ai-food-logs-api-openapi.yml
  format: yaml
  label: January AI Food Logs API
  slug: january-ai-food-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-food-logs-api-openapi.yml
- filename: january-ai-foods-api-openapi.yml
  format: yaml
  label: January AI Foods API
  slug: january-ai-foods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-foods-api-openapi.yml
- filename: january-ai-glucose-api-openapi.yml
  format: yaml
  label: January AI Glucose API
  slug: january-ai-glucose-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-glucose-api-openapi.yml
- filename: january-ai-literature-api-openapi.yml
  format: yaml
  label: January AI Literature API
  slug: january-ai-literature-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-literature-api-openapi.yml
- filename: january-ai-patients-api-openapi.yml
  format: yaml
  label: January AI Patients API
  slug: january-ai-patients-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-patients-api-openapi.yml
- filename: january-ai-restaurants-api-openapi.yml
  format: yaml
  label: January AI Restaurants API
  slug: january-ai-restaurants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-restaurants-api-openapi.yml
- filename: january-ai-water-logs-api-openapi.yml
  format: yaml
  label: January AI Water Logs API
  slug: january-ai-water-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-water-logs-api-openapi.yml
- filename: january-ai-weight-logs-api-openapi.yml
  format: yaml
  label: January AI Weight Logs API
  slug: january-ai-weight-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-weight-logs-api-openapi.yml
- filename: january-ai-chat-completions-api-openapi.yml
  format: yaml
  label: January AI Chat Completions API
  slug: january-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/january-ai/openapi/january-ai-chat-completions-api-openapi.yml
consequence_counts:
  read: 16
  safety-critical: 1
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: January AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1.2/auth/client-token-revocations
operation_count: 31
overview: 'January AI exposes 31 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 14 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: January AI
provider_slug: january-ai
slug: january-ai-agentic-access
source_filename: january-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/january-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    acting: 15\n    connected: 16\n  by_consequence:\n    write: 14\n    read: 16\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1.2/chat/completions\n  method: post\n  operationId: createChatCompletion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1.2/extractions\n  method: post\n  operationId: createExtraction\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1.2/extractions/{job_id}\n  method: get\n  operationId: getExtraction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.2/patients/{patient_id}/snapshot\n  method: get\n  operationId: getPatientSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.2/literature/search\n  method: post\n  operationId: searchLiterature\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.2/auth/client-tokens\n  method: post\n\
  \  operationId: createClientToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1.2/auth/client-token-revocations\n  method: post\n  operationId: revokeClientTokens\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1.2/credits\n  method: get\n  operationId: getCredits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.2/foods\n  method: get\n  operationId: searchFoods\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.2/foods/autocomplete\n  method: get\n  operationId: autocompleteFoods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.2/foods/{food_id}/alternatives\n  method: post\n  operationId: suggestFoodAlternatives\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1.2/foods/barcode/{barcode}\n  method: get\n  operationId: getFoodByBarcode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.2/foods/{food_id}\n  method:\
  \ get\n  operationId: getFood\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.2/restaurants\n  method: get\n  operationId: searchRestaurants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.2/restaurants/{restaurant_id}/menu-items\n  method: get\n  operationId: listRestaurantMenuItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.2/menu-items\n  method: get\n  operationId: searchMenuItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.2/food-analysis/image\n  method: post\n  operationId: analyzeFoodImage\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1.2/food-analysis/text\n  method: post\n  operationId: analyzeFoodText\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1.2/food-analysis/corrections\n  method: post\n  operationId: correctFoodAnalysis\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1.2/food-logs\n  method: post\n\
  \  operationId: createFoodLog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1.2/food-logs\n  method: get\n  operationId: listFoodLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.2/food-logs/summary\n  method: get\n  operationId: getFoodLogSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.2/food-logs/{log_id}\n  method: get\n  operationId: getFoodLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.2/food-logs/{log_id}\n\
  \  method: patch\n  operationId: updateFoodLog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1.2/food-logs/{log_id}\n  method: delete\n  operationId: deleteFoodLog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1.2/water-logs\n  method: post\n  operationId: createWaterLog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /v1.2/water-logs\n  method: get\n  operationId: listWaterLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.2/water-logs/{log_id}\n  method: delete\n  operationId: deleteWaterLog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1.2/weight-logs\n  method: post\n  operationId: createWeightLog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1.2/weight-logs\n  method:\
  \ get\n  operationId: listWeightLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1.2/glucose/predictions\n  method: post\n  operationId: predictGlucoseResponse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/january-ai/agentic-access/january-ai-agentic-access.yml
summary_line: 31 operations · 15 acting · 1 human-in-the-loop
tags:
- Company
- Health
- Artificial Intelligence
- Data
---
