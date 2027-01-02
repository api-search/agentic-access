---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 27
api_specs:
- filename: flipzi-io-cards-api-openapi.yml
  format: yaml
  label: Flipzi Cards API
  slug: flipzi-io-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipzi-io/openapi/flipzi-io-cards-api-openapi.yml
- filename: flipzi-io-catalog-api-openapi.yml
  format: yaml
  label: Flipzi Catalog API
  slug: flipzi-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipzi-io/openapi/flipzi-io-catalog-api-openapi.yml
- filename: flipzi-io-market-api-openapi.yml
  format: yaml
  label: Flipzi Market API
  slug: flipzi-io-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipzi-io/openapi/flipzi-io-market-api-openapi.yml
- filename: flipzi-io-meta-api-openapi.yml
  format: yaml
  label: Flipzi Meta API
  slug: flipzi-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipzi-io/openapi/flipzi-io-meta-api-openapi.yml
- filename: flipzi-io-scanning-api-openapi.yml
  format: yaml
  label: Flipzi Scanning API
  slug: flipzi-io-scanning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flipzi-io/openapi/flipzi-io-scanning-api-openapi.yml
consequence_counts:
  read: 27
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Flipzi Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 31
overview: 'Flipzi exposes 31 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 27 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Flipzi
provider_slug: flipzi-io
slug: flipzi-io-agentic-access
source_filename: flipzi-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/flipzi-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 27\n    acting: 4\n  by_consequence:\n    read: 27\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/meta/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meta/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/games\n  method: get\n  operationId:\
  \ listGames\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/sets\n  method: get\n  operationId: listSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/sets/{set_id}/cards\n  method: get\n  operationId: listSetCards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cards/search\n  method: get\n  operationId: searchCards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cards/updates\n  method: get\n  operationId: getCardUpdates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /v1/cards/lookup\n  method: get\n  operationId: lookupCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market/movers\n  method: get\n  operationId: getMarketMovers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sealed\n  method: get\n  operationId: searchSealed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sealed/{sealed_id}\n  method: get\n  operationId: getSealedProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sealed/comparisons\n  method: get\n  operationId: getSealedComparisons\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sealed/comparisons/{slug}\n  method: get\n  operationId: getSealedComparison\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sealed/{sealed_id}/cardmarket\n  method: get\n  operationId: getSealedCardmarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cards/{card_id}\n  method: get\n  operationId: getCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cards/{card_id}/price\n  method: get\n  operationId: getCardPrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/cards/{card_id}/sold\n  method: get\n  operationId: getCardSold\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cards/{card_id}/marketplaces\n  method: get\n  operationId: getCardMarketplaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cards/{card_id}/sales\n  method: get\n  operationId: getCardSales\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cards/{card_id}/printings\n  method: get\n  operationId: getCardPrintings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cards/{card_id}/history\n  method:\
  \ get\n  operationId: getCardHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cards/{card_id}/analytics\n  method: get\n  operationId: getCardAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cards/{card_id}/cardmarket\n  method: get\n  operationId: getCardCardmarketConditions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cards/{card_id}/cardmarket/history\n  method: get\n  operationId: getCardCardmarketHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cards/{card_id}/auction-sales\n  method: get\n  operationId: getCardAuctionSales\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cards/bulk\n  method: post\n  operationId: bulkCardPrices\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cards/bulk/analytics\n  method: post\n  operationId: bulkCardAnalytics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cards/bulk/cardmarket\n  method: post\n  operationId: bulkCardmarketConditions\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/catalog/sets/{set_id}/analytics\n  method: get\n  operationId: getSetAnalytics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/recognize\n  method: post\n  operationId: recognizeCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/meta/index\n  method: get\n  operationId: getScanIndexMeta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n"
source_yaml_url: https://artifacts.apis.io/flipzi-io/agentic-access/flipzi-io-agentic-access.yml
summary_line: 31 operations · 4 acting
tags:
- Company
- Trading Cards
- Market Data
- Pricing
---
