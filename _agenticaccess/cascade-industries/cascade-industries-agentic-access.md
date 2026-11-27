---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 3
api_specs:
- filename: cascade-industries-balance-api-openapi.yml
  format: yaml
  label: Cascade Balance API
  slug: cascade-industries-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cascade-industries/openapi/cascade-industries-balance-api-openapi.yml
- filename: cascade-industries-device-api-openapi.yml
  format: yaml
  label: Cascade Device API
  slug: cascade-industries-device-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cascade-industries/openapi/cascade-industries-device-api-openapi.yml
- filename: cascade-industries-forecast-api-openapi.yml
  format: yaml
  label: Cascade Forecast API
  slug: cascade-industries-forecast-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cascade-industries/openapi/cascade-industries-forecast-api-openapi.yml
- filename: cascade-industries-models-api-openapi.yml
  format: yaml
  label: Cascade Models API
  slug: cascade-industries-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cascade-industries/openapi/cascade-industries-models-api-openapi.yml
- filename: cascade-industries-usage-api-openapi.yml
  format: yaml
  label: Cascade Usage API
  slug: cascade-industries-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cascade-industries/openapi/cascade-industries-usage-api-openapi.yml
consequence_counts:
  read: 3
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Cascade Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Cascade exposes 6 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Cascade
provider_slug: cascade-industries
slug: cascade-industries-agentic-access
source_filename: cascade-industries-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-03'\nmethod: generated\nsource: openapi/cascade-industries-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 3\n    acting: 3\n  by_consequence:\n    read: 3\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/forecast\n  method: post\n\
  \  operationId: runForecast\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/usage\n  method: get\n  operationId: listUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/device/code\n  method: post\n  operationId: startDeviceLogin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/device/token\n  method: post\n  operationId: pollDeviceLogin\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/cascade-industries/agentic-access/cascade-industries-agentic-access.yml
summary_line: 6 operations · 3 acting
tags:
- Company
- Time Series
- Forecasting
- Artificial Intelligence
- Machine Learning
- Foundation Models
- MCP
- Benchmarks
---
