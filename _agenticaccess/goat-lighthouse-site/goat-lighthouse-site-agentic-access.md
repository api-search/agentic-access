---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 24
api_specs:
- filename: goat-lighthouse-site-catalysts-api-openapi.yml
  format: yaml
  label: Market News API Catalysts API
  slug: goat-lighthouse-site-catalysts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goat-lighthouse-site/openapi/goat-lighthouse-site-catalysts-api-openapi.yml
- filename: goat-lighthouse-site-coins-api-openapi.yml
  format: yaml
  label: Market News API Coins API
  slug: goat-lighthouse-site-coins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goat-lighthouse-site/openapi/goat-lighthouse-site-coins-api-openapi.yml
- filename: goat-lighthouse-site-free-api-openapi.yml
  format: yaml
  label: Market News API Free API
  slug: goat-lighthouse-site-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goat-lighthouse-site/openapi/goat-lighthouse-site-free-api-openapi.yml
- filename: goat-lighthouse-site-health-api-openapi.yml
  format: yaml
  label: Market News API Health API
  slug: goat-lighthouse-site-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goat-lighthouse-site/openapi/goat-lighthouse-site-health-api-openapi.yml
- filename: goat-lighthouse-site-news-api-openapi.yml
  format: yaml
  label: Market News API News API
  slug: goat-lighthouse-site-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goat-lighthouse-site/openapi/goat-lighthouse-site-news-api-openapi.yml
- filename: goat-lighthouse-site-pass-api-openapi.yml
  format: yaml
  label: Market News API Pass API
  slug: goat-lighthouse-site-pass-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goat-lighthouse-site/openapi/goat-lighthouse-site-pass-api-openapi.yml
- filename: goat-lighthouse-site-streaming-api-openapi.yml
  format: yaml
  label: Market News API Streaming API
  slug: goat-lighthouse-site-streaming-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goat-lighthouse-site/openapi/goat-lighthouse-site-streaming-api-openapi.yml
- filename: goat-lighthouse-site-verification-api-openapi.yml
  format: yaml
  label: Market News API Verification API
  slug: goat-lighthouse-site-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goat-lighthouse-site/openapi/goat-lighthouse-site-verification-api-openapi.yml
consequence_counts:
  read: 24
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Market News API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 25
overview: 'Market News API exposes 25 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Market News API
provider_slug: goat-lighthouse-site
slug: goat-lighthouse-site-agentic-access
source_filename: goat-lighthouse-site-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/goat-lighthouse-site-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    connected: 24\n    acting: 1\n  by_consequence:\n    read: 24\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/news/latest\n  method: get\n  operationId: getLatestNews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news/batch\n  method: get\n  operationId: getMarketSignalBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/crypto-news\n\
  \  method: get\n  operationId: cryptoNewsSentimentApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/announcements/latest\n  method: get\n  operationId: getLatestAnnouncements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news/day\n  method: get\n  operationId: getNewsDay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/crypto-news/day\n  method: get\n  operationId: historical_crypto_news_backtest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/market/latest\n  method: get\n  operationId: crypto_coin_prices_market_cap_snapshot\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/listings\n  method: get\n  operationId: getListingEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/announcements/history\n  method: get\n  operationId: getAnnouncementHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-crypto-news\n  method: get\n  operationId: api_crypto_news\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/bitcoin-news\n  method: get\n  operationId: bitcoin_news\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/ethereum-news\n  method: get\n  operationId: ethereum_news\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pass/week\n  method: get\n  operationId: buyWeekPass\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pass/month\n  method: get\n  operationId: buyMonthPass\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coins\n  method: get\n  operationId: listSupportedCoins\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pass/status\n  method: get\n  operationId: checkPass\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/free/latest\n  method: get\n  operationId: getFreeLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/latest\n  method: get\n  operationId: getLatestAlias\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stream\n  method: get\n  operationId: streamNewsSse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalysts/listings\n  method: get\n  operationId: getCatalystListings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/merkle/latest\n  method: get\n  operationId:\
  \ getMerkleLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/merkle/{date}\n  method: get\n  operationId: getMerkleByDate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verify\n  method: get\n  operationId: verifyRowHashGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/verify\n  method: post\n  operationId: verifyRowPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: getHealth\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/goat-lighthouse-site/agentic-access/goat-lighthouse-site-agentic-access.yml
summary_line: 25 operations · 1 acting
tags:
- Company
- News
- Cryptocurrency
- Market Data
- Financial News
- Sentiment Analysis
- x402
- MCP
- Binance
---
