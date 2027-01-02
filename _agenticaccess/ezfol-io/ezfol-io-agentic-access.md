---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 49
api_specs:
- filename: ezfol-io-analysis-api-openapi.yml
  format: yaml
  label: EZFol.io Analysis API
  slug: ezfol-io-analysis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-analysis-api-openapi.yml
- filename: ezfol-io-chart-api-openapi.yml
  format: yaml
  label: EZFol.io Chart API
  slug: ezfol-io-chart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-chart-api-openapi.yml
- filename: ezfol-io-crypto-api-openapi.yml
  format: yaml
  label: EZFol.io Crypto API
  slug: ezfol-io-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-crypto-api-openapi.yml
- filename: ezfol-io-markets-api-openapi.yml
  format: yaml
  label: EZFol.io Markets API
  slug: ezfol-io-markets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-markets-api-openapi.yml
- filename: ezfol-io-portfolio-api-openapi.yml
  format: yaml
  label: EZFol.io Portfolio API
  slug: ezfol-io-portfolio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-portfolio-api-openapi.yml
- filename: ezfol-io-query-api-openapi.yml
  format: yaml
  label: EZFol.io Query API
  slug: ezfol-io-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-query-api-openapi.yml
- filename: ezfol-io-stock-api-openapi.yml
  format: yaml
  label: EZFol.io Stock API
  slug: ezfol-io-stock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ezfol-io/openapi/ezfol-io-stock-api-openapi.yml
consequence_counts:
  read: 49
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: EZFol.io Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 63
overview: 'EZFol.io exposes 63 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 49 read and 14 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: EZFol.io
provider_slug: ezfol-io
slug: ezfol-io-agentic-access
source_filename: ezfol-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/ezfol-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 63\n  by_action_class:\n    connected: 49\n    acting: 14\n  by_consequence:\n    read: 49\n    write: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /markets\n  method: get\n  operationId: getMarkets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /autocomplete\n  method: post\n  operationId: searchAutocomplete\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/marketsLL\n  method: get\n\
  \  operationId: getMarketsLL\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/markets/trending\n  method: get\n  operationId: getTrendingSymbols\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/query\n  method: post\n  operationId: queryFinancialData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insights\n  method: post\n  operationId: getInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/summary\n  method: post\n  operationId: getStockSummaryV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/chart\n  method: post\n  operationId: getChartV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/chart\n  method: post\n  operationId: getChartV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/chartLL\n  method: post\n  operationId: getChartLLV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/chartLL\n  method: post\n  operationId: getChartLLV3\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v4/chartLL\n  method: post\n  operationId: getChartLLV4\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v4/priceAtTime\n  method: post\n  operationId: getPriceAtTime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v4/priceAtTime/{symbols}\n  method: post\n  operationId: getPriceAtTimeBySymbolsPath\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/portfolios\n  method: post\n  operationId: upsertPortfolioV1\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/portfolios/{userId}\n  method: get\n\
  \  operationId: getPortfoliosV1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/portfolios/{userId}\n  method: get\n  operationId: getPortfoliosV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/portfolios\n  method: post\n  operationId: createPortfolio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/portfolios/{id}\n  method: get\n  operationId: getPortfolioById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/portfolios/{id}\n\
  \  method: post\n  operationId: updatePortfolio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/portfolios/{id}\n  method: delete\n  operationId: deletePortfolio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/portfolio/{id}/summary\n  method: get\n  operationId: getPortfolioSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/portfolio/{id}/holdings\n  method: get\n  operationId: getPortfolioHoldings\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/portfolio/{id}/booked-income\n  method: get\n  operationId: getBookedIncome\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/portfolios/{id}/{symbol}\n  method: get\n  operationId: getHolding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/portfolio/breakdown/{id}\n  method: get\n  operationId: getPortfolioBreakdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/portfolio/sector-allocation/{id}\n  method: get\n  operationId: getPortfolioSectorAllocation\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/portfolio/breakdown-time-series/{id}\n  method: get\n  operationId: getPortfolioBreakdownTimeSeries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/portfolio/{id}/movers\n  method: post\n  operationId: getPortfolioMovers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/portfolio/{id}/action\n  method: post\n  operationId: getPortfolioAction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/portfolio/{id}/comparison\n  method: post\n  operationId: getPortfolioComparison\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/parser/preview\n  method: post\n  operationId: previewTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/portfolios/{id}/transactions\n  method: post\n  operationId: uploadTransactions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/portfolios/{id}/transaction\n  method: put\n  operationId: addTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/portfolios/{id}/transaction\n  method: post\n  operationId: removeTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v3/portfolios/{id}/settings\n  method: get\n  operationId: getPortfolioSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v3/portfolios/{id}/settings\n  method: put\n  operationId: updatePortfolioSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v4/portfolios/{id}/transactions\n  method: post\n  operationId: bulkAddTransactions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v4/portfolios/{id}/transactions/bulk\n  method: put\n  operationId: addBulkTransactions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v4/portfolios/{id}/transactions/bulk\n  method: post\n  operationId: removeBulkTransactions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v4/portfolios/{id}/rebalance/preview\n  method: post\n  operationId: previewRebalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v4/portfolios/{id}/rebalance\n  method: post\n  operationId: executeRebalance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v4/portfolios/{id}/analysis\n  method: post\n  operationId: startPortfolioAnalysis\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v4/portfolios/{id}/analysis/quota\n  method: get\n  operationId: getPortfolioAnalysisQuota\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v4/portfolios/{id}/rate-sensitivity\n  method: get\n  operationId: getRateSensitivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v4/analysis/{analysisId}\n  method: get\n  operationId: getAnalysis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/crypto/qoute\n  method: post\n  operationId: getCryptoQuote\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/crypto/autocomplete\n  method: post\n  operationId: searchCrypto\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stock/quote\n  method: post\n  operationId: getStockQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/stock/{symbols}\n  method: get\n  operationId: getStockSymbol\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stock/logoUrls\n  method: post\n  operationId: getLogoUrls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v4/stock/{symbol}/summary\n  method: get\n  operationId: getStockSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v4/stock/{symbol}/indicators\n  method: get\n  operationId: getStockIndicators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v5/stock/{symbol}/news\n  method: get\n  operationId: getStockNews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v5/stock/recommendations/{symbol}\n  method: get\n  operationId: getStockRecommendations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v5/stock/grading/{symbol}\n  method: get\n\
  \  operationId: getStockGrading\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v5/stock/earningsTrend/{symbol}\n  method: get\n  operationId: getEarningsTrend\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v5/stock/secFilings/{symbol}\n  method: get\n  operationId: getSecFilings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v5/stock/calendarEvents/{symbol}\n  method: get\n  operationId: getCalendarEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v5/stock/quoteModule/{module}/{symbol}\n  method: get\n  operationId: getQuoteModule\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v5/stock/screener/{scrId}\n  method: get\n  operationId: getScreenerSymbols\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v5/stock/screener/custom\n  method: post\n  operationId: customScreener\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v5/stock/similar/{symbol}\n  method: get\n  operationId: getSimilarStocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ezfol-io/agentic-access/ezfol-io-agentic-access.yml
summary_line: 63 operations · 14 acting
tags:
- Company
- Financial Advisors
- Portfolio Management
- Wealth Management
- Investment Analytics
- Market Data
- MCP
- Reporting
---
