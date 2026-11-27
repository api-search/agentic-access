---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 28
api_specs:
- filename: drillr-analyst-api-openapi.yml
  format: yaml
  label: drillr Public Data API Analyst API
  slug: drillr-analyst-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drillr/openapi/drillr-analyst-api-openapi.yml
- filename: drillr-company-api-openapi.yml
  format: yaml
  label: drillr Public Data API Company API
  slug: drillr-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drillr/openapi/drillr-company-api-openapi.yml
- filename: drillr-contract-api-openapi.yml
  format: yaml
  label: drillr Public Data API Contract API
  slug: drillr-contract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drillr/openapi/drillr-contract-api-openapi.yml
- filename: drillr-earnings-api-openapi.yml
  format: yaml
  label: drillr Public Data API Earnings API
  slug: drillr-earnings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drillr/openapi/drillr-earnings-api-openapi.yml
- filename: drillr-events-api-openapi.yml
  format: yaml
  label: drillr Public Data API Events API
  slug: drillr-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drillr/openapi/drillr-events-api-openapi.yml
- filename: drillr-executives-api-openapi.yml
  format: yaml
  label: drillr Public Data API Executives API
  slug: drillr-executives-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drillr/openapi/drillr-executives-api-openapi.yml
- filename: drillr-filings-api-openapi.yml
  format: yaml
  label: drillr Public Data API Filings API
  slug: drillr-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drillr/openapi/drillr-filings-api-openapi.yml
- filename: drillr-financials-api-openapi.yml
  format: yaml
  label: drillr Public Data API Financials API
  slug: drillr-financials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drillr/openapi/drillr-financials-api-openapi.yml
- filename: drillr-ownership-api-openapi.yml
  format: yaml
  label: drillr Public Data API Ownership API
  slug: drillr-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drillr/openapi/drillr-ownership-api-openapi.yml
- filename: drillr-prices-api-openapi.yml
  format: yaml
  label: drillr Public Data API Prices API
  slug: drillr-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drillr/openapi/drillr-prices-api-openapi.yml
- filename: drillr-signal-api-openapi.yml
  format: yaml
  label: drillr Public Data API Signal API
  slug: drillr-signal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/drillr/openapi/drillr-signal-api-openapi.yml
consequence_counts:
  read: 28
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: drillr Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 29
overview: 'drillr exposes 29 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: drillr
provider_slug: drillr
slug: drillr-agentic-access
source_filename: drillr-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/drillr-analyst-api-openapi.yml, openapi/drillr-company-api-openapi.yml, openapi/drillr-contract-api-openapi.yml,\n  openapi/drillr-earnings-api-openapi.yml, openapi/drillr-events-api-openapi.yml, openapi/drillr-executives-api-openapi.yml,\n  openapi/drillr-filings-api-openapi.yml, openapi/drillr-financials-api-openapi.yml, openapi/drillr-ownership-api-openapi.yml,\n  openapi/drillr-prices-api-openapi.yml, openapi/drillr-signal-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    connected: 28\n    acting: 1\n  by_consequence:\n    read: 28\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v2/analyst-consensus\n  method:\
  \ get\n  operationId: publicDataV2AnalystConsensus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/analyst-ratings\n  method: get\n  operationId: publicDataV2AnalystRatings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/tickers\n  method: get\n  operationId: publicDataV2Tickers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/company-discovery\n  method: get\n  operationId: publicDataV2CompanyDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/company-profile\n  method: get\n  operationId: publicDataV2CompanyProfile\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/openapi.json\n  method: get\n  operationId: getPublicDataV2OpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/earnings-calendar\n  method: get\n  operationId: publicDataV2EarningsCalendar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/earnings-call-summary\n  method: get\n  operationId: publicDataV2EarningsCallSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/events\n  method: get\n  operationId: publicDataV2Events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/events-financings\n  method: get\n  operationId: publicDataV2EventsFinancings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/events-deals\n  method: get\n  operationId: publicDataV2EventsDeals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/events-executive-changes\n  method: get\n  operationId: publicDataV2EventsExecutiveChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/events-corporate-actions\n  method: get\n  operationId: publicDataV2EventsCorporateActions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v2/events-ownership\n  method: get\n  operationId: publicDataV2EventsOwnership\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/executives\n  method: get\n  operationId: publicDataV2Executives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/executive-compensation\n  method: get\n  operationId: publicDataV2ExecutiveCompensation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/filings\n  method: get\n  operationId: publicDataV2Filings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/filing-search\n\
  \  method: get\n  operationId: publicDataV2FilingSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/income-statements\n  method: get\n  operationId: publicDataV2IncomeStatements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/balance-sheets\n  method: get\n  operationId: publicDataV2BalanceSheets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/cash-flow-statements\n  method: get\n  operationId: publicDataV2CashFlowStatements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/financial-metrics-snapshot\n  method: get\n  operationId: publicDataV2FinancialMetricsSnapshot\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/insider-trades\n  method: get\n  operationId: publicDataV2InsiderTrades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/institutional-holdings\n  method: get\n  operationId: publicDataV2InstitutionalHoldings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/prices-historical\n  method: get\n  operationId: publicDataV2PricesHistorical\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/prices-snapshot\n  method: get\n  operationId: publicDataV2PricesSnapshot\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/industry-inflections\n  method: get\n  operationId: publicDataV2IndustryInflections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/enterprise-ai-adoption\n  method: get\n  operationId: publicDataV2EnterpriseAiAdoption\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/news-search\n  method: post\n  operationId: publicDataV2NewsSearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/drillr/agentic-access/drillr-agentic-access.yml
summary_line: 29 operations · 1 acting
tags:
- Financial Data
- Stocks
- SEC Filings
- Fundamentals
- Earnings
- Ownership
- Corporate Events
- Analyst Ratings
- news-signals
- MCP
- Agent-Native
---
