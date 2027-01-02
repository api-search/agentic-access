---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 8
api_specs:
- filename: rcqsignals-com-account-api-openapi.yml
  format: yaml
  label: RC Quantum Account API
  slug: rcqsignals-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rcqsignals-com/openapi/rcqsignals-com-account-api-openapi.yml
- filename: rcqsignals-com-btc-price-api-openapi.yml
  format: yaml
  label: RC Quantum Btc Price API
  slug: rcqsignals-com-btc-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rcqsignals-com/openapi/rcqsignals-com-btc-price-api-openapi.yml
- filename: rcqsignals-com-close-position-api-openapi.yml
  format: yaml
  label: RC Quantum Close Position API
  slug: rcqsignals-com-close-position-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rcqsignals-com/openapi/rcqsignals-com-close-position-api-openapi.yml
- filename: rcqsignals-com-config-api-openapi.yml
  format: yaml
  label: RC Quantum Config API
  slug: rcqsignals-com-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rcqsignals-com/openapi/rcqsignals-com-config-api-openapi.yml
- filename: rcqsignals-com-dashboard-api-openapi.yml
  format: yaml
  label: RC Quantum Dashboard API
  slug: rcqsignals-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rcqsignals-com/openapi/rcqsignals-com-dashboard-api-openapi.yml
- filename: rcqsignals-com-engine-api-openapi.yml
  format: yaml
  label: RC Quantum Engine API
  slug: rcqsignals-com-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rcqsignals-com/openapi/rcqsignals-com-engine-api-openapi.yml
- filename: rcqsignals-com-halt-api-openapi.yml
  format: yaml
  label: RC Quantum Halt API
  slug: rcqsignals-com-halt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rcqsignals-com/openapi/rcqsignals-com-halt-api-openapi.yml
- filename: rcqsignals-com-macro-api-openapi.yml
  format: yaml
  label: RC Quantum Macro API
  slug: rcqsignals-com-macro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rcqsignals-com/openapi/rcqsignals-com-macro-api-openapi.yml
- filename: rcqsignals-com-rc-quantum-engine-dashboard-api-openapi.yml
  format: yaml
  label: RC Quantum RC Quantum Engine Dashboard API
  slug: rcqsignals-com-rc-quantum-engine-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rcqsignals-com/openapi/rcqsignals-com-rc-quantum-engine-dashboard-api-openapi.yml
- filename: rcqsignals-com-reset-halt-api-openapi.yml
  format: yaml
  label: RC Quantum Reset Halt API
  slug: rcqsignals-com-reset-halt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rcqsignals-com/openapi/rcqsignals-com-reset-halt-api-openapi.yml
- filename: rcqsignals-com-signal-api-openapi.yml
  format: yaml
  label: RC Quantum Signal API
  slug: rcqsignals-com-signal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rcqsignals-com/openapi/rcqsignals-com-signal-api-openapi.yml
- filename: rcqsignals-com-trades-api-openapi.yml
  format: yaml
  label: RC Quantum Trades API
  slug: rcqsignals-com-trades-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rcqsignals-com/openapi/rcqsignals-com-trades-api-openapi.yml
consequence_counts:
  read: 8
  safety-critical: 3
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: RC Quantum Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/engine/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/halt
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/reset_halt
operation_count: 19
overview: 'RC Quantum exposes 19 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 8 write, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: RC Quantum
provider_slug: rcqsignals-com
slug: rcqsignals-com-agentic-access
source_filename: rcqsignals-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/rcqsignals-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    acting: 11\n    connected: 8\n  by_consequence:\n    write: 8\n    safety-critical: 3\n    read: 8\n  human_in_the_loop_required: 3\noperations:\n- path: /api/engine/start\n  method: post\n  operationId: start_engine_api_engine_start_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/engine/stop\n  method: post\n  operationId: stop_engine_api_engine_stop_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/engine/status\n  method: get\n  operationId: engine_status_api_engine_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/signal\n  method: post\n  operationId: receive_signal_api_signal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/signal/openclaw\n  method: post\n  operationId: receive_openclaw_signal_api_signal_openclaw_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/trades\n  method: get\n  operationId: get_trades_api_trades_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/trades/stats\n  method: get\n  operationId: get_trade_stats_api_trades_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/halt\n  method: post\n  operationId: emergency_halt_api_halt_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n\
  \      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/macro\n  method: post\n  operationId: set_macro_api_macro_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reset_halt\n  method: post\n  operationId: reset_halt_api_reset_halt_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/config\n  method: get\n  operationId: get_config_api_config_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/config/risk\n  method: post\n  operationId: set_risk_config_api_config_risk_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/config/binance\n  method: post\n  operationId: save_binance_config_api_config_binance_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/config/binance/test\n  method: post\n  operationId: test_binance_connection_api_config_binance_test_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/account/live\n  method: get\n  operationId: get_live_account_api_account_live_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/close_position\n  method: post\n  operationId: close_position_api_close_position_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/btc-price\n  method: get\n  operationId: btc_price_api_btc_price_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard\n  method: get\n  operationId: dashboard_page_dashboard_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/rcqsignals-com/agentic-access/rcqsignals-com-agentic-access.yml
summary_line: 19 operations · 11 acting · 3 human-in-the-loop
tags:
- Bitcoin
- Trading
- Quantitative Finance
- Signals
- Automation
---
