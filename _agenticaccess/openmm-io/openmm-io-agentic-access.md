---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 11
api_specs:
- filename: openmm-io-account-api-openapi.yml
  format: yaml
  label: OpenMM Account API
  slug: openmm-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmm-io/openapi/openmm-io-account-api-openapi.yml
- filename: openmm-io-cardano-api-openapi.yml
  format: yaml
  label: OpenMM Cardano API
  slug: openmm-io-cardano-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmm-io/openapi/openmm-io-cardano-api-openapi.yml
- filename: openmm-io-health-api-openapi.yml
  format: yaml
  label: OpenMM Health API
  slug: openmm-io-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmm-io/openapi/openmm-io-health-api-openapi.yml
- filename: openmm-io-market-data-api-openapi.yml
  format: yaml
  label: OpenMM Market Data API
  slug: openmm-io-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmm-io/openapi/openmm-io-market-data-api-openapi.yml
- filename: openmm-io-orders-api-openapi.yml
  format: yaml
  label: OpenMM Orders API
  slug: openmm-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmm-io/openapi/openmm-io-orders-api-openapi.yml
- filename: openmm-io-price-api-openapi.yml
  format: yaml
  label: OpenMM Price API
  slug: openmm-io-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmm-io/openapi/openmm-io-price-api-openapi.yml
- filename: openmm-io-strategy-api-openapi.yml
  format: yaml
  label: OpenMM Strategy API
  slug: openmm-io-strategy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/openmm-io/openapi/openmm-io-strategy-api-openapi.yml
consequence_counts:
  physical: 3
  read: 11
  safety-critical: 1
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: OpenMM Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /strategy/grid
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /orders/{id}
operation_count: 16
overview: 'OpenMM exposes 16 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 1 write, 3 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OpenMM
provider_slug: openmm-io
slug: openmm-io-agentic-access
source_filename: openmm-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/openmm-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 11\n    acting: 5\n  by_consequence:\n    read: 11\n    physical: 3\n    write: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ticker\n  method: get\n  operationId: getTicker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orderbook\n\
  \  method: get\n  operationId: getOrderbook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trades\n  method: get\n  operationId: getTrades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders\n  method: get\n  operationId: listOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders\n  method: post\n  operationId: createOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders\n  method: delete\n  operationId: cancelAllOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{id}\n  method: get\n  operationId: getOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{id}\n  method: delete\n  operationId: cancelOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /strategy/grid\n  method: post\n  operationId: startGridStrategy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /strategy/grid\n  method: delete\n  operationId: stopGridStrategy\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /strategy/grid/status\n  method: get\n  operationId:\
  \ getGridStrategyStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cardano/price/{symbol}\n  method: get\n  operationId: getCardanoPrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cardano/pools/{symbol}\n  method: get\n  operationId: getCardanoPools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price/compare\n  method: get\n  operationId: comparePrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/openmm-io/agentic-access/openmm-io-agentic-access.yml
summary_line: 16 operations · 5 acting · 1 human-in-the-loop
tags:
- Company
- Cryptocurrency
- Market Making
- Trading
- MCP
- Agent Skills
- Open Source
- Cardano
- x402
---
