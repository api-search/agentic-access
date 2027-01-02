---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 6
api_specs:
- filename: myfooddata-com-foods-api-openapi.yml
  format: yaml
  label: MyFoodData Nutrition API Foods API
  slug: myfooddata-com-foods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfooddata-com/openapi/myfooddata-com-foods-api-openapi.yml
- filename: myfooddata-com-health-api-openapi.yml
  format: yaml
  label: MyFoodData Nutrition API Health API
  slug: myfooddata-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfooddata-com/openapi/myfooddata-com-health-api-openapi.yml
- filename: myfooddata-com-mcp-api-openapi.yml
  format: yaml
  label: MyFoodData Nutrition API MCP API
  slug: myfooddata-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfooddata-com/openapi/myfooddata-com-mcp-api-openapi.yml
- filename: myfooddata-com-plans-api-openapi.yml
  format: yaml
  label: MyFoodData Nutrition API Plans API
  slug: myfooddata-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfooddata-com/openapi/myfooddata-com-plans-api-openapi.yml
- filename: myfooddata-com-recipes-api-openapi.yml
  format: yaml
  label: MyFoodData Nutrition API Recipes API
  slug: myfooddata-com-recipes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfooddata-com/openapi/myfooddata-com-recipes-api-openapi.yml
- filename: myfooddata-com-search-api-openapi.yml
  format: yaml
  label: MyFoodData Nutrition API Search API
  slug: myfooddata-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myfooddata-com/openapi/myfooddata-com-search-api-openapi.yml
consequence_counts:
  read: 6
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MyFoodData Nutrition API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'MyFoodData Nutrition API exposes 9 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MyFoodData Nutrition API
provider_slug: myfooddata-com
slug: myfooddata-com-agentic-access
source_filename: myfooddata-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-22'\nmethod: generated\nsource: openapi/myfooddata-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 6\n    acting: 3\n  by_consequence:\n    read: 6\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/plans\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/foods/{fdc_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/foods/upc/{code}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/foods\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/foods/batch\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/recipes/analyze\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/myfooddata-com/agentic-access/myfooddata-com-agentic-access.yml
summary_line: 9 operations · 3 acting
tags:
- Company
- Nutrition
- Food Data
- Free
- Database
---
