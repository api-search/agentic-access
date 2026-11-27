---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 5
api_specs:
- filename: mangrovetraders-com-auth-api-openapi.yml
  format: yaml
  label: MangroveTrader Auth API
  slug: mangrovetraders-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mangrovetraders-com/openapi/mangrovetraders-com-auth-api-openapi.yml
- filename: mangrovetraders-com-discovery-api-openapi.yml
  format: yaml
  label: MangroveTrader Discovery API
  slug: mangrovetraders-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mangrovetraders-com/openapi/mangrovetraders-com-discovery-api-openapi.yml
- filename: mangrovetraders-com-leaderboard-api-openapi.yml
  format: yaml
  label: MangroveTrader Leaderboard API
  slug: mangrovetraders-com-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mangrovetraders-com/openapi/mangrovetraders-com-leaderboard-api-openapi.yml
- filename: mangrovetraders-com-trader-api-openapi.yml
  format: yaml
  label: MangroveTrader Trader API
  slug: mangrovetraders-com-trader-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mangrovetraders-com/openapi/mangrovetraders-com-trader-api-openapi.yml
- filename: mangrovetraders-com-x402-api-openapi.yml
  format: yaml
  label: MangroveTrader X402 API
  slug: mangrovetraders-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mangrovetraders-com/openapi/mangrovetraders-com-x402-api-openapi.yml
consequence_counts:
  physical: 3
  read: 5
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MangroveTrader Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/trader/last_trade
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/trader/trade_history
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/x402/trade_history
operation_count: 11
overview: 'MangroveTrader exposes 11 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 3 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MangroveTrader
provider_slug: mangrovetraders-com
slug: mangrovetraders-com-agentic-access
source_filename: mangrovetraders-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/mangrovetraders-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 5\n    acting: 6\n  by_consequence:\n    read: 5\n    write: 3\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/docs/tools\n  method: get\n  operationId: tool_catalog_api_v1_docs_tools_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/leaderboard\n  method: get\n  operationId: rest_leaderboard_free_api_v1_leaderboard_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/trader/my_stats\n  method: post\n  operationId: rest_my_stats_api_v1_trader_my_stats_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/trader/performance_report\n  method: post\n  operationId: rest_performance_report_api_v1_trader_performance_report_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/trader/last_trade\n  method: post\n  operationId: rest_last_trade_api_v1_trader_last_trade_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/trader/trade_history\n  method: post\n  operationId: rest_own_trade_history_api_v1_trader_trade_history_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/leaderboard\n  method: post\n  operationId: rest_leaderboard_api_x402_leaderboard_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/search\n  method: post\n  operationId: rest_search_trader_api_x402_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/trade_history\n  method: post\n  operationId: rest_trade_history_api_x402_trade_history_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/twitter/login\n  method: get\n  operationId: twitter_login_api_v1_auth_twitter_login_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mangrovetraders-com/agentic-access/mangrovetraders-com-agentic-access.yml
summary_line: 11 operations · 6 acting
tags:
- Finance
- Trading
- Social
- Decentralized
- Cryptocurrency
---
