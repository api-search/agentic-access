---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 19
api_specs:
- filename: fetchdelta-com-data-qa-api-openapi.yml
  format: yaml
  label: FetchDelta Data Qa API
  slug: fetchdelta-com-data-qa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchdelta-com/openapi/fetchdelta-com-data-qa-api-openapi.yml
- filename: fetchdelta-com-gpu-api-openapi.yml
  format: yaml
  label: FetchDelta Gpu API
  slug: fetchdelta-com-gpu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchdelta-com/openapi/fetchdelta-com-gpu-api-openapi.yml
- filename: fetchdelta-com-meta-api-openapi.yml
  format: yaml
  label: FetchDelta Meta API
  slug: fetchdelta-com-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchdelta-com/openapi/fetchdelta-com-meta-api-openapi.yml
- filename: fetchdelta-com-monitoring-api-openapi.yml
  format: yaml
  label: FetchDelta Monitoring API
  slug: fetchdelta-com-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchdelta-com/openapi/fetchdelta-com-monitoring-api-openapi.yml
- filename: fetchdelta-com-preview-api-openapi.yml
  format: yaml
  label: FetchDelta Preview API
  slug: fetchdelta-com-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchdelta-com/openapi/fetchdelta-com-preview-api-openapi.yml
- filename: fetchdelta-com-pricing-api-openapi.yml
  format: yaml
  label: FetchDelta Pricing API
  slug: fetchdelta-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchdelta-com/openapi/fetchdelta-com-pricing-api-openapi.yml
- filename: fetchdelta-com-url-fetch-api-openapi.yml
  format: yaml
  label: FetchDelta URL Fetch API
  slug: fetchdelta-com-url-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchdelta-com/openapi/fetchdelta-com-url-fetch-api-openapi.yml
- filename: fetchdelta-com-weather-api-openapi.yml
  format: yaml
  label: FetchDelta Weather API
  slug: fetchdelta-com-weather-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchdelta-com/openapi/fetchdelta-com-weather-api-openapi.yml
- filename: fetchdelta-com-web-api-openapi.yml
  format: yaml
  label: FetchDelta Web API
  slug: fetchdelta-com-web-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchdelta-com/openapi/fetchdelta-com-web-api-openapi.yml
- filename: fetchdelta-com-x402-api-openapi.yml
  format: yaml
  label: FetchDelta X402 API
  slug: fetchdelta-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fetchdelta-com/openapi/fetchdelta-com-x402-api-openapi.yml
consequence_counts:
  read: 19
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FetchDelta Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'FetchDelta exposes 20 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FetchDelta
provider_slug: fetchdelta-com
slug: fetchdelta-com-agentic-access
source_filename: fetchdelta-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/fetchdelta-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 19\n    acting: 1\n  by_consequence:\n    read: 19\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /manifest\n  method: get\n  operationId: manifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: get\n  operationId:\
  \ agentCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/resolve/preview\n  method: get\n  operationId: previewResolvePage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/resolve\n  method: get\n  operationId: resolvePage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/diff\n  method: get\n  operationId: diffPage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pricing-snapshot\n  method: get\n  operationId: pricingSnapshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/page-watch-30d\n  method: get\n  operationId: createPageWatch30d\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/page-watch-30d/{id}\n  method: get\n  operationId: getPageWatch30d\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402-market/preview\n  method: get\n  operationId: previewX402Market\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402-scout\n  method: get\n  operationId: x402Scout\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402-market\n  method: get\n  operationId: x402Market\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/weather\n  method: get\n  operationId: weather\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gpu-prices\n  method: get\n  operationId: gpuPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gpu-history\n  method: get\n  operationId: gpuHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gpu-series\n  method: get\n  operationId: gpuSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/gpu-prices/preview\n\
  \  method: get\n  operationId: previewGpu\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/weather/preview\n  method: get\n  operationId: previewWeather\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data-qa/preview\n  method: post\n  operationId: previewDataQa\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data-qa\n  method: post\n  operationId: dataQa\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/fetchdelta-com/agentic-access/fetchdelta-com-agentic-access.yml
summary_line: 20 operations · 1 acting
tags:
- Company
- Artificial Intelligence
- Data
- Pricing
- GPU
- MCP
- Web Scraping
- x402
---
