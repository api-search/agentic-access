---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 22
api_specs:
- filename: hobbycardindex-com-bulk-files-api-openapi.yml
  format: yaml
  label: Hobby Card Index bulk files API
  slug: hobbycardindex-com-bulk-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hobbycardindex-com/openapi/hobbycardindex-com-bulk-files-api-openapi.yml
- filename: hobbycardindex-com-catalog-api-openapi.yml
  format: yaml
  label: Hobby Card Index Catalog API
  slug: hobbycardindex-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hobbycardindex-com/openapi/hobbycardindex-com-catalog-api-openapi.yml
- filename: hobbycardindex-com-collection-api-openapi.yml
  format: yaml
  label: Hobby Card Index Collection API
  slug: hobbycardindex-com-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hobbycardindex-com/openapi/hobbycardindex-com-collection-api-openapi.yml
- filename: hobbycardindex-com-market-api-openapi.yml
  format: yaml
  label: Hobby Card Index Market API
  slug: hobbycardindex-com-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hobbycardindex-com/openapi/hobbycardindex-com-market-api-openapi.yml
- filename: hobbycardindex-com-mcp-api-openapi.yml
  format: yaml
  label: Hobby Card Index MCP API
  slug: hobbycardindex-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hobbycardindex-com/openapi/hobbycardindex-com-mcp-api-openapi.yml
- filename: hobbycardindex-com-prices-api-openapi.yml
  format: yaml
  label: Hobby Card Index Prices API
  slug: hobbycardindex-com-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hobbycardindex-com/openapi/hobbycardindex-com-prices-api-openapi.yml
- filename: hobbycardindex-com-sales-api-openapi.yml
  format: yaml
  label: Hobby Card Index Sales API
  slug: hobbycardindex-com-sales-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hobbycardindex-com/openapi/hobbycardindex-com-sales-api-openapi.yml
- filename: hobbycardindex-com-scan-api-openapi.yml
  format: yaml
  label: Hobby Card Index Scan API
  slug: hobbycardindex-com-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hobbycardindex-com/openapi/hobbycardindex-com-scan-api-openapi.yml
- filename: hobbycardindex-com-slabs-and-certs-api-openapi.yml
  format: yaml
  label: Hobby Card Index slabs and certs API
  slug: hobbycardindex-com-slabs-and-certs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hobbycardindex-com/openapi/hobbycardindex-com-slabs-and-certs-api-openapi.yml
- filename: hobbycardindex-com-usage-api-openapi.yml
  format: yaml
  label: Hobby Card Index Usage API
  slug: hobbycardindex-com-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hobbycardindex-com/openapi/hobbycardindex-com-usage-api-openapi.yml
- filename: hobbycardindex-com-watch-list-and-webhooks-api-openapi.yml
  format: yaml
  label: Hobby Card Index watch list and webhooks API
  slug: hobbycardindex-com-watch-list-and-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hobbycardindex-com/openapi/hobbycardindex-com-watch-list-and-webhooks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 22
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hobby Card Index Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/webhook/test
operation_count: 31
overview: 'Hobby Card Index exposes 31 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 8 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hobby Card Index
provider_slug: hobbycardindex-com
slug: hobbycardindex-com-agentic-access
source_filename: hobbycardindex-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/hobbycardindex-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 31\n  by_action_class:\n    connected: 22\n    acting: 9\n  by_consequence:\n    read: 22\n    write: 8\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prices/search\n  method: get\n  operationId: searchPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sets\n\
  \  method: get\n  operationId: listSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prices/{cardId}\n  method: get\n  operationId: getCardPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prices/{cardId}/sales\n  method: get\n  operationId: getCardSales\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prices/{cardId}/listings\n  method: get\n  operationId: getCardListings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prices/{cardId}/history\n  method: get\n  operationId: getCardPriceHistory\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/prices/{cardId}/population\n  method: get\n  operationId: getCardPopulation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/certs/{grader}/{certNumber}\n  method: get\n  operationId: lookupCert\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/scan\n  method: post\n  operationId: scanCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/scan/{scanId}/feedback\n  method: post\n  operationId: scanFeedback\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/collection\n  method: get\n  operationId: getCollection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/export/csv\n  method: get\n  operationId: exportCollectionCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/market/movers\n  method: get\n  operationId: getMarketMovers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/market/categories\n  method: get\n  operationId:\
  \ getCategoryStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/market/indexes\n  method: get\n  operationId: listMarketIndexes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/market/indexes/{id}\n  method: get\n  operationId: getMarketIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/market/indexes/{id}/history\n  method: get\n  operationId: getMarketIndexHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/market/summary\n  method: get\n  operationId: getMarketSummary\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bulk/prices\n  method: get\n  operationId: getBulkManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bulk/prices/{category}\n  method: get\n  operationId: downloadBulkPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhook\n  method: get\n  operationId: getWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhook\n  method: put\n  operationId: setWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhook\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhook/test\n  method: post\n  operationId: testWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/watchlist\n  method: get\n  operationId: getWatchlist\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/watchlist\n  method: post\n  operationId: addToWatchlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/watchlist\n  method: delete\n  operationId: removeFromWatchlistDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/watchlist/remove\n  method: post\n  operationId: removeFromWatchlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/watchlist/prices\n  method: get\n  operationId: downloadWatchlistPrices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/hobbycardindex-com/agentic-access/hobbycardindex-com-agentic-access.yml
summary_line: 31 operations · 9 acting
tags:
- Cards
- Pricing
- Sports
- Collectibles
- Trading
---
