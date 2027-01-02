---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 20
api_specs:
- filename: pipwire-io-accounts-api-openapi.yml
  format: yaml
  label: Pipwire Accounts API
  slug: pipwire-io-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipwire-io/openapi/pipwire-io-accounts-api-openapi.yml
- filename: pipwire-io-health-api-openapi.yml
  format: yaml
  label: Pipwire Health API
  slug: pipwire-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipwire-io/openapi/pipwire-io-health-api-openapi.yml
- filename: pipwire-io-market-api-openapi.yml
  format: yaml
  label: Pipwire Market API
  slug: pipwire-io-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipwire-io/openapi/pipwire-io-market-api-openapi.yml
- filename: pipwire-io-status-api-openapi.yml
  format: yaml
  label: Pipwire Status API
  slug: pipwire-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipwire-io/openapi/pipwire-io-status-api-openapi.yml
- filename: pipwire-io-trading-api-openapi.yml
  format: yaml
  label: Pipwire Trading API
  slug: pipwire-io-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipwire-io/openapi/pipwire-io-trading-api-openapi.yml
- filename: pipwire-io-usage-api-openapi.yml
  format: yaml
  label: Pipwire Usage API
  slug: pipwire-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pipwire-io/openapi/pipwire-io-usage-api-openapi.yml
consequence_counts:
  physical: 3
  read: 20
  safety-critical: 2
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Pipwire Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/accounts/{account_id}/trading/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/trading/stop
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/accounts/{account_id}/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /v1/accounts/{account_id}/orders/{order_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/accounts/{account_id}/orders/{order_id}
operation_count: 35
overview: 'Pipwire exposes 35 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read, 10 write, 3 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pipwire
provider_slug: pipwire-io
slug: pipwire-io-agentic-access
source_filename: pipwire-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/pipwire-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    connected: 20\n    acting: 15\n  by_consequence:\n    read: 20\n    write: 10\n    safety-critical: 2\n    physical: 3\n  human_in_the_loop_required: 2\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  operationId: status_v1_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/usage\n  method: get\n  operationId: usage_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts\n  method: get\n  operationId: list_accounts_v1_accounts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts\n  method: post\n  operationId: connect_account_v1_accounts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/uptime\n  method: get\n  operationId: all_uptime_v1_accounts_uptime_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{account_id}\n  method: get\n  operationId: get_account_v1_accounts__account_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{account_id}\n  method: patch\n  operationId: change_account_v1_accounts__account_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{account_id}\n  method: delete\n  operationId: delete_account_v1_accounts__account_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{account_id}/restart\n  method: post\n  operationId: restart_v1_accounts__account_id__restart_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{account_id}/pause\n  method: post\n  operationId: pause_v1_accounts__account_id__pause_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{account_id}/resume\n  method: post\n  operationId: resume_v1_accounts__account_id__resume_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{account_id}/uptime\n  method: get\n  operationId: uptime_v1_accounts__account_id__uptime_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{account_id}/events\n  method: get\n  operationId: events_v1_accounts__account_id__events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trading\n  method: get\n  operationId: trading_state_v1_trading_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/trading/stop\n  method: post\n  operationId: stop_workspace_v1_trading_stop_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/trading/start\n  method: post\n  operationId: start_workspace_v1_trading_start_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{account_id}/trading/stop\n  method: post\n  operationId: stop_account_v1_accounts__account_id__trading_stop_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/accounts/{account_id}/trading/start\n  method: post\n  operationId: start_account_v1_accounts__account_id__trading_start_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{account_id}/info\n  method: get\n  operationId: info_v1_accounts__account_id__info_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{account_id}/positions\n  method: get\n  operationId: positions_v1_accounts__account_id__positions_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{account_id}/positions/{position_id}\n  method: get\n  operationId: position_v1_accounts__account_id__positions__position_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{account_id}/positions/{position_id}\n  method: patch\n  operationId: modify_position_v1_accounts__account_id__positions__position_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{account_id}/positions/{position_id}\n  method: delete\n  operationId: close_position_v1_accounts__account_id__positions__position_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{account_id}/deals\n  method: get\n  operationId: deals_v1_accounts__account_id__deals_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{account_id}/orders/history\n  method: get\n  operationId: order_history_v1_accounts__account_id__orders_history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{account_id}/symbols\n  method: get\n  operationId: symbols_v1_accounts__account_id__symbols_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{account_id}/symbols/{symbol}\n  method: get\n  operationId: symbol_spec_v1_accounts__account_id__symbols__symbol__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{account_id}/price\n  method: get\n  operationId: price_v1_accounts__account_id__price_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{account_id}/candles\n  method: get\n  operationId: candles_v1_accounts__account_id__candles_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{account_id}/orders\n  method: post\n  operationId: place_order_v1_accounts__account_id__orders_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{account_id}/orders\n  method: get\n  operationId: open_orders_v1_accounts__account_id__orders_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{account_id}/orders/{order_id}\n  method: patch\n  operationId: modify_order_v1_accounts__account_id__orders__order_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{account_id}/orders/{order_id}\n  method: delete\n  operationId: cancel_order_v1_accounts__account_id__orders__order_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/accounts/{account_id}/margin\n  method: get\n  operationId: margin_v1_accounts__account_id__margin_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pipwire-io/agentic-access/pipwire-io-agentic-access.yml
summary_line: 35 operations · 15 acting · 2 human-in-the-loop
tags:
- Company
- Trading
- MetaTrader 5
- Foreign Exchange
- Brokerage
- MCP
- WebSocket
- Fintech
---
