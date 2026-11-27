---
acting_count: 0
action_class_counts:
  connected: 16
api_specs:
- filename: multyplylabs-com-aggregate-api-openapi.yml
  format: yaml
  label: Multyply Labs Aggregate API
  slug: multyplylabs-com-aggregate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multyplylabs-com/openapi/multyplylabs-com-aggregate-api-openapi.yml
- filename: multyplylabs-com-catalog-api-openapi.yml
  format: yaml
  label: Multyply Labs Catalog API
  slug: multyplylabs-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multyplylabs-com/openapi/multyplylabs-com-catalog-api-openapi.yml
- filename: multyplylabs-com-company-api-openapi.yml
  format: yaml
  label: Multyply Labs Company API
  slug: multyplylabs-com-company-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multyplylabs-com/openapi/multyplylabs-com-company-api-openapi.yml
- filename: multyplylabs-com-compare-api-openapi.yml
  format: yaml
  label: Multyply Labs Compare API
  slug: multyplylabs-com-compare-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multyplylabs-com/openapi/multyplylabs-com-compare-api-openapi.yml
- filename: multyplylabs-com-health-api-openapi.yml
  format: yaml
  label: Multyply Labs Health API
  slug: multyplylabs-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multyplylabs-com/openapi/multyplylabs-com-health-api-openapi.yml
- filename: multyplylabs-com-insight-api-openapi.yml
  format: yaml
  label: Multyply Labs Insight API
  slug: multyplylabs-com-insight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multyplylabs-com/openapi/multyplylabs-com-insight-api-openapi.yml
- filename: multyplylabs-com-insights-api-openapi.yml
  format: yaml
  label: Multyply Labs Insights API
  slug: multyplylabs-com-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multyplylabs-com/openapi/multyplylabs-com-insights-api-openapi.yml
- filename: multyplylabs-com-screen-api-openapi.yml
  format: yaml
  label: Multyply Labs Screen API
  slug: multyplylabs-com-screen-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multyplylabs-com/openapi/multyplylabs-com-screen-api-openapi.yml
- filename: multyplylabs-com-spotlight-api-openapi.yml
  format: yaml
  label: Multyply Labs Spotlight API
  slug: multyplylabs-com-spotlight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/multyplylabs-com/openapi/multyplylabs-com-spotlight-api-openapi.yml
consequence_counts:
  read: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Multyply Labs Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'Multyply Labs exposes 16 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Multyply Labs
provider_slug: multyplylabs-com
slug: multyplylabs-com-agentic-access
source_filename: multyplylabs-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/multyplylabs-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 16\n  by_consequence:\n    read: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog\n  method: get\n  operationId: catalog_catalog_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/lookup\n  method: get\n  operationId: company_lookup_company_lookup_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/{cik}/facts\n  method: get\n  operationId: get_facts_company__cik__facts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/{cik}/financials\n  method: get\n  operationId: get_financials_company__cik__financials_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/{cik}/filings\n  method: get\n  operationId: get_filings_company__cik__filings_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/{cik}/signal\n  method: get\n  operationId: get_signal_company__cik__signal_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /aggregate/{metric}\n  method: get\n  operationId: get_aggregate_aggregate__metric__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screen\n  method: get\n  operationId: get_screen_screen_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /compare/{cik}\n  method: get\n  operationId: get_compare_compare__cik__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/{cik}/insider\n  method: get\n  operationId: get_insider_company__cik__insider_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/{cik}/institutional\n  method: get\n  operationId: get_institutional_company__cik__institutional_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/{cik}/short\n  method: get\n  operationId: get_short_company__cik__short_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /spotlight\n  method: get\n  operationId: spotlight_spotlight_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights\n  method: get\n  operationId: list_insights_insights_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /insight/{name}\n  method: get\n  operationId: get_insight_insight__name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/multyplylabs-com/agentic-access/multyplylabs-com-agentic-access.yml
summary_line: 16 operations
tags:
- Education
- College Counseling
- SEC Data
- Public Data
- Agents
- Financial Data
---
