---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 31
api_specs:
- filename: mkts-io-archive-api-openapi.yml
  format: yaml
  label: mkts Archive API
  slug: mkts-io-archive-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-archive-api-openapi.yml
- filename: mkts-io-ask-api-openapi.yml
  format: yaml
  label: mkts Ask API
  slug: mkts-io-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-ask-api-openapi.yml
- filename: mkts-io-asset-api-openapi.yml
  format: yaml
  label: mkts Asset API
  slug: mkts-io-asset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-asset-api-openapi.yml
- filename: mkts-io-assets-api-openapi.yml
  format: yaml
  label: mkts Assets API
  slug: mkts-io-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-assets-api-openapi.yml
- filename: mkts-io-brief-api-openapi.yml
  format: yaml
  label: mkts Brief API
  slug: mkts-io-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-brief-api-openapi.yml
- filename: mkts-io-changelog-api-openapi.yml
  format: yaml
  label: mkts Changelog API
  slug: mkts-io-changelog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-changelog-api-openapi.yml
- filename: mkts-io-compare-api-openapi.yml
  format: yaml
  label: mkts Compare API
  slug: mkts-io-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-compare-api-openapi.yml
- filename: mkts-io-earnings-api-openapi.yml
  format: yaml
  label: mkts Earnings API
  slug: mkts-io-earnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-earnings-api-openapi.yml
- filename: mkts-io-filings-api-openapi.yml
  format: yaml
  label: mkts Filings API
  slug: mkts-io-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-filings-api-openapi.yml
- filename: mkts-io-fundamentals-api-openapi.yml
  format: yaml
  label: mkts Fundamentals API
  slug: mkts-io-fundamentals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-fundamentals-api-openapi.yml
- filename: mkts-io-journal-api-openapi.yml
  format: yaml
  label: mkts Journal API
  slug: mkts-io-journal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-journal-api-openapi.yml
- filename: mkts-io-macro-api-openapi.yml
  format: yaml
  label: mkts Macro API
  slug: mkts-io-macro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-macro-api-openapi.yml
- filename: mkts-io-market-api-openapi.yml
  format: yaml
  label: mkts Market API
  slug: mkts-io-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-market-api-openapi.yml
- filename: mkts-io-movers-api-openapi.yml
  format: yaml
  label: mkts Movers API
  slug: mkts-io-movers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-movers-api-openapi.yml
- filename: mkts-io-news-api-openapi.yml
  format: yaml
  label: mkts News API
  slug: mkts-io-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-news-api-openapi.yml
- filename: mkts-io-ping-api-openapi.yml
  format: yaml
  label: mkts Ping API
  slug: mkts-io-ping-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-ping-api-openapi.yml
- filename: mkts-io-portfolio-api-openapi.yml
  format: yaml
  label: mkts Portfolio API
  slug: mkts-io-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-portfolio-api-openapi.yml
- filename: mkts-io-register-api-openapi.yml
  format: yaml
  label: mkts Register API
  slug: mkts-io-register-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-register-api-openapi.yml
- filename: mkts-io-screen-api-openapi.yml
  format: yaml
  label: mkts Screen API
  slug: mkts-io-screen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-screen-api-openapi.yml
- filename: mkts-io-sectors-api-openapi.yml
  format: yaml
  label: mkts Sectors API
  slug: mkts-io-sectors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-sectors-api-openapi.yml
- filename: mkts-io-trending-api-openapi.yml
  format: yaml
  label: mkts Trending API
  slug: mkts-io-trending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mkts-io/openapi/mkts-io-trending-api-openapi.yml
consequence_counts:
  read: 31
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: mkts Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 38
overview: 'mkts exposes 38 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 31 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: mkts
provider_slug: mkts-io
slug: mkts-io-agentic-access
source_filename: mkts-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/mkts-io-market-data-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 38\n  by_action_class:\n    connected: 31\n    acting: 7\n  by_consequence:\n    read: 31\n    write: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /market\n  method: get\n  operationId: getMarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /assets\n  method: get\n  operationId: getAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asset/{symbol}\n  method: get\n  operationId:\
  \ getAssetBySymbol\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asset/{symbol}/live\n  method: get\n  operationId: getAssetBySymbolLive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /archive/series\n  method: get\n  operationId: getArchiveSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /archive/as-of\n  method: get\n  operationId: getArchiveAsOf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asset/{symbol}/intraday\n  method: get\n  operationId: getAssetBySymbolIntraday\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asset/{symbol}/series\n  method: get\n  operationId: getAssetBySymbolSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asset/{symbol}/as-of\n  method: get\n  operationId: getAssetBySymbolAsOf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asset/{symbol}/details\n  method: get\n  operationId: getAssetBySymbolDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asset/{symbol}/filings\n  method: get\n  operationId: getAssetBySymbolFilings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asset/{symbol}/options\n\
  \  method: get\n  operationId: getAssetBySymbolOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /filings/search\n  method: get\n  operationId: getFilingsSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /movers\n  method: get\n  operationId: getMovers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sectors\n  method: get\n  operationId: getSectors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screen\n  method: get\n  operationId: getScreen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /fundamentals/screen\n  method: get\n  operationId: getFundamentalsScreen\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compare\n  method: get\n  operationId: getCompare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /brief\n  method: get\n  operationId: getBrief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolio\n  method: get\n  operationId: getPortfolio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolio\n  method: post\n  operationId: postPortfolio\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portfolio\n  method: delete\n  operationId: deletePortfolio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portfolio/{holdingId}\n  method: delete\n  operationId: deletePortfolioByHoldingId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portfolio/performance\n  method: get\n  operationId:\
  \ getPortfolioPerformance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /journal\n  method: get\n  operationId: getJournal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /journal\n  method: post\n  operationId: postJournal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /journal/{entryId}\n  method: delete\n  operationId: deleteJournalByEntryId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /register\n  method: post\n  operationId: postRegister\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /changelog\n  method: get\n  operationId: getChangelog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ping\n  method: get\n  operationId: getPing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asset/{symbol}/history\n  method: get\n  operationId: getAssetBySymbolHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /earnings\n  method: get\n  operationId: getEarnings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portfolio/card\n  method: get\n  operationId: getPortfolioCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /macro\n  method: get\n  operationId: getMacro\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ask\n  method: post\n  operationId: postAsk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /news\n  method: get\n  operationId: getNews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trending\n  method: get\n  operationId: getTrending\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /asset/{symbol}/fundamentals\n  method: get\n  operationId: getAssetBySymbolFundamentals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mkts-io/agentic-access/mkts-io-agentic-access.yml
summary_line: 38 operations · 7 acting
tags:
- Company
- Market Data
- Financial Data
- Stocks
- Cryptocurrency
- ETFs
- SEC Filings
- MCP
- AI Agents
---
