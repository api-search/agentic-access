---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 1
api_specs:
- filename: valuedge-mcp-api-openapi.yml
  format: yaml
  label: ValuEdge MCP API
  slug: valuedge-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valuedge/openapi/valuedge-mcp-api-openapi.yml
- filename: valuedge-well-known-api-openapi.yml
  format: yaml
  label: ValuEdge .well Known API
  slug: valuedge-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/valuedge/openapi/valuedge-well-known-api-openapi.yml
consequence_counts:
  read: 1
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ValuEdge Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'ValuEdge exposes 12 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 11 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ValuEdge
provider_slug: valuedge
slug: valuedge-agentic-access
source_filename: valuedge-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: generated\nsource: openapi/valuedge-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    acting: 11\n    connected: 1\n  by_consequence:\n    write: 11\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp\n  method: post\n  operationId: callValuEdgeMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - openid\n    - profile\n- path: /mcp/screener\n  method: post\n  operationId: callValuEdgeScreenerMcp\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - openid\n    - profile\n- path: /mcp/stock-analysis\n  method: post\n  operationId: mcpStockAnalysis\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - openid\n    - profile\n- path: /mcp/technical-analysis\n  method: post\n  operationId: mcpTechnicalAnalysis\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n \
  \     - abnormal\n      - high-value\n    audit: required\n    scope:\n    - openid\n    - profile\n- path: /mcp/portfolio\n  method: post\n  operationId: callValuEdgePortfolioMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - openid\n    - profile\n- path: /mcp/watchlist\n  method: post\n  operationId: mcpWatchlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - openid\n    - profile\n- path: /mcp/trading\n  method: post\n  operationId: mcpTrading\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - openid\n    - profile\n- path: /mcp/quant\n  method: post\n  operationId: mcpQuant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - openid\n    - profile\n- path: /mcp/broker-sync\n  method: post\n  operationId: mcpBrokerSync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  \    scope:\n    - openid\n    - profile\n- path: /mcp/market-data\n  method: post\n  operationId: mcpMarketData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - openid\n    - profile\n- path: /mcp/ownership\n  method: post\n  operationId: mcpOwnership\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - openid\n    - profile\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: getMainProtectedResourceMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - openid\n    - profile\n"
source_yaml_url: https://artifacts.apis.io/valuedge/agentic-access/valuedge-agentic-access.yml
summary_line: 12 operations · 11 acting
tags:
- Valuation
- Portfolio Tracking
- Stock Screener
---
