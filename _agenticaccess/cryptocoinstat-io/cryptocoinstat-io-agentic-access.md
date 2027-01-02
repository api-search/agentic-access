---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 24
api_specs:
- filename: cryptocoinstat-io-addresses-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Addresses API
  slug: cryptocoinstat-io-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-addresses-api-openapi.yml
- filename: cryptocoinstat-io-categories-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Categories API
  slug: cryptocoinstat-io-categories-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-categories-api-openapi.yml
- filename: cryptocoinstat-io-contracts-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Contracts API
  slug: cryptocoinstat-io-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-contracts-api-openapi.yml
- filename: cryptocoinstat-io-exchanges-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Exchanges API
  slug: cryptocoinstat-io-exchanges-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-exchanges-api-openapi.yml
- filename: cryptocoinstat-io-lists-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Lists API
  slug: cryptocoinstat-io-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-lists-api-openapi.yml
- filename: cryptocoinstat-io-market-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Market API
  slug: cryptocoinstat-io-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-market-api-openapi.yml
- filename: cryptocoinstat-io-signals-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Signals API
  slug: cryptocoinstat-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-signals-api-openapi.yml
- filename: cryptocoinstat-io-tokens-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Tokens API
  slug: cryptocoinstat-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-tokens-api-openapi.yml
- filename: cryptocoinstat-io-watchlist-api-openapi.yml
  format: yaml
  label: CryptoCoinStat Watchlist API
  slug: cryptocoinstat-io-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cryptocoinstat-io/openapi/cryptocoinstat-io-watchlist-api-openapi.yml
consequence_counts:
  read: 24
  safety-critical: 1
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: CryptoCoinStat Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /watchlist/{id}
operation_count: 28
overview: 'CryptoCoinStat exposes 28 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read, 3 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CryptoCoinStat
provider_slug: cryptocoinstat-io
slug: cryptocoinstat-io-agentic-access
source_filename: cryptocoinstat-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/cryptocoinstat-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 24\n    acting: 4\n  by_consequence:\n    read: 24\n    write: 3\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /tokens\n  method: get\n  operationId: listTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tokens/index\n  method: get\n  operationId: tokenIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tokens/resolve\n\
  \  method: get\n  operationId: resolveToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tokens/trending\n  method: get\n  operationId: trendingTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tokens/new\n  method: get\n  operationId: newTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tokens/popular\n  method: get\n  operationId: popularTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tokens/{id}\n  method: get\n  operationId: getToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /tokens/{id}/history\n  method: get\n  operationId: getTokenHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tokens/{id}/changes\n  method: get\n  operationId: getTokenChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tokens/{id}/series\n  method: get\n  operationId: getTokenSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rates\n  method: get\n  operationId: listRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchanges\n  method: get\n  operationId: listExchanges\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchanges/{slug}\n  method: get\n  operationId: getExchange\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /categories/{slug}\n  method: get\n  operationId: getCategory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market\n  method: get\n  operationId: getMarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market/history\n  method: get\n\
  \  operationId: getMarketHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signals\n  method: get\n  operationId: listSignals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contracts/{address}\n  method: get\n  operationId: checkContract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /addresses/{address}\n  method: get\n  operationId: whoseAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities\n  method: get\n  operationId: listEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /entities/{id}\n  method: get\n  operationId: getEntity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watchlist\n  method: get\n  operationId: getWatchlist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watchlist/{id}\n  method: put\n  operationId: watchToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watchlist/{id}\n  method: delete\n  operationId: unwatchToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /webhook\n  method: get\n  operationId: getWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook\n  method: put\n  operationId: setWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/cryptocoinstat-io/agentic-access/cryptocoinstat-io-agentic-access.yml
summary_line: 28 operations · 4 acting · 1 human-in-the-loop
tags:
- Company
- Cryptocurrency
- Market Data
- Blockchain
- On-Chain Analytics
- MCP
- Tokens
---
