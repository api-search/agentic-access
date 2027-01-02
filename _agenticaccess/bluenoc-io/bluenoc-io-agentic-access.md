---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 6
api_specs:
- filename: bluenoc-io-content-api-openapi.yml
  format: yaml
  label: BlueNOC Content API
  slug: bluenoc-io-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluenoc-io/openapi/bluenoc-io-content-api-openapi.yml
- filename: bluenoc-io-discovery-api-openapi.yml
  format: yaml
  label: BlueNOC Discovery API
  slug: bluenoc-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluenoc-io/openapi/bluenoc-io-discovery-api-openapi.yml
- filename: bluenoc-io-pricing-api-openapi.yml
  format: yaml
  label: BlueNOC Pricing API
  slug: bluenoc-io-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluenoc-io/openapi/bluenoc-io-pricing-api-openapi.yml
- filename: bluenoc-io-product-api-openapi.yml
  format: yaml
  label: BlueNOC Product API
  slug: bluenoc-io-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bluenoc-io/openapi/bluenoc-io-product-api-openapi.yml
consequence_counts:
  read: 6
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: BlueNOC Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'BlueNOC exposes 7 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: BlueNOC
provider_slug: bluenoc-io
slug: bluenoc-io-agentic-access
source_filename: bluenoc-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/bluenoc-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 6\n    acting: 1\n  by_consequence:\n    read: 6\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api\n  method: get\n  operationId: getApiIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - public:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/product\n  method: get\n  operationId: getProductOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - public:read\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/public/v1/pricing\n  method: get\n  operationId: getPricingModel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - public:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/pricing/quote\n  method: get\n  operationId: getPricingQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - pricing:quote\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/articles\n  method: get\n  operationId: listArticles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - public:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/company\n  method: get\n  operationId: getCompanyContact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - public:read\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/public/v1/pricing/quotes\n  method: post\n  operationId: createPricingQuotes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - pricing:quote\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/bluenoc-io/agentic-access/bluenoc-io-agentic-access.yml
summary_line: 7 operations · 1 acting
tags:
- Company
- Firewall
- Security Monitoring
- Network Security
- MSP
- Fortinet
- Check Point
- MCP
- Pricing
---
