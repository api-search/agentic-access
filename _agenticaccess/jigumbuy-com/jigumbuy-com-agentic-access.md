---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 4
api_specs:
- filename: jigumbuy-com-ask-api-openapi.yml
  format: yaml
  label: JIGUMBUY (지금사) Ask API
  slug: jigumbuy-com-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jigumbuy-com/openapi/jigumbuy-com-ask-api-openapi.yml
- filename: jigumbuy-com-mcp-api-openapi.yml
  format: yaml
  label: JIGUMBUY (지금사) MCP API
  slug: jigumbuy-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jigumbuy-com/openapi/jigumbuy-com-mcp-api-openapi.yml
- filename: jigumbuy-com-price-history-api-openapi.yml
  format: yaml
  label: JIGUMBUY (지금사) Price History API
  slug: jigumbuy-com-price-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jigumbuy-com/openapi/jigumbuy-com-price-history-api-openapi.yml
- filename: jigumbuy-com-search-api-openapi.yml
  format: yaml
  label: JIGUMBUY (지금사) Search API
  slug: jigumbuy-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jigumbuy-com/openapi/jigumbuy-com-search-api-openapi.yml
- filename: jigumbuy-com-well-known-api-openapi.yml
  format: yaml
  label: JIGUMBUY (지금사) .well Known API
  slug: jigumbuy-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/jigumbuy-com/openapi/jigumbuy-com-well-known-api-openapi.yml
consequence_counts:
  read: 4
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: JIGUMBUY (지금사) Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'JIGUMBUY (지금사) exposes 5 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: JIGUMBUY (지금사)
provider_slug: jigumbuy-com
slug: jigumbuy-com-agentic-access
source_filename: jigumbuy-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-13'\nmethod: generated\nsource: openapi/jigumbuy-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 4\n    acting: 1\n  by_consequence:\n    read: 4\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /ask\n  method: get\n  operationId: askPriceSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search\n  method: get\n  operationId: searchProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcpJsonRpc\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/price-history\n  method: get\n  operationId: getPriceHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent.json\n  method: get\n  operationId: agentDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/jigumbuy-com/agentic-access/jigumbuy-com-agentic-access.yml
summary_line: 5 operations · 1 acting
tags:
- Company
- PC Parts
- Price Comparison
- Korean
---
