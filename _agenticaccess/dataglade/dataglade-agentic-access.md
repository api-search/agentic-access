---
acting_count: 0
action_class_counts:
  connected: 19
api_specs:
- filename: dataglade-equities-api-openapi.yml
  format: yaml
  label: Dataglade Equities API
  slug: dataglade-equities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataglade/openapi/dataglade-equities-api-openapi.yml
- filename: dataglade-holdings-api-openapi.yml
  format: yaml
  label: Dataglade Holdings API
  slug: dataglade-holdings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataglade/openapi/dataglade-holdings-api-openapi.yml
- filename: dataglade-status-api-openapi.yml
  format: yaml
  label: Dataglade Status API
  slug: dataglade-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataglade/openapi/dataglade-status-api-openapi.yml
- filename: dataglade-yields-api-openapi.yml
  format: yaml
  label: Dataglade Yields API
  slug: dataglade-yields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dataglade/openapi/dataglade-yields-api-openapi.yml
consequence_counts:
  read: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Dataglade Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 19
overview: 'Dataglade exposes 19 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Dataglade
provider_slug: dataglade
slug: dataglade-agentic-access
source_filename: dataglade-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/dataglade-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 19\n  by_action_class:\n    connected: 19\n  by_consequence:\n    read: 19\n  human_in_the_loop_required: 0\noperations:\n- path: /equity/{symbol}/quote\n  method: get\n  operationId: Get_latest_quote_equity__symbol__quote_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /equity/{symbol}/prices\n  method: get\n  operationId: Get_symbol_prices_equity__symbol__prices_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /equity/{symbol}/fundamentals/{statement}\n  method: get\n  operationId: Fundamentals_equity__symbol__fundamentals__statement__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /equity/{symbol}/earnings\n  method: get\n  operationId: Get_earnings_equity__symbol__earnings_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /equity/{symbol}/analysis\n  method: get\n  operationId: Get_segment_KPIs_equity__symbol__analysis_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /equity/{symbol}/transcripts\n  method: get\n  operationId: List_transcripts_equity__symbol__transcripts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /equity/{symbol}/transcripts/latest\n  method: get\n  operationId: Get_latest_transcript_equity__symbol__transcripts_latest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /equity/{symbol}/transcripts/{period}\n  method: get\n  operationId: Get_transcript_equity__symbol__transcripts__period__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /equity/{symbol}/owners\n  method: get\n  operationId: Get_owners_equity__symbol__owners_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /equity/{symbol}/etf_holdings\n  method: get\n  operationId: Get_ETF_holdings_equity__symbol__etf_holdings_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /equity/{symbol}/etf_debt_holdings\n  method: get\n  operationId: Get_ETF_debt_holdings_equity__symbol__etf_debt_holdings_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /equity/{symbol}/etf_holders\n  method: get\n  operationId: Get_ETF_holders_equity__symbol__etf_holders_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /equity/{symbol}/insider-trades\n  method: get\n  operationId: Insider_Trades_equity__symbol__insider_trades_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /yields/treasury/{ttm}\n  method:\
  \ get\n  operationId: get_treasury_yields_yields_treasury__ttm__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /yields/treasury\n  method: get\n  operationId: get_all_treasury_yields_yields_treasury_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /yields/sofr\n  method: get\n  operationId: get_all_sofr_rates_yields_sofr_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /yields/term-sofr/{terms}\n  method: get\n  operationId: get_term_sofr_rates_yields_term_sofr__terms__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /yields/term-sofr\n  method: get\n\
  \  operationId: get_all_term_sofr_rates_yields_term_sofr_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: Check_API_status__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/dataglade/agentic-access/dataglade-agentic-access.yml
summary_line: 19 operations
tags:
- Company
- Financial Data
- Market Data
- Equities
- Fundamentals
- Earnings
- Artificial Intelligence
- Investment Research
---
