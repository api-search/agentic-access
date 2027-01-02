---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 19
api_specs:
- filename: apiskins-com-buy-orders-api-openapi.yml
  format: yaml
  label: API Skins Buy orders API
  slug: apiskins-com-buy-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiskins-com/openapi/apiskins-com-buy-orders-api-openapi.yml
- filename: apiskins-com-items-api-openapi.yml
  format: yaml
  label: API Skins Items API
  slug: apiskins-com-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiskins-com/openapi/apiskins-com-items-api-openapi.yml
- filename: apiskins-com-offers-api-openapi.yml
  format: yaml
  label: API Skins Offers API
  slug: apiskins-com-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiskins-com/openapi/apiskins-com-offers-api-openapi.yml
- filename: apiskins-com-robot-for-dmarket-api-openapi.yml
  format: yaml
  label: API Skins Robot for DMarket API
  slug: apiskins-com-robot-for-dmarket-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiskins-com/openapi/apiskins-com-robot-for-dmarket-api-openapi.yml
- filename: apiskins-com-robot-for-market-csgo-com-api-openapi.yml
  format: yaml
  label: API Skins Robot for market.csgo.com API
  slug: apiskins-com-robot-for-market-csgo-com-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiskins-com/openapi/apiskins-com-robot-for-market-csgo-com-api-openapi.yml
- filename: apiskins-com-sales-history-api-openapi.yml
  format: yaml
  label: API Skins Sales history API
  slug: apiskins-com-sales-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiskins-com/openapi/apiskins-com-sales-history-api-openapi.yml
- filename: apiskins-com-steam-inventory-api-openapi.yml
  format: yaml
  label: API Skins Steam inventory API
  slug: apiskins-com-steam-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apiskins-com/openapi/apiskins-com-steam-inventory-api-openapi.yml
consequence_counts:
  physical: 4
  read: 19
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: API Skins Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/robots/dmarket/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/robots/dmarket/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/robots/market-csgo/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/robots/market-csgo/orders
operation_count: 27
overview: 'API Skins exposes 27 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 4 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: API Skins
provider_slug: apiskins-com
slug: apiskins-com-agentic-access
source_filename: apiskins-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/apiskins-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    connected: 19\n    acting: 8\n  by_consequence:\n    read: 19\n    write: 4\n    physical: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/offers\n  method: get\n  operationId: getOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/offers/{market_hash_name}\n  method: get\n  operationId: getOffer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orders\n\
  \  method: get\n  operationId: getOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orders/{market_hash_name}\n  method: get\n  operationId: getOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sales/summary\n  method: get\n  operationId: getSalesSummaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sales/summary/{market_hash_name}\n  method: get\n  operationId: getSalesSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/items\n  method: get\n  operationId: getItems\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/items/{market_hash_name}\n  method: get\n  operationId: getItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inventory/steam-id\n  method: get\n  operationId: getInventorySteamId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inventory/trade-url\n  method: get\n  operationId: getInventoryTradeUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/dmarket\n  method: get\n  operationId: dmarketGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/dmarket/accounts/{account_id}/inventory\n\
  \  method: get\n  operationId: dmarketInventory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/dmarket/offers\n  method: get\n  operationId: dmarketOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/dmarket/offers\n  method: post\n  operationId: dmarketSetOffer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/dmarket/offers\n  method: delete\n  operationId: dmarketDeleteOffer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/dmarket/orders\n  method: get\n  operationId: dmarketOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/dmarket/orders\n  method: post\n  operationId: dmarketSetOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/dmarket/orders\n  method: delete\n  operationId: dmarketDeleteOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/dmarket/monitor\n  method: get\n  operationId: dmarketMonitor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/market-csgo\n  method: get\n  operationId: marketCsgoGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/market-csgo/accounts/{account_id}/inventory\n  method: get\n  operationId: marketCsgoInventory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/market-csgo/offers\n  method: get\n  operationId: marketCsgoOffers\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/market-csgo/offers\n  method: post\n  operationId: marketCsgoSetOffer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/market-csgo/offers\n  method: delete\n  operationId: marketCsgoDeleteOffer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/market-csgo/orders\n  method: get\n  operationId: marketCsgoOrders\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/robots/market-csgo/orders\n  method: post\n  operationId: marketCsgoSetOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/robots/market-csgo/orders\n  method: delete\n  operationId: marketCsgoDeleteOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/apiskins-com/agentic-access/apiskins-com-agentic-access.yml
summary_line: 27 operations · 8 acting
tags:
- Company
- CS2
- Skin Trading
- Price Comparison
---
