---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 14
api_specs:
- filename: one-inch-balance-api-openapi.yml
  format: yaml
  label: 1inch Balance API
  slug: one-inch-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-balance-api-openapi.yml
- filename: one-inch-orderbook-api-openapi.yml
  format: yaml
  label: 1inch Orderbook API
  slug: one-inch-orderbook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-orderbook-api-openapi.yml
- filename: one-inch-portfolio-api-openapi.yml
  format: yaml
  label: 1inch Portfolio API
  slug: one-inch-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-portfolio-api-openapi.yml
- filename: one-inch-spotprice-api-openapi.yml
  format: yaml
  label: 1inch SpotPrice API
  slug: one-inch-spotprice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-spotprice-api-openapi.yml
- filename: one-inch-swap-api-openapi.yml
  format: yaml
  label: 1inch Swap API
  slug: one-inch-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-swap-api-openapi.yml
- filename: one-inch-token-api-openapi.yml
  format: yaml
  label: 1inch Token API
  slug: one-inch-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-token-api-openapi.yml
- filename: one-inch-gas-price-api-openapi.yml
  format: yaml
  label: 1inch Gas Price API
  slug: one-inch-gas-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-gas-price-api-openapi.yml
- filename: one-inch-approve-api-openapi.yml
  format: yaml
  label: 1inch Approve API
  slug: one-inch-approve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-approve-api-openapi.yml
- filename: one-inch-info-api-openapi.yml
  format: yaml
  label: 1inch Info API
  slug: one-inch-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-info-api-openapi.yml
- filename: one-inch-limit-order-v3-api-openapi.yml
  format: yaml
  label: 1inch Limit Order V3 API
  slug: one-inch-limit-order-v3-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-limit-order-v3-api-openapi.yml
- filename: one-inch-tokens-api-openapi.yml
  format: yaml
  label: 1inch Tokens API
  slug: one-inch-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/one-inch/openapi/one-inch-tokens-api-openapi.yml
consequence_counts:
  physical: 1
  read: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: 1inch Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orderbook/v4.0/{chain}/order
operation_count: 15
overview: '1inch exposes 15 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: 1inch
provider_slug: one-inch
slug: one-inch-agentic-access
source_filename: one-inch-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/one-inch-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 14\n    acting: 1\n  by_consequence:\n    read: 14\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /swap/v6.0/{chain}/healthcheck\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /swap/v6.0/{chain}/quote\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /swap/v6.0/{chain}/swap\n  method: get\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /swap/v6.0/{chain}/approve/spender\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /swap/v6.0/{chain}/approve/transaction\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /swap/v6.0/{chain}/approve/allowance\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /swap/v6.0/{chain}/liquidity-sources\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /swap/v6.0/{chain}/tokens\n  method: get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orderbook/v4.0/{chain}/order\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orderbook/v4.0/{chain}/orders\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balance/v1.2/{chain}/balances/{walletAddress}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price/v1.1/{chain}\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /token/v1.2/{chain}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolio/portfolio/v4/general/current_value\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gas-price/v1.5/{chain}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/one-inch/agentic-access/one-inch-agentic-access.yml
summary_line: 15 operations · 1 acting
tags:
- Web3
- DeFi
- Decentralized Exchange
- Aggregator
- Swap
- Multi-Chain
- Limit Orders
- Fusion
- Cross-Chain
---
