---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 7
api_specs:
- filename: skilimone-com-catalog-api-openapi.yml
  format: yaml
  label: Ski Limone Catalog API
  slug: skilimone-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skilimone-com/openapi/skilimone-com-catalog-api-openapi.yml
- filename: skilimone-com-mcp-api-openapi.yml
  format: yaml
  label: Ski Limone MCP API
  slug: skilimone-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skilimone-com/openapi/skilimone-com-mcp-api-openapi.yml
- filename: skilimone-com-search-api-openapi.yml
  format: yaml
  label: Ski Limone Search API
  slug: skilimone-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skilimone-com/openapi/skilimone-com-search-api-openapi.yml
- filename: skilimone-com-snow-api-openapi.yml
  format: yaml
  label: Ski Limone Snow API
  slug: skilimone-com-snow-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/skilimone-com/openapi/skilimone-com-snow-api-openapi.yml
consequence_counts:
  read: 7
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ski Limone Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Ski Limone exposes 8 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ski Limone
provider_slug: skilimone-com
slug: skilimone-com-agentic-access
source_filename: skilimone-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: generated\nsource: openapi/skilimone-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 7\n    acting: 1\n  by_consequence:\n    read: 7\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/ai/v2\n  method: get\n  operationId: getDestinationCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ai/v2/health\n  method: get\n  operationId: getCatalogHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search\n  method:\
  \ get\n  operationId: searchContent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/snow-report\n  method: get\n  operationId: getSnowReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/conditions\n  method: get\n  operationId: getCompactConditions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/weather\n  method: get\n  operationId: getWeatherForecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/webcams\n  method: get\n  operationId: getWebcams\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp/mcp\n  method: post\n  operationId: mcpStreamableHttp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/skilimone-com/agentic-access/skilimone-com-agentic-access.yml
summary_line: 8 operations · 1 acting
tags:
- Company
- Travel
- Ski Resorts
- Hospitality
- Weather
- MCP
---
