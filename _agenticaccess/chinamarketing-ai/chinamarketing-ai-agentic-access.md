---
acting_count: 0
action_class_counts:
  connected: 26
api_specs:
- filename: chinamarketing-ai-market-data-research-api-openapi.yml
  format: yaml
  label: China Marketing AI Market Data and Research API
  slug: chinamarketing-ai-market-data-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinamarketing-ai/openapi/chinamarketing-ai-market-data-research-api-openapi.yml
- filename: chinamarketing-ai-site-search-api-openapi.yml
  format: yaml
  label: China Marketing AI Site Search API
  slug: chinamarketing-ai-site-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinamarketing-ai/openapi/chinamarketing-ai-site-search-api-openapi.yml
consequence_counts:
  read: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: China Marketing AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'China Marketing AI exposes 26 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: China Marketing AI
provider_slug: chinamarketing-ai
slug: chinamarketing-ai-agentic-access
source_filename: chinamarketing-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: generated\nsource: openapi/chinamarketing-ai-market-data-research-api-openapi.yml, openapi/chinamarketing-ai-site-search-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 26\n  by_consequence:\n    read: 26\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/market-data/spend/months\n  method: get\n  operationId: spend_months\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market-data/spend/countries\n  method: get\n  operationId: spend_countries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market-data/spend/summary\n  method: get\n  operationId: spend_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market-data/spend/trends\n  method: get\n  operationId: spend_trends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market-data/spend/series\n  method: get\n  operationId: spend_series\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market-data/flights/months\n  method: get\n  operationId: flight_months\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market-data/flights/summary\n\
  \  method: get\n  operationId: flight_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market-data/flights/trend\n  method: get\n  operationId: flight_trend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market-data/flights/top-routes\n  method: get\n  operationId: flight_top_routes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market-data/flights/ranking\n  method: get\n  operationId: flight_ranking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market-data/flights/growth\n  method: get\n  operationId: flight_growth\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market-data/flights/aggregate\n  method: get\n  operationId: flight_aggregate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market-data/availability\n  method: get\n  operationId: market_availability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/research/list_china_research\n  method: post\n  operationId: list_china_research\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/research/search_china_research\n  method: post\n  operationId: search_china_research\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/research/list_china_changes\n  method: post\n  operationId: list_china_changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/research/get_china_intelligence\n  method: post\n  operationId: get_china_intelligence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/research/get_china_ai\n  method: post\n  operationId: get_china_ai\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/research/preview_china_brief\n  method: post\n  operationId: preview_china_brief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/research/recovery\n  method: get\n  operationId: recover_china_research\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market-data/consumer/catalog\n  method: get\n  operationId: consumer_catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market-data/consumer/lookup\n  method: get\n  operationId: consumer_lookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market-data/consumer/trend\n  method: get\n  operationId: consumer_trend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market-data/consumer/compare\n\
  \  method: get\n  operationId: consumer_compare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market-data/consumer/brief\n  method: get\n  operationId: consumer_brief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/search\n  method: get\n  operationId: searchPublicSite\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/chinamarketing-ai/agentic-access/chinamarketing-ai-agentic-access.yml
summary_line: 26 operations
tags:
- Company
- Marketing
- China
- Generative Engine Optimization
- Market Intelligence
- MCP
- AI Agents
- Market Data
- x402
---
