---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 38
api_specs:
- filename: rayana-ai-analyst-api-openapi.yml
  format: yaml
  label: Rayana AI Analyst API
  slug: rayana-ai-analyst-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rayana-ai/openapi/rayana-ai-analyst-api-openapi.yml
- filename: rayana-ai-articles-api-openapi.yml
  format: yaml
  label: Rayana AI Articles API
  slug: rayana-ai-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rayana-ai/openapi/rayana-ai-articles-api-openapi.yml
- filename: rayana-ai-briefs-api-openapi.yml
  format: yaml
  label: Rayana AI Briefs API
  slug: rayana-ai-briefs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rayana-ai/openapi/rayana-ai-briefs-api-openapi.yml
- filename: rayana-ai-macro-api-openapi.yml
  format: yaml
  label: Rayana AI Macro API
  slug: rayana-ai-macro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rayana-ai/openapi/rayana-ai-macro-api-openapi.yml
- filename: rayana-ai-meta-api-openapi.yml
  format: yaml
  label: Rayana AI Meta API
  slug: rayana-ai-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rayana-ai/openapi/rayana-ai-meta-api-openapi.yml
- filename: rayana-ai-portfolios-api-openapi.yml
  format: yaml
  label: Rayana AI Portfolios API
  slug: rayana-ai-portfolios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rayana-ai/openapi/rayana-ai-portfolios-api-openapi.yml
- filename: rayana-ai-rankings-api-openapi.yml
  format: yaml
  label: Rayana AI Rankings API
  slug: rayana-ai-rankings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rayana-ai/openapi/rayana-ai-rankings-api-openapi.yml
- filename: rayana-ai-rotation-api-openapi.yml
  format: yaml
  label: Rayana AI Rotation API
  slug: rayana-ai-rotation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rayana-ai/openapi/rayana-ai-rotation-api-openapi.yml
- filename: rayana-ai-search-api-openapi.yml
  format: yaml
  label: Rayana AI Search API
  slug: rayana-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rayana-ai/openapi/rayana-ai-search-api-openapi.yml
- filename: rayana-ai-signals-api-openapi.yml
  format: yaml
  label: Rayana AI Signals API
  slug: rayana-ai-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rayana-ai/openapi/rayana-ai-signals-api-openapi.yml
- filename: rayana-ai-tickers-api-openapi.yml
  format: yaml
  label: Rayana AI Tickers API
  slug: rayana-ai-tickers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rayana-ai/openapi/rayana-ai-tickers-api-openapi.yml
- filename: rayana-ai-trends-api-openapi.yml
  format: yaml
  label: Rayana AI Trends API
  slug: rayana-ai-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rayana-ai/openapi/rayana-ai-trends-api-openapi.yml
consequence_counts:
  read: 38
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Rayana AI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 40
overview: 'Rayana AI exposes 40 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 38 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Rayana AI
provider_slug: rayana-ai
slug: rayana-ai-agentic-access
source_filename: rayana-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/rayana-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 40\n  by_action_class:\n    connected: 38\n    acting: 2\n  by_consequence:\n    read: 38\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/health\n  method: get\n  operationId: health_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rankings\n  method: get\n  operationId: rankings_v1_rankings_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lanes\n  method:\
  \ get\n  operationId: lanes_v1_lanes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lanes/{lane}\n  method: get\n  operationId: lane_v1_lanes__lane__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals\n  method: get\n  operationId: signals_v1_signals_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/consensus\n  method: get\n  operationId: consensus_v1_signals_consensus_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tickers\n  method: get\n  operationId: ticker_list_v1_tickers_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tickers/{symbol}\n  method: get\n  operationId: ticker_v1_tickers__symbol__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tickers/{symbol}/price\n  method: get\n  operationId: ticker_price_v1_tickers__symbol__price_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tickers/{symbol}/overview\n  method: get\n  operationId: ticker_overview_v1_tickers__symbol__overview_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tickers/{symbol}/analyst\n  method: get\n  operationId: ticker_analyst_v1_tickers__symbol__analyst_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tickers/{symbol}/articles\n  method: get\n  operationId: ticker_articles_v1_tickers__symbol__articles_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analyst/{symbol}/ask\n  method: post\n  operationId: analyst_ask_v1_analyst__symbol__ask_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/analyst/search\n  method: get\n  operationId: analyst_search_v1_analyst_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/analyst/shared\n  method: get\n  operationId: analyst_shared_v1_analyst_shared_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analyst/share/{symbol}\n  method: get\n  operationId: analyst_share_v1_analyst_share__symbol__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analyst/share/{symbol}/{analysis_date}\n  method: get\n  operationId: analyst_share_dated_v1_analyst_share__symbol___analysis_date__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analyst/{symbol}/followups/{question_id}\n  method: get\n  operationId: analyst_followup_v1_analyst__symbol__followups__question_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analyst/compare\n  method: get\n  operationId: analyst_compare_v1_analyst_compare_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analyst/read\n  method: post\n  operationId: analyst_read_v1_analyst_read_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rotation\n  method: get\n  operationId: rotation_v1_rotation_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rotation/laggards\n  method: get\n  operationId: laggards_v1_rotation_laggards_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rotation/discovered\n  method: get\n  operationId: discovered_v1_rotation_discovered_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rotation/members\n  method: get\n  operationId: members_v1_rotation_members_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trends\n  method: get\n  operationId: trends_v1_trends_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trends/sources\n  method: get\n  operationId: trend_sources_v1_trends_sources_get\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trends/heat\n  method: get\n  operationId: trend_heat_v1_trends_heat_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trends/search\n  method: get\n  operationId: trends_search_v1_trends_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trends/video\n  method: get\n  operationId: trends_video_v1_trends_video_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/briefs/market\n  method: get\n  operationId: market_brief_v1_briefs_market_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/briefs/analyst\n  method: get\n  operationId: analyst_brief_v1_briefs_analyst_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: search_v1_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/portfolios\n  method: get\n  operationId: portfolios_v1_portfolios_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/portfolios/{slug}\n  method: get\n  operationId: portfolio_v1_portfolios__slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/articles\n  method:\
  \ get\n  operationId: articles_v1_articles_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/articles/{slug}\n  method: get\n  operationId: article_v1_articles__slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/macro/cycle\n  method: get\n  operationId: cycle_v1_macro_cycle_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/macro/axes\n  method: get\n  operationId: axes_v1_macro_axes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/macro/earnings\n  method: get\n  operationId: earnings_v1_macro_earnings_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/macro/indicators\n  method: get\n  operationId: indicators_v1_macro_indicators_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/rayana-ai/agentic-access/rayana-ai-agentic-access.yml
summary_line: 40 operations · 2 acting
tags:
- Finance
- Artificial Intelligence
- Investment
- Research
- Quant
---
