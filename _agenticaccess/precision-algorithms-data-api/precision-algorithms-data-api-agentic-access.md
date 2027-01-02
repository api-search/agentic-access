---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 12
api_specs:
- filename: precision-algorithms-data-api-markets-api-openapi.yml
  format: yaml
  label: Precision Algorithms Markets API
  slug: precision-algorithms-data-api-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precision-algorithms-data-api/openapi/precision-algorithms-data-api-markets-api-openapi.yml
- filename: precision-algorithms-data-api-mcp-api-openapi.yml
  format: yaml
  label: Precision Algorithms MCP API
  slug: precision-algorithms-data-api-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precision-algorithms-data-api/openapi/precision-algorithms-data-api-mcp-api-openapi.yml
- filename: precision-algorithms-data-api-meta-api-openapi.yml
  format: yaml
  label: Precision Algorithms Meta API
  slug: precision-algorithms-data-api-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precision-algorithms-data-api/openapi/precision-algorithms-data-api-meta-api-openapi.yml
- filename: precision-algorithms-data-api-performance-api-openapi.yml
  format: yaml
  label: Precision Algorithms Performance API
  slug: precision-algorithms-data-api-performance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precision-algorithms-data-api/openapi/precision-algorithms-data-api-performance-api-openapi.yml
- filename: precision-algorithms-data-api-settled-api-openapi.yml
  format: yaml
  label: Precision Algorithms Settled API
  slug: precision-algorithms-data-api-settled-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precision-algorithms-data-api/openapi/precision-algorithms-data-api-settled-api-openapi.yml
- filename: precision-algorithms-data-api-twins-api-openapi.yml
  format: yaml
  label: Precision Algorithms Twins API
  slug: precision-algorithms-data-api-twins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/precision-algorithms-data-api/openapi/precision-algorithms-data-api-twins-api-openapi.yml
consequence_counts:
  read: 12
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Precision Algorithms Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Precision Algorithms exposes 13 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Precision Algorithms
provider_slug: precision-algorithms-data-api
slug: precision-algorithms-data-api-agentic-access
source_filename: precision-algorithms-data-api-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/precision-algorithms-data-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 12\n    acting: 1\n  by_consequence:\n    read: 12\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/markets\n  method: get\n  operationId: listMarkets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/markets/{uid}\n  method: get\n  operationId: getMarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/markets/{uid}/history\n\
  \  method: get\n  operationId: getMarketHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/incentives\n  method: get\n  operationId: listIncentives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalysts\n  method: get\n  operationId: listCatalysts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/top-traders\n  method: get\n  operationId: listTopTraders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/twins\n  method: get\n  operationId: listTwins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/history\n  method: get\n  operationId: getMarketHistories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/settled\n  method: get\n  operationId: listSettled\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/performance\n  method: get\n  operationId: getPerformance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/markets/{uid}/comparison-evidence\n  method: get\n  operationId: getComparisonEvidence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/openapi.json\n \
  \ method: get\n  operationId: getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/precision-algorithms-data-api/agentic-access/precision-algorithms-data-api-agentic-access.yml
summary_line: 13 operations · 1 acting
tags:
- Company
- Prediction-Market
- Data API
- AI Integration
- Analytics
- Kalshi
- Polymarket
- MCP
---
