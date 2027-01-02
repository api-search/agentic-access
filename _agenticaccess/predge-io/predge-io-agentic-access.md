---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 26
api_specs:
- filename: predge-io-polymarket-api-openapi.yml
  format: yaml
  label: Predge Polymarket API
  slug: predge-io-polymarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predge-io/openapi/predge-io-polymarket-api-openapi.yml
- filename: predge-io-prediction-markets-api-openapi.yml
  format: yaml
  label: Predge Prediction Markets API
  slug: predge-io-prediction-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predge-io/openapi/predge-io-prediction-markets-api-openapi.yml
- filename: predge-io-settlement-risk-api-openapi.yml
  format: yaml
  label: Predge Settlement Risk API
  slug: predge-io-settlement-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predge-io/openapi/predge-io-settlement-risk-api-openapi.yml
- filename: predge-io-sports-api-openapi.yml
  format: yaml
  label: Predge Sports API
  slug: predge-io-sports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predge-io/openapi/predge-io-sports-api-openapi.yml
- filename: predge-io-verdict-api-openapi.yml
  format: yaml
  label: Predge Verdict API
  slug: predge-io-verdict-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/predge-io/openapi/predge-io-verdict-api-openapi.yml
consequence_counts:
  physical: 2
  read: 26
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Predge Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/verdicts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/verdicts/large
operation_count: 31
overview: 'Predge exposes 31 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read, 3 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Predge
provider_slug: predge-io
slug: predge-io-agentic-access
source_filename: predge-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/predge-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 26\n    acting: 5\n  by_consequence:\n    read: 26\n    physical: 2\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/whales/latest\n  method: get\n  operationId: whales_latest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/whales/market/{conditionId}\n  method: get\n  operationId: whales_market_conditionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/wallets/leaderboard\n  method: get\n  operationId: wallets_leaderboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wallets/compare\n  method: get\n  operationId: wallets_compare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wallets/{address}\n  method: get\n  operationId: wallets_address\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/markets/movers\n  method: get\n  operationId: markets_movers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/consensus\n  method: get\n  operationId: signals_consensus\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/market/{conditionId}\n  method: get\n  operationId: signals_market_conditionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/daily\n  method: get\n  operationId: signals_daily\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/consensus/{category}\n  method: get\n  operationId: signals_consensus_category\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/daily/{category}\n  method: get\n  operationId: signals_daily_category\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wallets/{address}/history\n  method: get\n  operationId: wallets_address_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/markets/{conditionId}/edge\n  method: get\n  operationId: markets_conditionId_edge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/markets/{conditionId}/history\n  method: get\n  operationId: markets_conditionId_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/attest/{conditionId}\n  method: get\n  operationId: attest_conditionId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /v1/wallets/{address}/attest\n  method: get\n  operationId: wallets_address_attest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sports/attest/{league}/{eventId}\n  method: get\n  operationId: sports_attest_league_eventId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/settlement-risk/{market}/estimate\n  method: get\n  operationId: settlement-risk_market_estimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verdicts\n  method: post\n  operationId: verdicts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n\
  \      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verdicts/large\n  method: post\n  operationId: verdicts_large_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/bets/biggest\n  method: get\n  operationId: bets_biggest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calls\n  method: post\n  operationId: calls_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/calls/{id}/resolve\n  method: post\n  operationId: calls_id_resolve_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/track-record/{pubkey}\n  method: get\n  operationId: track-record_pubkey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/onchain/pm-activity/{wallet}\n  method: get\n  operationId: onchain_pm-activity_wallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/onchain/pm-flows\n  method: get\n  operationId: onchain_pm-flows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stakes\n  method: post\n  operationId: stakes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verdicts/report\n  method: get\n  operationId: verdicts_report\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verdicts/{id}\n  method: get\n  operationId: verdicts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /v1/settlement-risk/active\n  method: get\n  operationId: settlement_risk_active\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/settlement-risk/{market}\n  method: get\n  operationId: settlement_risk_market\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/predge-io/agentic-access/predge-io-agentic-access.yml
summary_line: 31 operations · 5 acting
tags:
- Company
- AI Agents
- Payments
- x402
- Prediction Markets
- Polymarket
- Attestation
- Disputes
- Blockchain
- MCP
---
