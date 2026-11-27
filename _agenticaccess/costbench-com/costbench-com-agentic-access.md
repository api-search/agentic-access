---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 7
api_specs:
- filename: costbench-com-compare-api-openapi.yml
  format: yaml
  label: CostBench Compare API
  slug: costbench-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costbench-com/openapi/costbench-com-compare-api-openapi.yml
- filename: costbench-com-coverage-api-openapi.yml
  format: yaml
  label: CostBench Coverage API
  slug: costbench-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costbench-com/openapi/costbench-com-coverage-api-openapi.yml
- filename: costbench-com-discover-api-openapi.yml
  format: yaml
  label: CostBench Discover API
  slug: costbench-com-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costbench-com/openapi/costbench-com-discover-api-openapi.yml
- filename: costbench-com-history-api-openapi.yml
  format: yaml
  label: CostBench History API
  slug: costbench-com-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costbench-com/openapi/costbench-com-history-api-openapi.yml
- filename: costbench-com-mcp-api-openapi.yml
  format: yaml
  label: CostBench MCP API
  slug: costbench-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costbench-com/openapi/costbench-com-mcp-api-openapi.yml
- filename: costbench-com-pricing-api-openapi.yml
  format: yaml
  label: CostBench Pricing API
  slug: costbench-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costbench-com/openapi/costbench-com-pricing-api-openapi.yml
- filename: costbench-com-tco-api-openapi.yml
  format: yaml
  label: CostBench Tco API
  slug: costbench-com-tco-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costbench-com/openapi/costbench-com-tco-api-openapi.yml
- filename: costbench-com-usage-api-openapi.yml
  format: yaml
  label: CostBench Usage API
  slug: costbench-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/costbench-com/openapi/costbench-com-usage-api-openapi.yml
consequence_counts:
  read: 7
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CostBench Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'CostBench exposes 9 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CostBench
provider_slug: costbench-com
slug: costbench-com-agentic-access
source_filename: costbench-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/costbench-com-compare-api-openapi.yml, openapi/costbench-com-coverage-api-openapi.yml,\n  openapi/costbench-com-discover-api-openapi.yml, openapi/costbench-com-history-api-openapi.yml,\n  openapi/costbench-com-mcp-api-openapi.yml, openapi/costbench-com-pricing-api-openapi.yml,\n  openapi/costbench-com-tco-api-openapi.yml, openapi/costbench-com-usage-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 7\n    acting: 2\n  by_consequence:\n    read: 7\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v2/compare\n  method: get\n  operationId: getApiV2Compare\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/coverage\n  method: get\n  operationId: getApiV2Coverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/discover\n  method: get\n  operationId: getApiV2Discover\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/history/{slug}\n  method: get\n  operationId: getApiV2HistoryBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: postMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/pricing/{slug}\n  method: get\n  operationId: getApiV2PricingBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/pricing\n  method: get\n  operationId: getApiV2Pricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/tco\n  method: post\n  operationId: postApiV2Tco\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/usage/{slug}\n  method: get\n  operationId: getApiV2UsageBySlug\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/costbench-com/agentic-access/costbench-com-agentic-access.yml
summary_line: 9 operations · 2 acting
tags:
- Company
- Software Pricing
- Software-as-a-Service
- Procurement
- Cost Intelligence
- Price Comparison
- Total Cost of Ownership
- MCP
---
