---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 8
api_specs:
- filename: comparedge-com-compare-api-openapi.yml
  format: yaml
  label: ComparEdge Compare API
  slug: comparedge-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comparedge-com/openapi/comparedge-com-compare-api-openapi.yml
- filename: comparedge-com-cost-guide-api-openapi.yml
  format: yaml
  label: ComparEdge Cost Guide API
  slug: comparedge-com-cost-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comparedge-com/openapi/comparedge-com-cost-guide-api-openapi.yml
- filename: comparedge-com-coverage-api-openapi.yml
  format: yaml
  label: ComparEdge Coverage API
  slug: comparedge-com-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comparedge-com/openapi/comparedge-com-coverage-api-openapi.yml
- filename: comparedge-com-discover-api-openapi.yml
  format: yaml
  label: ComparEdge Discover API
  slug: comparedge-com-discover-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comparedge-com/openapi/comparedge-com-discover-api-openapi.yml
- filename: comparedge-com-history-api-openapi.yml
  format: yaml
  label: ComparEdge History API
  slug: comparedge-com-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comparedge-com/openapi/comparedge-com-history-api-openapi.yml
- filename: comparedge-com-mcp-api-openapi.yml
  format: yaml
  label: ComparEdge MCP API
  slug: comparedge-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comparedge-com/openapi/comparedge-com-mcp-api-openapi.yml
- filename: comparedge-com-pricing-api-openapi.yml
  format: yaml
  label: ComparEdge Pricing API
  slug: comparedge-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comparedge-com/openapi/comparedge-com-pricing-api-openapi.yml
- filename: comparedge-com-tco-api-openapi.yml
  format: yaml
  label: ComparEdge Tco API
  slug: comparedge-com-tco-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comparedge-com/openapi/comparedge-com-tco-api-openapi.yml
- filename: comparedge-com-usage-api-openapi.yml
  format: yaml
  label: ComparEdge Usage API
  slug: comparedge-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/comparedge-com/openapi/comparedge-com-usage-api-openapi.yml
consequence_counts:
  read: 8
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ComparEdge Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'ComparEdge exposes 10 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ComparEdge
provider_slug: comparedge-com
slug: comparedge-com-agentic-access
source_filename: comparedge-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/comparedge-com-compare-api-openapi.yml, openapi/comparedge-com-cost-guide-api-openapi.yml,\n  openapi/comparedge-com-coverage-api-openapi.yml, openapi/comparedge-com-discover-api-openapi.yml,\n  openapi/comparedge-com-history-api-openapi.yml, openapi/comparedge-com-mcp-api-openapi.yml,\n  openapi/comparedge-com-pricing-api-openapi.yml, openapi/comparedge-com-tco-api-openapi.yml,\n  openapi/comparedge-com-usage-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 8\n    acting: 2\n  by_consequence:\n    read: 8\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v2/compare\n  method: get\n  operationId: getApiV2Compare\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/cost-guide/{slug}\n  method: get\n  operationId: getApiV2CostGuideBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/coverage\n  method: get\n  operationId: getApiV2Coverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/discover\n  method: get\n  operationId: getApiV2Discover\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/history/{slug}\n  method: get\n  operationId: getApiV2HistoryBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: post\n  operationId: postApiMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/pricing/{slug}\n  method: get\n  operationId: getApiV2PricingBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/pricing\n  method: get\n  operationId: getApiV2Pricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/tco\n  method: post\n  operationId: postApiV2Tco\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/usage/{slug}\n  method: get\n  operationId: getApiV2UsageBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/comparedge-com/agentic-access/comparedge-com-agentic-access.yml
summary_line: 10 operations · 2 acting
tags:
- Company
- SaaS Pricing
- Software Comparison
- AI Tools
- Open Data
- Procurement
- MCP
- Pricing Data
---
