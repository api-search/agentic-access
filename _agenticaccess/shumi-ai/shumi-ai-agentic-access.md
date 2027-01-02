---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 40
api_specs:
- filename: shumi-ai-account-api-openapi.yml
  format: yaml
  label: Shumi AI Account API
  slug: shumi-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-account-api-openapi.yml
- filename: shumi-ai-ask-api-openapi.yml
  format: yaml
  label: Shumi AI Ask API
  slug: shumi-ai-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-ask-api-openapi.yml
- filename: shumi-ai-categories-api-openapi.yml
  format: yaml
  label: Shumi AI Categories API
  slug: shumi-ai-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-categories-api-openapi.yml
- filename: shumi-ai-coins-api-openapi.yml
  format: yaml
  label: Shumi AI Coins API
  slug: shumi-ai-coins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-coins-api-openapi.yml
- filename: shumi-ai-market-api-openapi.yml
  format: yaml
  label: Shumi AI Market API
  slug: shumi-ai-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-market-api-openapi.yml
- filename: shumi-ai-rwa-api-openapi.yml
  format: yaml
  label: Shumi AI RWA API
  slug: shumi-ai-rwa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-rwa-api-openapi.yml
- filename: shumi-ai-sentiment-api-openapi.yml
  format: yaml
  label: Shumi AI Sentiment API
  slug: shumi-ai-sentiment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-sentiment-api-openapi.yml
- filename: shumi-ai-streaming-api-openapi.yml
  format: yaml
  label: Shumi AI Streaming API
  slug: shumi-ai-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-streaming-api-openapi.yml
- filename: shumi-ai-tracking-api-openapi.yml
  format: yaml
  label: Shumi AI Tracking API
  slug: shumi-ai-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-tracking-api-openapi.yml
- filename: shumi-ai-trade-decisions-api-openapi.yml
  format: yaml
  label: Shumi AI Trade decisions API
  slug: shumi-ai-trade-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-trade-decisions-api-openapi.yml
- filename: shumi-ai-unlocks-api-openapi.yml
  format: yaml
  label: Shumi AI Unlocks API
  slug: shumi-ai-unlocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/shumi-ai/openapi/shumi-ai-unlocks-api-openapi.yml
consequence_counts:
  read: 40
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Shumi AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 41
overview: 'Shumi AI exposes 41 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 40 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Shumi AI
provider_slug: shumi-ai
slug: shumi-ai-agentic-access
source_filename: shumi-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/shumi-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    acting: 1\n    connected: 40\n  by_consequence:\n    write: 1\n    read: 40\n  human_in_the_loop_required: 0\noperations:\n- path: /api/cli\n  method: post\n  operationId: ask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cli/signal/{symbol}\n  method: get\n  operationId: getSignal\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/resolve\n  method: get\n  operationId: resolve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/coin/lookup\n  method: get\n  operationId: coinLookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/coin/risk/{symbol}\n  method: get\n  operationId: getCoinRisk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/coin/sentiment/{symbol}\n  method: get\n  operationId: getCoinSentiment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/coin/historical/{symbol}\n\
  \  method: get\n  operationId: getCoinHistorical\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/coin/by-contract/{address}\n  method: get\n  operationId: getCoinByContract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/coin/by-id/{id}\n  method: get\n  operationId: getCoinById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/coin/by-name/{name}\n  method: get\n  operationId: getCoinByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/market/prices\n  method: get\n  operationId: getMarketPrices\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/market/global\n  method: get\n  operationId: getMarketGlobal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/market/crossing\n  method: get\n  operationId: getMarketCrossing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/market/health\n  method: get\n  operationId: getMarketHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/market/baselines\n  method: get\n  operationId: getMarketBaselines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/cli/category/list\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/category/info/{name}\n  method: get\n  operationId: getCategory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/category/coins/{name}\n  method: get\n  operationId: getCategoryCoins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/category/sentiment/{name}\n  method: get\n  operationId: getCategorySentiment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/sentiment\n  method: get\n  operationId:\
  \ getSentiment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/narratives\n  method: get\n  operationId: getNarratives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/regime\n  method: get\n  operationId: getRegime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/funding/momentum\n  method: get\n  operationId: getFundingMomentum\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/funding/alerts\n  method: get\n  operationId: getFundingAlerts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/futures\n  method: get\n  operationId: getFutures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/pairs\n  method: get\n  operationId: getPairs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/trends\n  method: get\n  operationId: getTrends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/walkforward\n  method: get\n  operationId: getWalkforward\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/scan\n  method: get\n  operationId: scan\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/signal-quality\n  method: get\n  operationId: getSignalQuality\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/holders\n  method: get\n  operationId: getHolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/wallets\n  method: get\n  operationId: getWallets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/transcripts\n  method: get\n  operationId: getTranscripts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/basket\n\
  \  method: get\n  operationId: getBasket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/unlocks/{symbol}\n  method: get\n  operationId: getUnlocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/unlocks/calendar\n  method: get\n  operationId: getUnlockCalendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/rwa/assets\n  method: get\n  operationId: listRwaAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/rwa/asset/{id}\n  method: get\n  operationId: getRwaAsset\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/rwa/symbol/{symbol}\n  method: get\n  operationId: getRwaBySymbol\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/watch/{stream}\n  method: get\n  operationId: watch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/cli/billing/tier\n  method: get\n  operationId: getTier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/shumi-ai/agentic-access/shumi-ai-agentic-access.yml
summary_line: 41 operations · 1 acting
tags:
- Company
- Artificial Intelligence
- Cryptocurrency
- Market Analysis
- Trading
---
