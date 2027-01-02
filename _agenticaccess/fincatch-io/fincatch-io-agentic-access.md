---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 28
api_specs:
- filename: fincatch-io-account-api-openapi.yml
  format: yaml
  label: FinCatch Account API
  slug: fincatch-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-account-api-openapi.yml
- filename: fincatch-io-companies-api-openapi.yml
  format: yaml
  label: FinCatch Companies API
  slug: fincatch-io-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-companies-api-openapi.yml
- filename: fincatch-io-corpus-api-openapi.yml
  format: yaml
  label: FinCatch Corpus API
  slug: fincatch-io-corpus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-corpus-api-openapi.yml
- filename: fincatch-io-events-api-openapi.yml
  format: yaml
  label: FinCatch Events API
  slug: fincatch-io-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-events-api-openapi.yml
- filename: fincatch-io-graph-api-openapi.yml
  format: yaml
  label: FinCatch Graph API
  slug: fincatch-io-graph-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-graph-api-openapi.yml
- filename: fincatch-io-meta-api-openapi.yml
  format: yaml
  label: FinCatch Meta API
  slug: fincatch-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-meta-api-openapi.yml
- filename: fincatch-io-resolve-api-openapi.yml
  format: yaml
  label: FinCatch Resolve API
  slug: fincatch-io-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-resolve-api-openapi.yml
- filename: fincatch-io-scenarios-api-openapi.yml
  format: yaml
  label: FinCatch Scenarios API
  slug: fincatch-io-scenarios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-scenarios-api-openapi.yml
- filename: fincatch-io-search-api-openapi.yml
  format: yaml
  label: FinCatch Search API
  slug: fincatch-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-search-api-openapi.yml
- filename: fincatch-io-signals-api-openapi.yml
  format: yaml
  label: FinCatch Signals API
  slug: fincatch-io-signals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-signals-api-openapi.yml
- filename: fincatch-io-themes-api-openapi.yml
  format: yaml
  label: FinCatch Themes API
  slug: fincatch-io-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-themes-api-openapi.yml
- filename: fincatch-io-validation-api-openapi.yml
  format: yaml
  label: FinCatch Validation API
  slug: fincatch-io-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-validation-api-openapi.yml
- filename: fincatch-io-watchlist-api-openapi.yml
  format: yaml
  label: FinCatch Watchlist API
  slug: fincatch-io-watchlist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fincatch-io/openapi/fincatch-io-watchlist-api-openapi.yml
consequence_counts:
  read: 28
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FinCatch Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 36
overview: 'FinCatch exposes 36 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 28 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FinCatch
provider_slug: fincatch-io
slug: fincatch-io-agentic-access
source_filename: fincatch-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/fincatch-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    connected: 28\n    acting: 8\n  by_consequence:\n    read: 28\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/health\n  method: get\n  operationId: health_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/screen\n  method: post\n  operationId: screen_events_v1_events_screen_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/events\n  method: get\n  operationId: list_events_v1_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{event_id}\n  method: get\n  operationId: event_detail_v1_events__event_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{event_id}/evidence\n  method: get\n  operationId: event_evidence_v1_events__event_id__evidence_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{event_id}/chain\n  method: get\n  operationId: event_chain_v1_events__event_id__chain_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/operating-updates\n  method: get\n  operationId: operating_updates_v1_companies__ticker__operating_updates_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/compare\n  method: get\n  operationId: compare_companies_v1_companies_compare_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/brief\n  method: get\n  operationId: company_brief_v1_companies__ticker__brief_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}\n  method: get\n  operationId: company_v1_companies__ticker__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/relationships\n  method: get\n  operationId: relationships_v1_companies__ticker__relationships_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/exposures\n  method: get\n  operationId: exposures_v1_companies__ticker__exposures_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/corpus/coverage\n  method: get\n  operationId: coverage_v1_corpus_coverage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/corpus/search\n  method: post\n  operationId: search_v1_corpus_search_post\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/corpus/documents/search\n  method: post\n  operationId: documents_v1_corpus_documents_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/corpus/tables/search\n  method: post\n  operationId: tables_v1_corpus_tables_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/corpus/citations/verify\n  method: post\n  operationId: verify_v1_corpus_citations_verify_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/corpus/documents/{document_id}\n  method: get\n  operationId: document_v1_corpus_documents__document_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/corpus/documents/{document_id}/outline\n  method: get\n  operationId: outline_v1_corpus_documents__document_id__outline_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/corpus/documents/{document_id}/read\n  method: get\n  operationId: read_v1_corpus_documents__document_id__read_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/corpus/documents/{document_id}/tables/{table_id}\n  method: get\n  operationId: table_v1_corpus_documents__document_id__tables__table_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/corpus/citations/{citation_id}\n  method: get\n  operationId: citation_v1_corpus_citations__citation_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/filings\n  method: get\n  operationId: filings_v1_companies__ticker__filings_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/companies/{ticker}/transcripts\n  method: get\n  operationId: transcripts_v1_companies__ticker__transcripts_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/graph/templates\n  method: get\n  operationId: list_templates_v1_graph_templates_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/graph/query\n  method: post\n  operationId: graph_query_v1_graph_query_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/resolve\n  method: get\n  operationId: resolve_v1_resolve_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scenarios/impact\n\
  \  method: post\n  operationId: scenario_impact_v1_scenarios_impact_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/themes/radar\n  method: get\n  operationId: theme_radar_v1_themes_radar_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/watchlist/brief\n  method: post\n  operationId: watchlist_brief_v1_watchlist_brief_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/validate/claims\n  method:\
  \ post\n  operationId: claims_v1_validate_claims_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/signals/screen\n  method: get\n  operationId: screen_v1_signals_screen_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/signals/{ticker}\n  method: get\n  operationId: ticker_signals_v1_signals__ticker__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pairs\n  method: get\n  operationId: pairs_v1_pairs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/search/events\n  method: post\n  operationId: search_events_v1_search_events_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: usage_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fincatch-io/agentic-access/fincatch-io-agentic-access.yml
summary_line: 36 operations · 8 acting
tags:
- Company
- Financial Data
- Investment Research
- Knowledge Graph
- Market Intelligence
- MCP
- SEC Filings
- AI Agents
---
