---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: tradeswithai-com-compare-api-openapi.yml
  format: yaml
  label: Trades With AI Compare API
  slug: tradeswithai-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeswithai-com/openapi/tradeswithai-com-compare-api-openapi.yml
- filename: tradeswithai-com-price-changes-api-openapi.yml
  format: yaml
  label: Trades With AI Price Changes API
  slug: tradeswithai-com-price-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeswithai-com/openapi/tradeswithai-com-price-changes-api-openapi.yml
- filename: tradeswithai-com-trade-tools-api-openapi.yml
  format: yaml
  label: Trades With AI Trade Tools API
  slug: tradeswithai-com-trade-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeswithai-com/openapi/tradeswithai-com-trade-tools-api-openapi.yml
- filename: tradeswithai-com-vendors-api-openapi.yml
  format: yaml
  label: Trades With AI Vendors API
  slug: tradeswithai-com-vendors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeswithai-com/openapi/tradeswithai-com-vendors-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Trades With AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Trades With AI exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Trades With AI
provider_slug: tradeswithai-com
slug: tradeswithai-com-agentic-access
source_filename: tradeswithai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/tradeswithai-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /trade-tools\n  method: get\n  operationId: searchTradeTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trade-tools/{slug}\n  method: get\n  operationId: getTradeTool\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compare\n  method: get\n  operationId: compareTradeTools\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vendors\n  method: get\n  operationId: searchSaasVendors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /vendors/{vendor}\n  method: get\n  operationId: getVendorPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price-changes\n  method: get\n  operationId: recentPriceChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tradeswithai-com/agentic-access/tradeswithai-com-agentic-access.yml
summary_line: 6 operations
tags:
- Company
- Artificial Intelligence
- Marketplace
- Trade
- Tools
---
