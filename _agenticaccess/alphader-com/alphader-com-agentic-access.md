---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 17
api_specs:
- filename: alphader-com-alphader-market-data-rest-api-api-openapi.yml
  format: yaml
  label: Alphader Alphader Market Data REST API
  slug: alphader-com-alphader-market-data-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-alphader-market-data-rest-api-api-openapi.yml
- filename: alphader-com-brief-api-openapi.yml
  format: yaml
  label: Alphader Brief API
  slug: alphader-com-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-brief-api-openapi.yml
- filename: alphader-com-catalog-api-openapi.yml
  format: yaml
  label: Alphader Catalog API
  slug: alphader-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-catalog-api-openapi.yml
- filename: alphader-com-endpoints-api-openapi.yml
  format: yaml
  label: Alphader Endpoints API
  slug: alphader-com-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-endpoints-api-openapi.yml
- filename: alphader-com-health-api-openapi.yml
  format: yaml
  label: Alphader Health API
  slug: alphader-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-health-api-openapi.yml
- filename: alphader-com-llms-txt-api-openapi.yml
  format: yaml
  label: Alphader Llms.txt API
  slug: alphader-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-llms-txt-api-openapi.yml
- filename: alphader-com-mcp-api-openapi.yml
  format: yaml
  label: Alphader MCP API
  slug: alphader-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-mcp-api-openapi.yml
- filename: alphader-com-openapi-json-api-openapi.yml
  format: yaml
  label: Alphader Openapi.json API
  slug: alphader-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-openapi-json-api-openapi.yml
- filename: alphader-com-series-api-openapi.yml
  format: yaml
  label: Alphader Series API
  slug: alphader-com-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-series-api-openapi.yml
- filename: alphader-com-views-api-openapi.yml
  format: yaml
  label: Alphader Views API
  slug: alphader-com-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/alphader-com/openapi/alphader-com-views-api-openapi.yml
consequence_counts:
  read: 17
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Alphader Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'Alphader exposes 21 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Alphader
provider_slug: alphader-com
slug: alphader-com-agentic-access
source_filename: alphader-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/alphader-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 17\n    acting: 4\n  by_consequence:\n    read: 17\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/catalog\n  method: get\n  operationId: getCatalogSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog\n  method: head\n  operationId: headCatalogSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/endpoints\n  method:\
  \ get\n  operationId: listEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/endpoints\n  method: head\n  operationId: headEndpoints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/series\n  method: get\n  operationId: getSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/series\n  method: head\n  operationId: headSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brief\n  method: get\n  operationId: getOptionsBrief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/brief\n  method: head\n  operationId: headOptionsBrief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/views\n  method: get\n  operationId: listDashViews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/views\n  method: head\n  operationId: headDashViews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/views\n  method: post\n  operationId: createDashView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/views/{id}\n  method: patch\n  operationId: updateDashView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/views/{id}\n  method: delete\n  operationId: deleteDashView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /\n  method: get\n  operationId: getRootDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApiSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: head\n  operationId: headOpenApiSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getLlmsGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: head\n  operationId: headLlmsGuide\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: head\n  operationId: headHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/alphader-com/agentic-access/alphader-com-agentic-access.yml
summary_line: 21 operations · 4 acting
tags:
- Cryptocurrency
- Derivatives
- Options
- Perpetuals
- Futures
- Market Data
- Volatility
- Analytics
- REST API
- MCP
- Trading
---
