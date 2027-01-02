---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 25
api_specs:
- filename: dmarket-account-api-openapi.yml
  format: yaml
  label: DMarket Account API
  slug: dmarket-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dmarket/openapi/dmarket-account-api-openapi.yml
- filename: dmarket-aggregator-api-openapi.yml
  format: yaml
  label: DMarket Aggregator API
  slug: dmarket-aggregator-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dmarket/openapi/dmarket-aggregator-api-openapi.yml
- filename: dmarket-buy-items-api-openapi.yml
  format: yaml
  label: DMarket Buy items API
  slug: dmarket-buy-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dmarket/openapi/dmarket-buy-items-api-openapi.yml
- filename: dmarket-inventory-items-api-openapi.yml
  format: yaml
  label: DMarket Inventory/items API
  slug: dmarket-inventory-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dmarket/openapi/dmarket-inventory-items-api-openapi.yml
- filename: dmarket-sell-items-api-openapi.yml
  format: yaml
  label: DMarket Sell Items API
  slug: dmarket-sell-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dmarket/openapi/dmarket-sell-items-api-openapi.yml
- filename: dmarket-sold-user-items-api-openapi.yml
  format: yaml
  label: DMarket Sold user items API
  slug: dmarket-sold-user-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dmarket/openapi/dmarket-sold-user-items-api-openapi.yml
consequence_counts:
  physical: 5
  read: 25
  write: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: DMarket Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /exchange/v1/offers-buy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /exchange/v1/withdraw-assets
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /exchange/v1/withdraw-assets
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /marketplace-api/v1/deposit-assets
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /marketplace-api/v1/deposit-assets
operation_count: 43
overview: 'DMarket exposes 43 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 25 read, 13 write, and 5 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: DMarket
provider_slug: dmarket
slug: dmarket-agentic-access
source_filename: dmarket-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/dmarket-account-api-openapi.yml, openapi/dmarket-aggregator-api-openapi.yml,\n  openapi/dmarket-buy-items-api-openapi.yml, openapi/dmarket-inventory-items-api-openapi.yml,\n  openapi/dmarket-sell-items-api-openapi.yml, openapi/dmarket-sold-user-items-api-openapi.yml,\n  openapi/dmarket-trading-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 43\n  by_action_class:\n    connected: 25\n    acting: 18\n  by_consequence:\n    read: 25\n    write: 13\n    physical: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /account/v1/user\n  method: get\n  operationId: getUserByTokenHandler\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/v1/balance\n  method: get\n  operationId: getUserBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trade-aggregator/v1/last-sales\n  method: get\n  operationId: Aggregator_GetLastSales\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace-api/v1/targets-by-title/{game_id}/{title}\n  method: get\n  operationId: MarketAPI_GetTargetsByTitle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace-api/v1/aggregated-prices\n  method: post\n  operationId: MarketAPI_ListAggregatedPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace-api/v2/user/targets\n  method: get\n  operationId: GetUserTargetsV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace-api/v1/user-targets/closed\n  method: get\n  operationId: GetUserClosedTargets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace-api/v1/user-targets/create\n  method: post\n  operationId: CreateTargets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace-api/v1/user-targets/delete\n  method: post\n  operationId: DeleteTargets\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace-api/v2/offers\n  method: get\n  operationId: GetMarketplaceOffersV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/v1/offers-buy\n  method: patch\n  operationId: buyOffers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace-api/v2/user/inventory\n  method: get\n  operationId: GetUserInventoryV2\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace-api/v1/user-inventory/sync\n  method: post\n  operationId: UserInventorySync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exchange/v1/withdraw-assets\n  method: post\n  operationId: withdrawAssetsHandler\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exchange/v1/customized-fees\n  method: get\n  operationId: getCustomizedItems\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace-api/v1/deposit-assets\n  method: post\n  operationId: DepositAssets\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace-api/v1/deposit-status/{DepositID}\n  method: get\n  operationId: GetDepositStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace-api/v2/user/offers\n  method: get\n  operationId: GetUserOffersV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /marketplace-api/v2/offers:batchCreate\n  method: post\n  operationId: postMarketplaceApiV2Offers:batchCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace-api/v2/offers:batchUpdate\n  method: post\n  operationId: postMarketplaceApiV2Offers:batchUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace-api/v2/offers:batchDelete\n  method: post\n  operationId: postMarketplaceApiV2Offers:batchDelete\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace-api/v1/user-offers/closed\n  method: get\n  operationId: GetUserClosedOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/v1/user\n  method: get\n  operationId: getUserByTokenHandler\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/v1/balance\n  method: get\n  operationId: getUserBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace-api/v1/deposit-assets\n  method: post\n  operationId: DepositAssets\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace-api/v1/deposit-status/{DepositID}\n  method: get\n  operationId: GetDepositStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace-api/v1/user-inventory\n  method: get\n  operationId: GetUserInventory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace-api/v1/user-inventory/sync\n  method: post\n  operationId: UserInventorySync\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace-api/v1/user-offers\n  method: get\n  operationId: GetUserOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace-api/v1/user-offers/create\n  method: post\n  operationId: CreateOffers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace-api/v1/user-offers/edit\n  method: post\n  operationId: EditOffers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace-api/v1/user-offers/closed\n  method: get\n  operationId: GetUserClosedOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/v1/offers-by-title\n  method: get\n  operationId: GetOffersByTitle\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /price-aggregator/v1/aggregated-prices\n  method: get\n  operationId: GetAggregatedPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace-api/v1/user-targets\n  method: get\n  operationId: GetUserTargets\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace-api/v1/user-targets/closed\n  method: get\n  operationId: GetUserClosedTargets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace-api/v1/user-targets/create\n  method: post\n  operationId: CreateTargets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace-api/v1/user-targets/delete\n  method: post\n  operationId: DeleteTargets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exchange/v1/market/items\n  method: get\n  operationId: getMarketItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/v1/offers\n  method: delete\n  operationId: deleteOffers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exchange/v1/offers-buy\n  method: patch\n  operationId: buyOffers\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /exchange/v1/withdraw-assets\n  method: post\n  operationId: withdrawAssetsHandler\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exchange/v1/user/items\n  method: get\n  operationId: getUserItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/dmarket/agentic-access/dmarket-agentic-access.yml
summary_line: 43 operations · 18 acting
tags:
- Company
- Cryptocurrency
- Gaming
- Marketplace
- Trading
- Skins
- In-Game Items
- Blockchain
---
