---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 132
api_specs:
- filename: ko-io-account-api-openapi.yml
  format: yaml
  label: ko.io Account API
  slug: ko-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-account-api-openapi.yml
- filename: ko-io-bulk-api-openapi.yml
  format: yaml
  label: ko.io Bulk API
  slug: ko-io-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-bulk-api-openapi.yml
- filename: ko-io-congress-api-openapi.yml
  format: yaml
  label: ko.io Congress API
  slug: ko-io-congress-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-congress-api-openapi.yml
- filename: ko-io-crypto-api-openapi.yml
  format: yaml
  label: ko.io Crypto API
  slug: ko-io-crypto-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-crypto-api-openapi.yml
- filename: ko-io-dashboards-api-openapi.yml
  format: yaml
  label: ko.io Dashboards API
  slug: ko-io-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-dashboards-api-openapi.yml
- filename: ko-io-europe-api-openapi.yml
  format: yaml
  label: ko.io Europe API
  slug: ko-io-europe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-europe-api-openapi.yml
- filename: ko-io-filings-api-openapi.yml
  format: yaml
  label: ko.io Filings API
  slug: ko-io-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-filings-api-openapi.yml
- filename: ko-io-funds-api-openapi.yml
  format: yaml
  label: ko.io Funds API
  slug: ko-io-funds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-funds-api-openapi.yml
- filename: ko-io-government-contracts-api-openapi.yml
  format: yaml
  label: ko.io Government contracts API
  slug: ko-io-government-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-government-contracts-api-openapi.yml
- filename: ko-io-insiders-api-openapi.yml
  format: yaml
  label: ko.io Insiders API
  slug: ko-io-insiders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-insiders-api-openapi.yml
- filename: ko-io-institutions-api-openapi.yml
  format: yaml
  label: ko.io Institutions API
  slug: ko-io-institutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-institutions-api-openapi.yml
- filename: ko-io-macro-api-openapi.yml
  format: yaml
  label: ko.io Macro API
  slug: ko-io-macro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-macro-api-openapi.yml
- filename: ko-io-meta-api-openapi.yml
  format: yaml
  label: ko.io Meta API
  slug: ko-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-meta-api-openapi.yml
- filename: ko-io-research-api-openapi.yml
  format: yaml
  label: ko.io Research API
  slug: ko-io-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-research-api-openapi.yml
- filename: ko-io-search-api-openapi.yml
  format: yaml
  label: ko.io Search API
  slug: ko-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-search-api-openapi.yml
- filename: ko-io-sec-filings-api-openapi.yml
  format: yaml
  label: ko.io SEC Filings API
  slug: ko-io-sec-filings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-sec-filings-api-openapi.yml
- filename: ko-io-short-data-api-openapi.yml
  format: yaml
  label: ko.io Short Data API
  slug: ko-io-short-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-short-data-api-openapi.yml
- filename: ko-io-stocks-api-openapi.yml
  format: yaml
  label: ko.io Stocks API
  slug: ko-io-stocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ko-io/openapi/ko-io-stocks-api-openapi.yml
consequence_counts:
  physical: 1
  read: 132
  safety-critical: 2
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: ko.io Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/auth/logout
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/console/keys
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/stripe/create-checkout
operation_count: 142
overview: 'ko.io exposes 142 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 132 read, 7 write, 1 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ko.io
provider_slug: ko-io
slug: ko-io-agentic-access
source_filename: ko-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/ko-io-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 142\n  by_action_class:\n    connected: 132\n    acting: 10\n  by_consequence:\n    read: 132\n    write: 7\n    safety-critical: 2\n    physical: 1\n  human_in_the_loop_required: 2\noperations:\n- path: /api/v1/gov-contracts\n  method: get\n  operationId: govContractsFeedAction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gov-contracts/companies\n  method: get\n  operationId: govContractsCompany\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/gov-contracts/coverage\n  method: get\n  operationId: govContractsCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gov-contracts/{ticker}\n  method: get\n  operationId: govContractsSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gov-contracts/{ticker}/transactions\n  method: get\n  operationId: govContractsAction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health\n  method: get\n  operationId: get_health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health/live\n \
  \ method: get\n  operationId: get_health_live\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/health/ready\n  method: get\n  operationId: get_health_ready\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/search\n  method: get\n  operationId: get_v1_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/institutions\n  method: get\n  operationId: get_v1_institutions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/institutions/{cik}\n  method: get\n  operationId: get_v1_institutions_cik\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/institutions/{cik}/similar\n  method: get\n  operationId: get_v1_institutions_cik_similar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/institutions/{cik}/family-context\n  method: get\n  operationId: get_v1_institutions_cik_family-context\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/institutions/aum/{cik}\n  method: get\n  operationId: get_v1_institutions_aum_cik\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/institutions/portfolio-history/{cik}\n  method: get\n  operationId: get_v1_institutions_portfolio-history_cik\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/institution-activity/{cik}\n  method: get\n  operationId: get_v1_institution-activity_cik\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/institution-entities/{cik}\n  method: get\n  operationId: get_v1_institution-entities_cik\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/holdings/{cik}\n  method: get\n  operationId: get_v1_holdings_cik\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/family/{slug}\n  method: get\n  operationId: get_v1_family_slug\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/family/{slug}/holdings\n  method: get\n  operationId: get_v1_family_slug_holdings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/people\n  method: get\n  operationId: get_v1_people\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/people/{person}\n  method: get\n  operationId: get_v1_people_person\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/institutions/{cik}/report.pdf\n  method: get\n  operationId: get_v1_institutions_cik_report.pdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/institutions/{cik}/report/share\n  method: get\n  operationId: get_v1_institutions_cik_report_share\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/institutions/{cik}/holdings/{ticker}/report.pdf\n  method: get\n  operationId: get_v1_institutions_cik_holdings_ticker_report.pdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/institutions/{cik}/holdings/{ticker}/report/share\n  method: get\n  operationId: get_v1_institutions_cik_holdings_ticker_report_share\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies\n  method: get\n  operationId: get_v1_companies\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/companies/{ticker}\n  method: get\n  operationId: get_v1_companies_ticker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stocks\n  method: get\n  operationId: get_v1_stocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stocks/{ticker}\n  method: get\n  operationId: get_v1_stocks_ticker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stocks/{ticker}/financials\n  method: get\n  operationId: get_v1_stocks_ticker_financials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /api/v1/stocks/{ticker}/financials/historical\n  method: get\n  operationId: get_v1_stocks_ticker_financials_historical\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stock-price/{ticker}\n  method: get\n  operationId: get_v1_stock-price_ticker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stock-holders/{ticker}\n  method: get\n  operationId: get_v1_stock-holders_ticker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stock-holders/{ticker}/history\n  method: get\n  operationId: get_v1_stock-holders_ticker_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stock-transactions/{ticker}/{cik}\n  method: get\n  operationId: get_v1_stock-transactions_ticker_cik\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/congress-trades\n  method: get\n  operationId: get_v1_congress-trades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/congress-trades/{member}\n  method: get\n  operationId: get_v1_congress-trades_member\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/congress-trades/dashboard\n  method: get\n  operationId: get_v1_congress-trades_dashboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/congress-trades/performance/{member}\n  method: get\n  operationId: get_v1_congress-trades_performance_member\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/congress-trades/stock/{ticker}\n  method: get\n  operationId: get_v1_congress-trades_stock_ticker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insider-trades\n  method: get\n  operationId: get_v1_insider-trades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insider-trades/summary\n  method: get\n  operationId: get_v1_insider-trades_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insider/{cik}\n  method: get\n  operationId: get_v1_insider_cik\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insider/{cik}/transactions\n  method: get\n  operationId: get_v1_insider_cik_transactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insider/{cik}/stock/{ticker}\n  method: get\n  operationId: get_v1_insider_cik_stock_ticker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/insider/by-company/{ticker}\n  method: get\n  operationId: get_v1_insider_by-company_ticker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/executive-trades/{ticker}\n  method: get\n  operationId: get_v1_executive-trades_ticker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/exec-compensation\n  method: get\n  operationId: get_v1_exec-compensation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/form144-notices\n  method: get\n  operationId: get_v1_form144-notices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/form144-notices/{ticker}\n  method: get\n  operationId: get_v1_form144-notices_ticker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/form144-notices/insider/{cik}\n  method: get\n  operationId: get_v1_form144-notices_insider_cik\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/crypto/institutional-holders\n  method: get\n  operationId: get_v1_crypto_institutional-holders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/crypto/exposure-summary\n  method: get\n  operationId: get_v1_crypto_exposure-summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/crypto/holder/{cik}\n  method: get\n  operationId: get_v1_crypto_holder_cik\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/dashboard/metrics\n  method: get\n  operationId: get_v1_dashboard_metrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/dashboard/trends\n  method: get\n  operationId: get_v1_dashboard_trends\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research/ticker/{ticker}\n  method: get\n  operationId: get_v1_research_ticker_ticker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research/ticker/{ticker}/history\n  method: get\n  operationId: get_v1_research_ticker_ticker_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/research/ticker/{ticker}/context\n  method: get\n  operationId: get_v1_research_ticker_ticker_context\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research/manager/{entity}\n  method: get\n  operationId: get_v1_research_manager_entity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research/manager/{entity}/history\n  method: get\n  operationId: get_v1_research_manager_entity_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research/managers/compare\n  method: get\n  operationId: get_v1_research_managers_compare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/research/cohorts\n  method: get\n  operationId: get_v1_research_cohorts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research/insider-signals\n  method: get\n  operationId: get_v1_research_insider-signals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research/insider-signals/lines\n  method: get\n  operationId: get_v1_research_insider-signals_lines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research/short-stress\n  method: get\n  operationId: get_v1_research_short-stress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /api/v1/research/funds/{ticker}\n  method: get\n  operationId: get_v1_research_funds_ticker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research/inbox\n  method: get\n  operationId: get_v1_research_inbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research/inbox/13f\n  method: get\n  operationId: get_v1_research_inbox_13f\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research/gurus\n  method: get\n  operationId: get_v1_research_gurus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research/congress-lag\n\
  \  method: get\n  operationId: get_v1_research_congress-lag\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research/institutions\n  method: get\n  operationId: get_v1_research_institutions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research/consensus\n  method: get\n  operationId: get_v1_research_consensus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research/insider-clusters\n  method: get\n  operationId: get_v1_research_insider-clusters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research/filing-season\n  method: get\n\
  \  operationId: get_v1_research_filing-season\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research/moves\n  method: get\n  operationId: get_v1_research_moves\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research/portfolio/{cik}\n  method: get\n  operationId: get_v1_research_portfolio_cik\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research/portfolio/{cik}/quarters\n  method: get\n  operationId: get_v1_research_portfolio_cik_quarters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/research/stock-gurus/{ticker}\n  method: get\n\
  \  operationId: get_v1_research_stock-gurus_ticker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/data-freshness\n  method: get\n  operationId: get_v1_data-freshness\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/data-status\n  method: get\n  operationId: get_v1_data-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/eu/markets\n  method: get\n  operationId: get_v1_eu_markets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/eu/{country}/insider-dealings\n  method: get\n  operationId: get_v1_eu_country_insider_dealings\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/eu/{country}/major-holdings\n  method: get\n  operationId: get_v1_eu_country_major_holdings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/eu/{country}/short-positions\n  method: get\n  operationId: get_v1_eu_country_short_positions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/eu/{country}/annual-reports\n  method: get\n  operationId: get_v1_eu_country_annual_reports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/eu/{country}/issuers/{issuer}\n  method: get\n  operationId: get_v1_eu_country_issuers_issuer\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/eu/summary\n  method: get\n  operationId: get_v1_eu_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/eu/feed\n  method: get\n  operationId: get_v1_eu_feed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/eu/{country}/summary\n  method: get\n  operationId: get_v1_eu_country_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/eu/{country}/issuers\n  method: get\n  operationId: get_v1_eu_country_issuers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/eu/{country}/issuers/{issuer}/summary\n  method: get\n  operationId: get_v1_eu_country_issuers_issuer_summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/eu/{country}/major-holdings/history\n  method: get\n  operationId: get_v1_eu_country_major-holdings_history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/eu/{country}/notices/{record_id}\n  method: get\n  operationId: get_v1_eu_country_notices_record_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nport-funds\n  method: get\n  operationId: get_v1_nport-funds\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/nport-holdings\n  method: get\n  operationId: get_v1_nport-holdings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reg-sho-threshold\n  method: get\n  operationId: get_v1_reg-sho-threshold\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sec/ftd\n  method: get\n  operationId: get_v1_sec_ftd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/filings/{cik}\n  method: get\n  operationId: get_v1_filings_cik\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/filings/{cik}/{accession}\n  method: get\n  operationId: get_v1_filings_cik_accession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/filings/{cik}/{accession}/file\n  method: get\n  operationId: get_v1_filings_cik_accession_file\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/filings/{cik}/{accession}/asset\n  method: get\n  operationId: get_v1_filings_cik_accession_asset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/filings/{cik}/{accession}/share\n  method: get\n  operationId: get_v1_filings_cik_accession_share\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/treasury/yields\n  method: get\n  operationId: get_v1_treasury_yields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/treasury/debt\n  method: get\n  operationId: get_v1_treasury_debt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/treasury/auctions\n  method: get\n  operationId: get_v1_treasury_auctions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fed/rates\n  method: get\n  operationId: get_v1_fed_rates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fed/balance-sheet\n  method:\
  \ get\n  operationId: get_v1_fed_balance-sheet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fed/bank-credit\n  method: get\n  operationId: get_v1_fed_bank-credit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/economic/indicators\n  method: get\n  operationId: get_v1_economic_indicators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/cftc/positions\n  method: get\n  operationId: get_v1_cftc_positions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/energy/eia\n  method: get\n  operationId: get_v1_energy_eia\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fdic/banks\n  method: get\n  operationId: get_v1_fdic_banks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fdic/failures\n  method: get\n  operationId: get_v1_fdic_failures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/fdic/financials\n  method: get\n  operationId: get_v1_fdic_financials\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stress/ofr\n  method: get\n  operationId: get_v1_stress_ofr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /api/v1/bonds/series\n  method: get\n  operationId: get_v1_bonds_series\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bonds/observations\n  method: get\n  operationId: get_v1_bonds_observations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bonds/move-index\n  method: get\n  operationId: get_v1_bonds_move-index\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sec/13dg\n  method: get\n  operationId: get_v1_sec_13dg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sec/form-d\n  method: get\n  operationId:\
  \ get_v1_sec_form-d\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sec/buybacks\n  method: get\n  operationId: get_v1_sec_buybacks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sec/material-events\n  method: get\n  operationId: get_v1_sec_material-events\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/sec/mgmt-changes\n  method: get\n  operationId: get_v1_sec_mgmt-changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bulk/export\n  method: get\n  operationId: get_v1_bulk_export\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/favorites\n  method: get\n  operationId: get_v1_favorites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/me\n  method: get\n  operationId: get_auth_me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/register\n  method: post\n  operationId: post_auth_register\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/login\n  method: post\n  operationId: post_auth_login\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/google\n  method: post\n  operationId: post_auth_google\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/logout\n  method: post\n  operationId: post_auth_logout\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/auth/profile\n\
  \  method: put\n  operationId: put_auth_profile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/console/keys\n  method: get\n  operationId: get_console_keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/console/keys\n  method: post\n  operationId: post_console_keys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (33 KB total) ---\n# Full source: https://artifacts.apis.io/ko-io/agentic-access/ko-io-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/ko-io/agentic-access/ko-io-agentic-access.yml
summary_line: 142 operations · 10 acting · 2 human-in-the-loop
tags:
- Data
- Finance
- SEC
- Analytics
- Company
---
