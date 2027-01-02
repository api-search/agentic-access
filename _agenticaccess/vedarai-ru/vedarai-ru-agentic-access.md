---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 25
api_specs:
- filename: vedarai-ru-a2a-api-openapi.yml
  format: yaml
  label: Ведар A2a API
  slug: vedarai-ru-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vedarai-ru/openapi/vedarai-ru-a2a-api-openapi.yml
- filename: vedarai-ru-catalog-api-openapi.yml
  format: yaml
  label: Ведар Catalog API
  slug: vedarai-ru-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vedarai-ru/openapi/vedarai-ru-catalog-api-openapi.yml
- filename: vedarai-ru-discovery-api-openapi.yml
  format: yaml
  label: Ведар Discovery API
  slug: vedarai-ru-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vedarai-ru/openapi/vedarai-ru-discovery-api-openapi.yml
- filename: vedarai-ru-mcp-api-openapi.yml
  format: yaml
  label: Ведар MCP API
  slug: vedarai-ru-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vedarai-ru/openapi/vedarai-ru-mcp-api-openapi.yml
- filename: vedarai-ru-places-api-openapi.yml
  format: yaml
  label: Ведар Places API
  slug: vedarai-ru-places-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vedarai-ru/openapi/vedarai-ru-places-api-openapi.yml
- filename: vedarai-ru-safety-api-openapi.yml
  format: yaml
  label: Ведар Safety API
  slug: vedarai-ru-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vedarai-ru/openapi/vedarai-ru-safety-api-openapi.yml
- filename: vedarai-ru-tours-api-openapi.yml
  format: yaml
  label: Ведар Tours API
  slug: vedarai-ru-tours-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vedarai-ru/openapi/vedarai-ru-tours-api-openapi.yml
- filename: vedarai-ru-weather-api-openapi.yml
  format: yaml
  label: Ведар Weather API
  slug: vedarai-ru-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vedarai-ru/openapi/vedarai-ru-weather-api-openapi.yml
consequence_counts:
  physical: 2
  read: 25
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ведар Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/a2a
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/a2a/v1/message:send
operation_count: 29
overview: 'Ведар exposes 29 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 2 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ведар
provider_slug: vedarai-ru
slug: vedarai-ru-agentic-access
source_filename: vedarai-ru-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/vedarai-ru-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    acting: 4\n    connected: 25\n  by_consequence:\n    physical: 2\n    read: 25\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/a2a/v1/message:send\n  method: post\n  operationId: a2aSendMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/a2a/v1/tasks/{id}\n  method:\
  \ get\n  operationId: a2aGetTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/a2a/v1/tasks/{id}:cancel\n  method: post\n  operationId: a2aCancelTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/a2a/v1\n  method: get\n  operationId: a2aCardRest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/a2a\n  method: post\n  operationId: a2aJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp\n  method: post\n  operationId: mcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp\n  method: get\n  operationId: mcpInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp/server-card\n  method: get\n  operationId: mcpServerCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/routes\n  method: get\n  operationId: listCatalog\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/routes/search\n  method: get\n  operationId: searchRoutes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tours\n  method: get\n  operationId: listTours\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tours/{id}\n  method: get\n  operationId: getTour\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tours/{id}/slots\n  method: get\n  operationId: getTourSlots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tours/{id}/price\n  method:\
  \ get\n  operationId: getTourPrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/places/{id}\n  method: get\n  operationId: getPlace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/places/{id}/reviews\n  method: get\n  operationId: getPlaceReviews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/safety-status\n  method: get\n  operationId: safetyStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/safety/seismic\n  method: get\n  operationId: seismic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/safety/volcanic\n  method: get\n  operationId: volcanic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/safety/weather\n  method: get\n  operationId: safetyWeather\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/weather\n  method: get\n  operationId: weather\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/weather/zones\n  method: get\n  operationId: weatherZones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp.json\n  method: get\n  operationId: mcpManifest\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: get\n  operationId: agentCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent.json\n  method: get\n  operationId: agentCardLegacy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ai-catalog.json\n  method: get\n  operationId: aiCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/api-catalog\n  method: get\n  operationId: apiCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: openapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: llmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/vedarai-ru/agentic-access/vedarai-ru-agentic-access.yml
summary_line: 29 operations · 4 acting
tags:
- Tours
- SOS
- Kamchatka
---
