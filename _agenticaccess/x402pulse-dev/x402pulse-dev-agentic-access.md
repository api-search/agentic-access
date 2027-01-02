---
acting_count: 0
action_class_counts:
  connected: 55
api_specs:
- filename: x402pulse-dev-attention-api-openapi.yml
  format: yaml
  label: x402Pulse Attention API
  slug: x402pulse-dev-attention-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402pulse-dev/openapi/x402pulse-dev-attention-api-openapi.yml
- filename: x402pulse-dev-health-api-openapi.yml
  format: yaml
  label: x402Pulse Health API
  slug: x402pulse-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402pulse-dev/openapi/x402pulse-dev-health-api-openapi.yml
- filename: x402pulse-dev-oil-api-openapi.yml
  format: yaml
  label: x402Pulse Oil API
  slug: x402pulse-dev-oil-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402pulse-dev/openapi/x402pulse-dev-oil-api-openapi.yml
- filename: x402pulse-dev-politics-money-api-openapi.yml
  format: yaml
  label: x402Pulse Politics & money API
  slug: x402pulse-dev-politics-money-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402pulse-dev/openapi/x402pulse-dev-politics-money-api-openapi.yml
- filename: x402pulse-dev-prediction-markets-api-openapi.yml
  format: yaml
  label: x402Pulse Prediction markets API
  slug: x402pulse-dev-prediction-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402pulse-dev/openapi/x402pulse-dev-prediction-markets-api-openapi.yml
- filename: x402pulse-dev-pro-api-openapi.yml
  format: yaml
  label: x402Pulse Pro API
  slug: x402pulse-dev-pro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402pulse-dev/openapi/x402pulse-dev-pro-api-openapi.yml
- filename: x402pulse-dev-travel-api-openapi.yml
  format: yaml
  label: x402Pulse Travel API
  slug: x402pulse-dev-travel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402pulse-dev/openapi/x402pulse-dev-travel-api-openapi.yml
- filename: x402pulse-dev-wall-street-api-openapi.yml
  format: yaml
  label: x402Pulse Wall Street API
  slug: x402pulse-dev-wall-street-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/x402pulse-dev/openapi/x402pulse-dev-wall-street-api-openapi.yml
consequence_counts:
  read: 55
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: x402Pulse Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 55
overview: 'x402Pulse exposes 55 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 55 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: x402Pulse
provider_slug: x402pulse-dev
slug: x402pulse-dev-agentic-access
source_filename: x402pulse-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/x402pulse-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 55\n  by_action_class:\n    connected: 55\n  by_consequence:\n    read: 55\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/whales\n  method: get\n  operationId: get_whale_trades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wallet\n  method: get\n  operationId: get_wallet_scorecard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/top-traders\n  method: get\n  operationId: list_top_traders\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/smart-money\n  method: get\n  operationId: get_smart_money\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/skilled-whales\n  method: get\n  operationId: get_skilled_whale_trades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/disagreements\n  method: get\n  operationId: find_market_disagreements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health/drug-safety\n  method: get\n  operationId: get_drug_safety\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health/safety-signals\n  method: get\n  operationId: detect_drug_safety_signals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health/recalls\n  method: get\n  operationId: list_fda_recalls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health/drug-label\n  method: get\n  operationId: get_drug_label\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health/drug-approvals\n  method: get\n  operationId: list_drug_approvals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health/drug-shortages\n\
  \  method: get\n  operationId: list_drug_shortages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health/hospital\n  method: get\n  operationId: get_hospital_scorecard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/health/hospitals\n  method: get\n  operationId: rank_hospitals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/oil/prices\n  method: get\n  operationId: get_oil_prices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/oil/inventories\n  method: get\n  operationId: get_oil_inventories\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/oil/supply\n  method: get\n  operationId: get_oil_supply\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/oil/positioning\n  method: get\n  operationId: get_oil_positioning\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/oil/markets\n  method: get\n  operationId: list_oil_markets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/attention/trending\n  method: get\n  operationId: list_trending_topics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/attention/spikes\n\
  \  method: get\n  operationId: list_attention_spikes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/attention/topic\n  method: get\n  operationId: get_topic_attention\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/attention/markets\n  method: get\n  operationId: list_attention_markets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/travel/trip-check\n  method: get\n  operationId: check_trip_delay_risk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/travel/airport-status\n  method: get\n  operationId: get_airport_status\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/travel/airport-forecast\n  method: get\n  operationId: get_airport_forecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/travel/weather\n  method: get\n  operationId: get_weather_forecast\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/travel/disruptions\n  method: get\n  operationId: list_flight_disruptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/travel/advisory\n  method: get\n  operationId: get_travel_advisory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/travel/exchange-rates\n  method: get\n  operationId: get_exchange_rates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wallstreet/company-brief\n  method: get\n  operationId: get_company_brief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wallstreet/morning-brief\n  method: get\n  operationId: get_morning_brief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wallstreet/insider-trades\n  method: get\n  operationId: list_insider_trades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wallstreet/financials\n  method:\
  \ get\n  operationId: get_company_financials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wallstreet/events\n  method: get\n  operationId: list_company_events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wallstreet/yield-curve\n  method: get\n  operationId: get_yield_curve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wallstreet/daily-prices\n  method: get\n  operationId: get_daily_prices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wallstreet/off-exchange\n  method: get\n  operationId: get_off_exchange_volume\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wallstreet/top-shareholders\n  method: get\n  operationId: list_top_shareholders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wallstreet/fund-moves\n  method: get\n  operationId: list_fund_moves\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wallstreet/insider-feed\n  method: get\n  operationId: list_insider_feed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wallstreet/patents\n  method: get\n  operationId: get_company_patents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/wallstreet/executive-pay\n  method: get\n  operationId: get_executive_pay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wallstreet/app-ratings\n  method: get\n  operationId: get_app_ratings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/politics/congress-trades\n  method: get\n  operationId: list_congress_trades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/politics/contracts\n  method: get\n  operationId: list_government_contracts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/politics/member\n\
  \  method: get\n  operationId: get_congress_member\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/politics/congress-holdings\n  method: get\n  operationId: list_congress_holdings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/politics/lobbying\n  method: get\n  operationId: list_corporate_lobbying\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/politics/donations\n  method: get\n  operationId: list_pac_donations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/politics/revolving-door\n  method: get\n  operationId: list_revolving_door_lobbyists\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/politics/legislation\n  method: get\n  operationId: find_bills_and_trades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/politics/trump-trades\n  method: get\n  operationId: list_trump_trades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pro/pass\n  method: get\n  operationId: buy_pro_pass\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pro/status\n  method: get\n  operationId: get_pro_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n"
source_yaml_url: https://artifacts.apis.io/x402pulse-dev/agentic-access/x402pulse-dev-agentic-access.yml
summary_line: 55 operations
tags:
- Data API
- AI Agents
- Market Data
- Health Data
- Travel Data
- Pay-per-call
- Developer Tools
- Financial Data
---
