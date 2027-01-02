---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 35
api_specs:
- filename: hg-insights-catalog-api-openapi.yml
  format: yaml
  label: HG Insights Catalog API
  slug: hg-insights-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-catalog-api-openapi.yml
- filename: hg-insights-companies-api-openapi.yml
  format: yaml
  label: HG Insights Companies API
  slug: hg-insights-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-companies-api-openapi.yml
- filename: hg-insights-contacts-api-openapi.yml
  format: yaml
  label: HG Insights Contacts API
  slug: hg-insights-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-contacts-api-openapi.yml
- filename: hg-insights-contracts-api-openapi.yml
  format: yaml
  label: HG Insights Contracts API
  slug: hg-insights-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-contracts-api-openapi.yml
- filename: hg-insights-credits-api-openapi.yml
  format: yaml
  label: HG Insights Credits API
  slug: hg-insights-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-credits-api-openapi.yml
- filename: hg-insights-industries-api-openapi.yml
  format: yaml
  label: HG Insights Industries API
  slug: hg-insights-industries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-industries-api-openapi.yml
- filename: hg-insights-intent-api-openapi.yml
  format: yaml
  label: HG Insights Intent API
  slug: hg-insights-intent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-intent-api-openapi.yml
- filename: hg-insights-mentions-api-openapi.yml
  format: yaml
  label: HG Insights Mentions API
  slug: hg-insights-mentions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-mentions-api-openapi.yml
- filename: hg-insights-products-api-openapi.yml
  format: yaml
  label: HG Insights Products API
  slug: hg-insights-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-products-api-openapi.yml
- filename: hg-insights-scoring-api-openapi.yml
  format: yaml
  label: HG Insights Scoring API
  slug: hg-insights-scoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-scoring-api-openapi.yml
- filename: hg-insights-time-series-api-openapi.yml
  format: yaml
  label: HG Insights Time Series API
  slug: hg-insights-time-series-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hg-insights/openapi/hg-insights-time-series-api-openapi.yml
consequence_counts:
  read: 35
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: HG Insights Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 41
overview: 'HG Insights exposes 41 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 35 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HG Insights
provider_slug: hg-insights
slug: hg-insights-agentic-access
source_filename: hg-insights-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-03'\nmethod: generated\nsource: openapi/hg-insights-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 41\n  by_action_class:\n    connected: 35\n    acting: 6\n  by_consequence:\n    read: 35\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /data-api/v2/catalog/intent_buyers_journey\n  method: get\n  operationId: v2_list_intent_buyers_journey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/contracts/search\n  method: post\n  operationId: search_contracts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /data-api/v2/intent/enrich/estimate\n  method: post\n  operationId: intent_enrich_estimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/companies/match\n  method: post\n  operationId: match_companies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data-api/v2/products/attributes/search\n  method: post\n  operationId: v2_search_product_attributes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/catalog/naics2012\n  method: get\n  operationId: v2_list_naics2012\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/companies/functional-areas/estimate\n  method: post\n  operationId: estimate_functional_areas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/catalog/vendors\n  method: get\n  operationId: v2_list_vendors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/intent/enrich\n  method: post\n  operationId: intent_enrich\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/catalog/job_functions\n  method: get\n  operationId: v2_list_job_functions\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/scoring/models\n  method: get\n  operationId: list_scoring_models_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/catalog/sicus1987\n  method: get\n  operationId: v2_list_sicus1987\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/contacts/enrich\n  method: post\n  operationId: enrich_contacts_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data-api/v2/companies/enrich\n  method: post\n  operationId: enrich_companies\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data-api/v2/catalog/intent_context_types\n  method: get\n  operationId: v2_list_intent_context_types\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/industries/search\n  method: get\n  operationId: v2_search_industries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/catalog/product_categories\n  method: get\n  operationId: v2_list_product_categories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /data-api/v2/catalog/states\n  method: get\n  operationId: v2_list_states\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/catalog/industries\n  method: get\n  operationId: v2_list_industries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/companies/score\n  method: post\n  operationId: score_companies_v2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data-api/v2/companies/hierarchy/estimate\n  method: post\n  operationId: estimate_company_hierarchy\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/technographics/time-series\n  method: post\n  operationId: technographics_time_series\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/catalog/fai_departments\n  method: get\n  operationId: v2_list_fai_departments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/companies/enrich/estimate\n  method: post\n  operationId: estimate_companies_enrich\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/catalog/spend_categories\n  method: get\n  operationId: v2_list_spend_categories\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/products/search\n  method: post\n  operationId: v2_search_products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/companies/hierarchy\n  method: post\n  operationId: company_hierarchy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /data-api/v2/credits\n  method: get\n  operationId: get_credits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/catalog/countries\n  method: get\n  operationId:\
  \ v2_list_countries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/catalog/product_attributes\n  method: get\n  operationId: v2_list_product_attributes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/catalog/intent_topics\n  method: get\n  operationId: v2_list_intent_topics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/products/categories/search\n  method: post\n  operationId: v2_search_product_categories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/products/vendors/search\n  method: post\n  operationId: v2_search_vendors\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/contacts/enrich/estimate\n  method: post\n  operationId: estimate_contacts_enrich\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/contacts/search\n  method: post\n  operationId: search_contacts_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/companies/mentions/time-series\n  method: post\n  operationId: v2_mentions_time_series\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /data-api/v2/catalog/products\n  method: get\n  operationId: v2_list_products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/companies/functional-areas\n  method: post\n  operationId: get_functional_areas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/companies/search\n  method: post\n  operationId: search_companies_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/catalog/job_seniorities\n  method: get\n  operationId: v2_list_job_seniorities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data-api/v2/contracts/search/estimate\n\
  \  method: post\n  operationId: estimate_contract_search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/hg-insights/agentic-access/hg-insights-agentic-access.yml
summary_line: 41 operations · 6 acting
tags:
- Company
- B2B
- Data
- Intelligence
- Marketing
---
