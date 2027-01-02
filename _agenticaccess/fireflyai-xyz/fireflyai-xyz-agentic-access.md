---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 16
api_specs:
- filename: fireflyai-xyz-market-data-api-openapi.yml
  format: yaml
  label: CFTC COT Report - Commitments of Traders Market data API
  slug: fireflyai-xyz-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fireflyai-xyz/openapi/fireflyai-xyz-market-data-api-openapi.yml
- filename: fireflyai-xyz-premium-data-api-openapi.yml
  format: yaml
  label: CFTC COT Report - Commitments of Traders Premium data API
  slug: fireflyai-xyz-premium-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fireflyai-xyz/openapi/fireflyai-xyz-premium-data-api-openapi.yml
consequence_counts:
  read: 16
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CFTC COT Report - Commitments of Traders Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'CFTC COT Report - Commitments of Traders exposes 20 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CFTC COT Report - Commitments of Traders
provider_slug: fireflyai-xyz
slug: fireflyai-xyz-agentic-access
source_filename: fireflyai-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-28'\nmethod: generated\nsource: openapi/fireflyai-xyz-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    acting: 4\n    connected: 16\n  by_consequence:\n    write: 4\n    read: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /x402/resolve_symbol\n  method: post\n  operationId: resolve_symbol\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/get_price_history\n  method: post\n  operationId: get_price_history\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/get_financials_pit\n  method: post\n  operationId: get_financials_pit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/search_filings\n  method: post\n  operationId: search_filings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/get_yield_curve\n  method: post\n  operationId: get_yield_curve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/get_cot_positioning\n  method: post\n  operationId: get_cot_positioning\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /x402/get_options_surface\n  method: post\n  operationId: get_options_surface\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/get_perp_funding\n  method: post\n  operationId: get_perp_funding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/analyze_risk\n  method: post\n  operationId: analyze_risk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/event_study\n  method: post\n  operationId: event_study\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/get_support_resistance\n  method: post\n  operationId: get_support_resistance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/get_capital_flows\n  method: post\n  operationId: get_capital_flows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/get_insider_trades\n  method: post\n  operationId: get_insider_trades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/get_institutional_holdings\n  method: post\n  operationId: get_institutional_holdings\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/get_analyst_ratings\n  method: post\n  operationId: get_analyst_ratings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/get_earnings_calendar\n  method: post\n  operationId: get_earnings_calendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/screen_stocks\n  method: post\n  operationId: screen_stocks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /x402/get_crypto_market_structure\n  method: post\n  operationId:\
  \ get_crypto_market_structure\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/get_prediction_markets\n  method: post\n  operationId: get_prediction_markets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x402/get_market_news\n  method: post\n  operationId: get_market_news\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fireflyai-xyz/agentic-access/fireflyai-xyz-agentic-access.yml
summary_line: 20 operations · 4 acting
tags:
- Company
- Finance
- MarketData
- Futures
- COT
---
