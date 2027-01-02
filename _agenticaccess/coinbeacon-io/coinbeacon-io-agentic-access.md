---
acting_count: 0
action_class_counts:
  connected: 53
api_specs:
- filename: coinbeacon-io-candles-and-quotes-api-openapi.yml
  format: yaml
  label: CoinBeacon Candles and quotes API
  slug: coinbeacon-io-candles-and-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-candles-and-quotes-api-openapi.yml
- filename: coinbeacon-io-funding-api-openapi.yml
  format: yaml
  label: CoinBeacon Funding API
  slug: coinbeacon-io-funding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-funding-api-openapi.yml
- filename: coinbeacon-io-indicator-history-api-openapi.yml
  format: yaml
  label: CoinBeacon Indicator History API
  slug: coinbeacon-io-indicator-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-indicator-history-api-openapi.yml
- filename: coinbeacon-io-liquidations-api-openapi.yml
  format: yaml
  label: CoinBeacon Liquidations API
  slug: coinbeacon-io-liquidations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-liquidations-api-openapi.yml
- filename: coinbeacon-io-market-api-openapi.yml
  format: yaml
  label: CoinBeacon Market API
  slug: coinbeacon-io-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-market-api-openapi.yml
- filename: coinbeacon-io-market-cap-api-openapi.yml
  format: yaml
  label: CoinBeacon Market cap API
  slug: coinbeacon-io-market-cap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-market-cap-api-openapi.yml
- filename: coinbeacon-io-open-interest-api-openapi.yml
  format: yaml
  label: CoinBeacon Open interest API
  slug: coinbeacon-io-open-interest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-open-interest-api-openapi.yml
- filename: coinbeacon-io-price-action-api-openapi.yml
  format: yaml
  label: CoinBeacon Price action API
  slug: coinbeacon-io-price-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-price-action-api-openapi.yml
- filename: coinbeacon-io-reference-data-api-openapi.yml
  format: yaml
  label: CoinBeacon Reference data API
  slug: coinbeacon-io-reference-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-reference-data-api-openapi.yml
- filename: coinbeacon-io-screener-api-openapi.yml
  format: yaml
  label: CoinBeacon Screener API
  slug: coinbeacon-io-screener-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-screener-api-openapi.yml
- filename: coinbeacon-io-smart-setups-api-openapi.yml
  format: yaml
  label: CoinBeacon Smart Setups API
  slug: coinbeacon-io-smart-setups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-smart-setups-api-openapi.yml
- filename: coinbeacon-io-trend-scanner-api-openapi.yml
  format: yaml
  label: CoinBeacon Trend Scanner API
  slug: coinbeacon-io-trend-scanner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinbeacon-io/openapi/coinbeacon-io-trend-scanner-api-openapi.yml
consequence_counts:
  read: 53
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CoinBeacon Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 53
overview: 'CoinBeacon exposes 53 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 53 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CoinBeacon
provider_slug: coinbeacon-io
slug: coinbeacon-io-agentic-access
source_filename: coinbeacon-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/coinbeacon-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 53\n  by_action_class:\n    connected: 53\n  by_consequence:\n    read: 53\n  human_in_the_loop_required: 0\noperations:\n- path: /public/market/globals\n  method: get\n  operationId: getMarketGlobals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/market/globals/history\n  method: get\n  operationId: getMarketGlobalsHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/market/sentiment\n\
  \  method: get\n  operationId: getMarketSentiment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/market/structure\n  method: get\n  operationId: getMarketStructure\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/market/positioning\n  method: get\n  operationId: getMarketPositioning\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/market/volatility\n  method: get\n  operationId: getMarketVolatility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/market/trending\n  method: get\n  operationId: getMarketTrending\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/market/movers\n  method: get\n  operationId: getMarketMovers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/market/movers/all\n  method: get\n  operationId: getMarketMoversAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/market/movers/sparks\n  method: get\n  operationId: getMarketMoversSparks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/market/compare/{symbol}\n  method: get\n  operationId: getMarketCompare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/market-cap\n  method: get\n  operationId: getMarketCap\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/market-cap/{symbol}\n  method: get\n  operationId: getMarketCapSymbol\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/market-cap/narratives\n  method: get\n  operationId: getMarketCapNarratives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/funding/all\n  method: get\n  operationId: getFundingAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/funding/coin/{base}\n \
  \ method: get\n  operationId: getFundingCoin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/funding/board\n  method: get\n  operationId: getFundingBoard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/funding/index\n  method: get\n  operationId: getFundingIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/funding/spread\n  method: get\n  operationId: getFundingSpread\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/liquidations/board\n  method: get\n  operationId: getLiquidationsBoard\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/liquidations/tape\n  method: get\n  operationId: getLiquidationsTape\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/liquidations/aggregates\n  method: get\n  operationId: getLiquidationsAggregates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/liquidations/cascades\n  method: get\n  operationId: getLiquidationsCascades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/liquidations/{symbol}/prints\n  method: get\n  operationId: getLiquidationsPrints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/liquidations/overview\n  method: get\n  operationId: getLiquidationsOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/liquidations/history\n  method: get\n  operationId: getLiquidationsHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/open-interest/overview\n  method: get\n  operationId: getOpenInterestOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/open-interest/coin/{coin}\n  method: get\n  operationId: getOpenInterestCoin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /public/open-interest/coin/{coin}/history\n  method: get\n  operationId: getOpenInterestCoinHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/open-interest/{symbol}/history\n  method: get\n  operationId: getOpenInterestHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/screener/presets\n  method: get\n  operationId: getScreenerPresets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/screener\n  method: get\n  operationId: getScreener\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/screener/custom\n  method: get\n\
  \  operationId: getScreenerCustom\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/screener/metrics\n  method: get\n  operationId: getScreenerMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/indicator-performance/meta\n  method: get\n  operationId: getIndicatorPerformanceMeta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/indicator-performance/overview\n  method: get\n  operationId: getIndicatorPerformanceOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/indicator-performance/board\n  method: get\n  operationId: getIndicatorPerformanceBoard\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/setups\n  method: get\n  operationId: getSetups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/setups/by-base\n  method: get\n  operationId: getSetupsByBase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/trend-scanner\n  method: get\n  operationId: getTrendScanner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/trend-scanner/by-base\n  method: get\n  operationId: getTrendScannerByBase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /public/trend-scanner/{exchange}/{symbol}\n  method: get\n  operationId: getTrendScannerSymbol\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/detectors/{kind}\n  method: get\n  operationId: getDetectors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/athatl\n  method: get\n  operationId: getAthatl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/pumping/events\n  method: get\n  operationId: getPumpingEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/ohlcv/{exchange}/symbols\n  method:\
  \ get\n  operationId: getOhlcvSymbols\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/ohlcv/{exchange}/{symbol}/{timeframe}\n  method: get\n  operationId: getOhlcvCandles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/ohlcv/{exchange}/volume-movers\n  method: get\n  operationId: getOhlcvVolumeMovers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/market/quotes/batch\n  method: get\n  operationId: getMarketQuotesBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/fast-search/markets\n  method: get\n  operationId: getFastSearchMarkets\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/plans\n  method: get\n  operationId: getPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/product-updates\n  method: get\n  operationId: getProductUpdates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/coinbeacon-io/agentic-access/coinbeacon-io-agentic-access.yml
summary_line: 53 operations
tags:
- Company
- Cryptocurrency
- Market Data
- Funding Rates
- Liquidations
- Open Interest
- Alerts
- MCP
- Trading Tools
---
