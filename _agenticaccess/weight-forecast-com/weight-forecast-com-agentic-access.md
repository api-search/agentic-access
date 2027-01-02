---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 6
api_specs:
- filename: weight-forecast-com-auth-api-openapi.yml
  format: yaml
  label: Weight Forecast Auth API
  slug: weight-forecast-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weight-forecast-com/openapi/weight-forecast-com-auth-api-openapi.yml
- filename: weight-forecast-com-food-items-api-openapi.yml
  format: yaml
  label: Weight Forecast Food Items API
  slug: weight-forecast-com-food-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weight-forecast-com/openapi/weight-forecast-com-food-items-api-openapi.yml
- filename: weight-forecast-com-health-api-openapi.yml
  format: yaml
  label: Weight Forecast Health API
  slug: weight-forecast-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weight-forecast-com/openapi/weight-forecast-com-health-api-openapi.yml
- filename: weight-forecast-com-mcp-api-openapi.yml
  format: yaml
  label: Weight Forecast MCP API
  slug: weight-forecast-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weight-forecast-com/openapi/weight-forecast-com-mcp-api-openapi.yml
- filename: weight-forecast-com-weight-entries-api-openapi.yml
  format: yaml
  label: Weight Forecast Weight Entries API
  slug: weight-forecast-com-weight-entries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/weight-forecast-com/openapi/weight-forecast-com-weight-entries-api-openapi.yml
consequence_counts:
  read: 6
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Weight Forecast Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Weight Forecast exposes 12 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Weight Forecast
provider_slug: weight-forecast-com
slug: weight-forecast-com-agentic-access
source_filename: weight-forecast-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/weight-forecast-com-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 6\n    acting: 6\n  by_consequence:\n    read: 6\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/google\n  method: post\n  operationId: exchangeGoogleIdToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/weight-entries\n  method: get\n  operationId: listWeightEntries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/weight-entries\n  method: post\n  operationId: createWeightEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/weight-entries\n  method: put\n  operationId: upsertWeightEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/weight-entries/by-date/{date}\n  method: get\n  operationId: getWeightEntryByDate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/weight-entries/by-date/{date}\n  method: delete\n  operationId: deleteWeightEntryByDate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/weight-entries/statistics\n  method: get\n  operationId: getStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/food-items\n  method: get\n  operationId: listFoodItems\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/food-items\n  method: post\n  operationId: createFoodItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp\n  method: post\n  operationId: mcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp\n  method: get\n  operationId: mcpDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/weight-forecast-com/agentic-access/weight-forecast-com-agentic-access.yml
summary_line: 12 operations · 6 acting
tags:
- Company
- Health
- Fitness
- Data
- Forecast
---
