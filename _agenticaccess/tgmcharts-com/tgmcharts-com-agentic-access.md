---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 4
api_specs:
- filename: tgmcharts-com-charts-api-openapi.yml
  format: yaml
  label: TGMCharts Charts API
  slug: tgmcharts-com-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgmcharts-com/openapi/tgmcharts-com-charts-api-openapi.yml
- filename: tgmcharts-com-keys-api-openapi.yml
  format: yaml
  label: TGMCharts Keys API
  slug: tgmcharts-com-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgmcharts-com/openapi/tgmcharts-com-keys-api-openapi.yml
- filename: tgmcharts-com-mcp-api-openapi.yml
  format: yaml
  label: TGMCharts MCP API
  slug: tgmcharts-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgmcharts-com/openapi/tgmcharts-com-mcp-api-openapi.yml
- filename: tgmcharts-com-series-api-openapi.yml
  format: yaml
  label: TGMCharts Series API
  slug: tgmcharts-com-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgmcharts-com/openapi/tgmcharts-com-series-api-openapi.yml
- filename: tgmcharts-com-statements-api-openapi.yml
  format: yaml
  label: TGMCharts Statements API
  slug: tgmcharts-com-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgmcharts-com/openapi/tgmcharts-com-statements-api-openapi.yml
- filename: tgmcharts-com-summary-api-openapi.yml
  format: yaml
  label: TGMCharts Summary API
  slug: tgmcharts-com-summary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tgmcharts-com/openapi/tgmcharts-com-summary-api-openapi.yml
consequence_counts:
  read: 4
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TGMCharts Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'TGMCharts exposes 7 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TGMCharts
provider_slug: tgmcharts-com
slug: tgmcharts-com-agentic-access
source_filename: tgmcharts-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/tgmcharts-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 4\n    acting: 3\n  by_consequence:\n    read: 4\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/summary/{symbol}\n  method: get\n  operationId: getStockSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/series/{symbol}/{metric}\n  method: get\n  operationId: getMetricSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/charts/{symbol}/{metric}\n  method: get\n  operationId: getMetricChart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/statements/{symbol}/{statement}\n  method: get\n  operationId: getFinancialStatement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/keys/device\n  method: post\n  operationId: requestApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/keys/device/token\n  method: post\n  operationId: pollApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/tgmcharts-com/agentic-access/tgmcharts-com-agentic-access.yml
summary_line: 7 operations · 3 acting
tags:
- Finance
- Stock Data
- Artificial Intelligence
- Investor
---
