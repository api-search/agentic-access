---
acting_count: 0
action_class_counts:
  connected: 18
api_specs:
- filename: quantustik-com-public-v1-api-openapi.yml
  format: yaml
  label: Quantustik Public V1 API
  slug: quantustik-com-public-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quantustik-com/openapi/quantustik-com-public-v1-api-openapi.yml
consequence_counts:
  read: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Quantustik Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'Quantustik exposes 18 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Quantustik
provider_slug: quantustik-com
slug: quantustik-com-agentic-access
source_filename: quantustik-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/quantustik-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 18\n  by_consequence:\n    read: 18\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/health\n  method: get\n  operationId: health_api_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/market/fear-greed\n  method: get\n  operationId: get_fear_greed_api_v1_market_fear_greed_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/market/conditions\n\
  \  method: get\n  operationId: get_market_conditions_v1_api_v1_market_conditions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/earnings/{ticker}\n  method: get\n  operationId: get_earnings_v1_api_v1_earnings__ticker__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/market/correlations\n  method: get\n  operationId: get_correlations_api_v1_market_correlations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insider/screener\n  method: get\n  operationId: get_insider_screener_route_api_v1_insider_screener_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/insider/feed\n  method: get\n  operationId: get_insider_feed_route_api_v1_insider_feed_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/filings/digest\n  method: get\n  operationId: get_filings_digest_feed_route_api_v1_filings_digest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/filings/digest/10-k\n  method: get\n  operationId: get_filings_10k_digest_feed_route_api_v1_filings_digest_10_k_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/filings/digest/{ticker}\n  method: get\n  operationId: get_filings_digest_ticker_route_api_v1_filings_digest__ticker__get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/filings/feed\n  method: get\n  operationId: get_filings_feed_route_api_v1_filings_feed_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/filings/8-k/feed\n  method: get\n  operationId: get_filings_8k_feed_route_api_v1_filings_8_k_feed_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/filings/language-diff/{ticker}\n  method: get\n  operationId: get_filing_language_diff_route_api_v1_filings_language_diff__ticker__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/institutional/feed\n  method: get\n  operationId: get_institutional_feed_route_api_v1_institutional_feed_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/institutional/{ticker}\n  method: get\n  operationId: get_institutional_activity_route_api_v1_institutional__ticker__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insider/{ticker}\n  method: get\n  operationId: get_insider_pulse_route_api_v1_insider__ticker__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/financials/{ticker}\n  method: get\n  operationId: get_financial_statements_route_api_v1_financials__ticker__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dividends/{ticker}\n\
  \  method: get\n  operationId: get_dividend_history_route_api_v1_dividends__ticker__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/quantustik-com/agentic-access/quantustik-com-agentic-access.yml
summary_line: 18 operations
tags:
- Company
- Market Data
- S And P 500
- Finance
---
