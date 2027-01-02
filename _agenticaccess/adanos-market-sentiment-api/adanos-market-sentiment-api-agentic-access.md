---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 67
api_specs:
- filename: adanos-market-sentiment-api-health-check-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API Health Check API
  slug: adanos-market-sentiment-api-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-health-check-api-openapi.yml
- filename: adanos-market-sentiment-api-polymarket-stocks-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API Polymarket Stocks API
  slug: adanos-market-sentiment-api-polymarket-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-polymarket-stocks-api-openapi.yml
- filename: adanos-market-sentiment-api-reddit-stocks-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API Reddit Stocks API
  slug: adanos-market-sentiment-api-reddit-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-reddit-stocks-api-openapi.yml
- filename: adanos-market-sentiment-api-x-twitter-stocks-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API X/Twitter Stocks API
  slug: adanos-market-sentiment-api-x-twitter-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-x-twitter-stocks-api-openapi.yml
- filename: adanos-market-sentiment-api-finance-sentiment-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API Finance Sentiment API
  slug: adanos-market-sentiment-api-finance-sentiment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-finance-sentiment-api-openapi.yml
- filename: adanos-market-sentiment-api-news-stocks-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API News Stocks API
  slug: adanos-market-sentiment-api-news-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-news-stocks-api-openapi.yml
- filename: adanos-market-sentiment-api-reddit-crypto-api-openapi.yml
  format: yaml
  label: Adanos Market Sentiment API Reddit Crypto API
  slug: adanos-market-sentiment-api-reddit-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adanos-market-sentiment-api/openapi/adanos-market-sentiment-api-reddit-crypto-api-openapi.yml
consequence_counts:
  read: 67
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Adanos Market Sentiment API Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 69
overview: 'Adanos Market Sentiment API exposes 69 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 67 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Adanos Market Sentiment API
provider_slug: adanos-market-sentiment-api
slug: adanos-market-sentiment-api-agentic-access
source_filename: adanos-market-sentiment-api-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/adanos-market-sentiment-api-finance-sentiment-api-openapi.yml, openapi/adanos-market-sentiment-api-health-check-api-openapi.yml,\n  openapi/adanos-market-sentiment-api-news-stocks-api-openapi.yml, openapi/adanos-market-sentiment-api-polymarket-stocks-api-openapi.yml,\n  openapi/adanos-market-sentiment-api-reddit-crypto-api-openapi.yml, openapi/adanos-market-sentiment-api-reddit-stocks-api-openapi.yml,\n  openapi/adanos-market-sentiment-api-x-twitter-stocks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 69\n  by_action_class:\n    acting: 2\n    connected: 67\n  by_consequence:\n    write: 2\n    read: 67\n  human_in_the_loop_required: 0\noperations:\n- path: /sentiment/v1/analyze\n\
  \  method: post\n  operationId: analyzeSentimentText\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /analyze\n  method: post\n  operationId: postAnalyze\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reddit/stocks/v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reddit/crypto/v1/health\n  method: get\n  operationId: getRedditCryptoHealth\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/stocks/v1/health\n  method: get\n  operationId: getXHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /polymarket/stocks/v1/health\n  method: get\n  operationId: getPolymarketHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news/stocks/v1/health\n  method: get\n  operationId: getNewsHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getRootHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /trending\n  method: get\n  operationId: getNewsTrendingStocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trending/sectors\n  method: get\n  operationId: getNewsTrendingSectors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trending/countries\n  method: get\n  operationId: getNewsTrendingCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stock/{ticker}\n  method: get\n  operationId: getNewsStockSentiment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market-sentiment\n  method: get\n  operationId: getNewsMarketSentiment\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stock/{ticker}/explain\n  method: get\n  operationId: getNewsStockExplanation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compare\n  method: get\n  operationId: compareNewsStocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: searchNewsStocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stock/{ticker}/mentions\n  method: get\n  operationId: getNewsStockMentions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /news/stocks/v1/trending\n  method: get\n  operationId: getNewsStocksV1Trending\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news/stocks/v1/trending/sectors\n  method: get\n  operationId: getNewsStocksV1TrendingSectors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news/stocks/v1/trending/countries\n  method: get\n  operationId: getNewsStocksV1TrendingCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news/stocks/v1/stock/{ticker}\n  method: get\n  operationId: getNewsStocksV1StockByTicker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /news/stocks/v1/market-sentiment\n  method: get\n  operationId: getNewsStocksV1MarketSentiment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news/stocks/v1/stock/{ticker}/explain\n  method: get\n  operationId: getNewsStocksV1StockByTickerExplain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news/stocks/v1/compare\n  method: get\n  operationId: getNewsStocksV1Compare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news/stocks/v1/search\n  method: get\n  operationId: getNewsStocksV1Search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news/stocks/v1/stats\n\
  \  method: get\n  operationId: getNewsStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /news/stocks/v1/stock/{ticker}/mentions\n  method: get\n  operationId: getNewsStocksV1StockByTickerMentions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /polymarket/stocks/v1/trending\n  method: get\n  operationId: getPolymarketTrendingStocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /polymarket/stocks/v1/trending/sectors\n  method: get\n  operationId: getPolymarketTrendingSectors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /polymarket/stocks/v1/trending/countries\n\
  \  method: get\n  operationId: getPolymarketTrendingCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /polymarket/stocks/v1/stock/{ticker}\n  method: get\n  operationId: getPolymarketStock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /polymarket/stocks/v1/market-sentiment\n  method: get\n  operationId: getPolymarketMarketSentiment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /polymarket/stocks/v1/compare\n  method: get\n  operationId: comparePolymarketStocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /polymarket/stocks/v1/search\n  method: get\n \
  \ operationId: searchPolymarketStocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /polymarket/stocks/v1/stats\n  method: get\n  operationId: getPolymarketStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /polymarket/stocks/v1/stock/{ticker}/mentions\n  method: get\n  operationId: getPolymarketStockRawMentions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reddit/crypto/v1/trending\n  method: get\n  operationId: getRedditCryptoTrending\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reddit/crypto/v1/token/{symbol}\n  method: get\n  operationId: getRedditCryptoToken\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reddit/crypto/v1/market-sentiment\n  method: get\n  operationId: getRedditCryptoMarketSentiment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reddit/crypto/v1/compare\n  method: get\n  operationId: compareRedditCryptoTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reddit/crypto/v1/search\n  method: get\n  operationId: searchRedditCrypto\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reddit/crypto/v1/stats\n  method: get\n  operationId: getRedditCryptoStats\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reddit/crypto/v1/token/{symbol}/mentions\n  method: get\n  operationId: getRedditCryptoTokenMentions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /trending\n  method: get\n  operationId: getTrending\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /token/{symbol}\n  method: get\n  operationId: getTokenBySymbol\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /market-sentiment\n  method: get\n  operationId: getMarketSentiment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /compare\n  method: get\n  operationId: getCompare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: getSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /token/{symbol}/mentions\n  method: get\n  operationId: getTokenBySymbolMentions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reddit/stocks/v1/trending\n  method: get\n  operationId: getTrendingStocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reddit/stocks/v1/trending/sectors\n  method: get\n  operationId: getTrendingSectors\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reddit/stocks/v1/trending/countries\n  method: get\n  operationId: getTrendingCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reddit/stocks/v1/stock/{ticker}\n  method: get\n  operationId: getStockSentiment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reddit/stocks/v1/market-sentiment\n  method: get\n  operationId: getRedditMarketSentiment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reddit/stocks/v1/stock/{ticker}/explain\n  method: get\n  operationId: getStockExplanation\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reddit/stocks/v1/compare\n  method: get\n  operationId: compareStocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reddit/stocks/v1/search\n  method: get\n  operationId: searchStocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reddit/stocks/v1/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reddit/stocks/v1/stock/{ticker}/mentions\n  method: get\n  operationId: getStockRawMentions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /x/stocks/v1/trending\n  method: get\n  operationId: getXTrendingStocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/stocks/v1/trending/sectors\n  method: get\n  operationId: getXTrendingSectors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/stocks/v1/trending/countries\n  method: get\n  operationId: getXTrendingCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/stocks/v1/stock/{ticker}\n  method: get\n  operationId: getXStockSentiment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/stocks/v1/market-sentiment\n  method: get\n  operationId:\
  \ getXMarketSentiment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/stocks/v1/stock/{ticker}/explain\n  method: get\n  operationId: getXStockExplanation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/stocks/v1/compare\n  method: get\n  operationId: compareXStocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/stocks/v1/search\n  method: get\n  operationId: searchXStocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/stocks/v1/stats\n  method: get\n  operationId: getXStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /x/stocks/v1/stock/{ticker}/mentions\n  method: get\n  operationId: getXStockRawMentions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/adanos-market-sentiment-api/agentic-access/adanos-market-sentiment-api-agentic-access.yml
summary_line: 69 operations · 2 acting
tags:
- Markets
- Sentiment
- Stocks
- Cryptocurrency
- Finance
- Trading
- Social Data
- News
- Prediction Markets
- Reddit
- X / Twitter
- Polymarket
- AI Agents
- REST API
- OpenAPI
- llms.txt
- Agent Skills
---
