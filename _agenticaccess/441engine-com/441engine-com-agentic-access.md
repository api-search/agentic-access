---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 8
api_specs:
- filename: 441engine-com-weather-api-openapi.yml
  format: yaml
  label: 441 Weather API
  slug: 441-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/441engine-com/openapi/441engine-com-weather-api-openapi.yml
- filename: 441engine-com-compute-api-openapi.yml
  format: yaml
  label: 441 Engine Compute API
  slug: 441engine-com-compute-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/441engine-com/openapi/441engine-com-compute-api-openapi.yml
- filename: 441engine-com-flux-api-openapi.yml
  format: yaml
  label: 441 Engine Flux API
  slug: 441engine-com-flux-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/441engine-com/openapi/441engine-com-flux-api-openapi.yml
- filename: 441engine-com-gratuit-api-openapi.yml
  format: yaml
  label: 441 Engine Gratuit API
  slug: 441engine-com-gratuit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/441engine-com/openapi/441engine-com-gratuit-api-openapi.yml
- filename: 441engine-com-seal-api-openapi.yml
  format: yaml
  label: 441 Engine Seal API
  slug: 441engine-com-seal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/441engine-com/openapi/441engine-com-seal-api-openapi.yml
- filename: 441engine-com-sources-api-openapi.yml
  format: yaml
  label: 441 Engine Sources API
  slug: 441engine-com-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/441engine-com/openapi/441engine-com-sources-api-openapi.yml
- filename: 441engine-com-verify-spot-api-openapi.yml
  format: yaml
  label: 441 Engine Verify Spot API
  slug: 441engine-com-verify-spot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/441engine-com/openapi/441engine-com-verify-spot-api-openapi.yml
- filename: 441engine-com-health-api-openapi.yml
  format: yaml
  label: 441 Engine Health API
  slug: 441engine-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/441engine-com/openapi/441engine-com-health-api-openapi.yml
consequence_counts:
  read: 8
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: 441 Engine Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: '441 Engine exposes 11 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: 441 Engine
provider_slug: 441engine-com
slug: 441engine-com-agentic-access
source_filename: 441engine-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/441engine-com-data-api-openapi.yml, openapi/441engine-com-m441-seal-api-openapi.yml,\n  openapi/441engine-com-nexus-verify-api-openapi.yml, openapi/441engine-com-weather-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 8\n    acting: 3\n  by_consequence:\n    read: 8\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/flux\n  method: get\n  operationId: getFlux\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gratuit\n  method: get\n  operationId: getGratuit\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/seal\n  method: post\n  operationId: sealImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/compute\n  method: post\n  operationId: computeHash\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/verify-spot\n  method: post\n  operationId: verifySpot\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sources\n  method: get\n  operationId: sources\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /weather\n  method: get\n  operationId: weather\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/441engine-com/agentic-access/441engine-com-agentic-access.yml
summary_line: 11 operations · 3 acting
tags:
- Company
- AI Agents
- x402
- Solana
- Payments
- Weather
- Cryptocurrency
- Chess
---
