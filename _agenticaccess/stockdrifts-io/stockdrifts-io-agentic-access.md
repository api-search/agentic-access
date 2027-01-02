---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 31
api_specs:
- filename: stockdrifts-io-holdings-api-openapi.yml
  format: yaml
  label: StockDrifts Holdings API
  slug: stockdrifts-io-holdings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockdrifts-io/openapi/stockdrifts-io-holdings-api-openapi.yml
- filename: stockdrifts-io-insiders-jp-api-openapi.yml
  format: yaml
  label: StockDrifts Insiders Jp API
  slug: stockdrifts-io-insiders-jp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockdrifts-io/openapi/stockdrifts-io-insiders-jp-api-openapi.yml
- filename: stockdrifts-io-insiders-kr-api-openapi.yml
  format: yaml
  label: StockDrifts Insiders Kr API
  slug: stockdrifts-io-insiders-kr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockdrifts-io/openapi/stockdrifts-io-insiders-kr-api-openapi.yml
- filename: stockdrifts-io-kpi-api-openapi.yml
  format: yaml
  label: StockDrifts Kpi API
  slug: stockdrifts-io-kpi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockdrifts-io/openapi/stockdrifts-io-kpi-api-openapi.yml
- filename: stockdrifts-io-screen-api-openapi.yml
  format: yaml
  label: StockDrifts Screen API
  slug: stockdrifts-io-screen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockdrifts-io/openapi/stockdrifts-io-screen-api-openapi.yml
- filename: stockdrifts-io-transcripts-api-openapi.yml
  format: yaml
  label: StockDrifts Transcripts API
  slug: stockdrifts-io-transcripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/stockdrifts-io/openapi/stockdrifts-io-transcripts-api-openapi.yml
consequence_counts:
  read: 31
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: StockDrifts Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 33
overview: 'StockDrifts exposes 33 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 31 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: StockDrifts
provider_slug: stockdrifts-io
slug: stockdrifts-io-agentic-access
source_filename: stockdrifts-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/stockdrifts-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 33\n  by_action_class:\n    connected: 31\n    acting: 2\n  by_consequence:\n    read: 31\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/kr/insiders/{stock_code}/trades\n  method: get\n  operationId: list_insider_trades_kr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/kr/insiders/{stock_code}/summary\n  method: get\n  operationId: get_insider_summary_kr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/kr/insiders/recent\n  method: get\n  operationId: list_recent_trades_kr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/kr/insiders/top-buys\n  method: get\n  operationId: list_top_buys_kr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/kr/insiders/top-sells\n  method: get\n  operationId: list_top_sells_kr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/kr/insiders/opportunities\n  method: get\n  operationId: list_opportunities_kr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/kr/insiders/plans\n  method: get\n \
  \ operationId: list_plans_kr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/kr/insiders/plans/{rcept_no}/executions\n  method: get\n  operationId: get_plan_executions_kr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/kr/insiders/companies/search\n  method: get\n  operationId: search_companies_kr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/kr/insiders/leaderboard\n  method: get\n  operationId: list_leaderboard_kr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jp/insiders/{stock_code}/filings\n  method: get\n  operationId: list_insider_filings_jp\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jp/insiders/{stock_code}/summary\n  method: get\n  operationId: get_insider_summary_jp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jp/insiders/recent\n  method: get\n  operationId: list_recent_filings_jp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jp/insiders/top-buys\n  method: get\n  operationId: list_top_buys_jp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jp/insiders/top-sells\n  method: get\n  operationId: list_top_sells_jp\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jp/investors/{filer_edinet_code}/filings\n  method: get\n  operationId: list_investor_filings_jp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jp/insiders/opportunities\n  method: get\n  operationId: list_opportunities_jp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jp/insiders/leaderboard\n  method: get\n  operationId: list_leaderboard_jp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jp/insiders/convergence\n  method: get\n  operationId: list_convergence_jp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/jp/insiders/companies/search\n  method: get\n  operationId: search_companies_jp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/us/13f/investors/search\n  method: get\n  operationId: search_investors_us\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/us/13f/investors/sector-exposure\n  method: get\n  operationId: screen_investor_sector_exposure_us\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/us/13f/investors/catalyst-record\n  method: get\n  operationId: screen_investor_catalyst_record_us\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/us/13f/investors/{cik}\n  method: get\n  operationId: get_investor_holdings_us\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/us/13f/investors/{cik}/periods\n  method: get\n  operationId: list_investor_periods_us\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/us/13f/investors/{cik}/changes\n  method: get\n  operationId: get_investor_changes_us\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/us/13f/investors/{cik}/sector-exposure\n  method: get\n  operationId: get_investor_sector_exposure_us\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /v1/us/13f/investors/{cik}/catalyst-record\n  method: get\n  operationId: get_investor_catalyst_record_us\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/us/13f/tickers/{ticker}/holders\n  method: get\n  operationId: list_ticker_holders_us\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/kpi/{ticker}\n  method: get\n  operationId: get_kpi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/screen/insiders\n  method: post\n  operationId: screen_insiders\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/us/13f/screen\n  method: post\n  operationId: screen_holdings_us\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transcripts/search\n  method: get\n  operationId: search_transcripts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/stockdrifts-io/agentic-access/stockdrifts-io-agentic-access.yml
summary_line: 33 operations · 2 acting
tags:
- Finance
- Artificial Intelligence
- Stock Research
- Data Platform
- Investor
---
