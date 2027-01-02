---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 26
api_specs:
- filename: semantic-visions-s-r-o-insights-entities-api-openapi.yml
  format: yaml
  label: Semantic Visions s.r.o Insights - Entities API
  slug: semantic-visions-s-r-o-insights-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semantic-visions-s-r-o/openapi/semantic-visions-s-r-o-insights-entities-api-openapi.yml
- filename: semantic-visions-s-r-o-insights-entities-details-api-openapi.yml
  format: yaml
  label: Semantic Visions s.r.o Insights - Entities Details API
  slug: semantic-visions-s-r-o-insights-entities-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semantic-visions-s-r-o/openapi/semantic-visions-s-r-o-insights-entities-details-api-openapi.yml
- filename: semantic-visions-s-r-o-insights-enumerations-api-openapi.yml
  format: yaml
  label: Semantic Visions s.r.o Insights - Enumerations API
  slug: semantic-visions-s-r-o-insights-enumerations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semantic-visions-s-r-o/openapi/semantic-visions-s-r-o-insights-enumerations-api-openapi.yml
- filename: semantic-visions-s-r-o-insights-search-api-openapi.yml
  format: yaml
  label: Semantic Visions s.r.o Insights - Search API
  slug: semantic-visions-s-r-o-insights-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semantic-visions-s-r-o/openapi/semantic-visions-s-r-o-insights-search-api-openapi.yml
- filename: semantic-visions-s-r-o-watchlists-projects-api-openapi.yml
  format: yaml
  label: Semantic Visions s.r.o Watchlists - Projects API
  slug: semantic-visions-s-r-o-watchlists-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semantic-visions-s-r-o/openapi/semantic-visions-s-r-o-watchlists-projects-api-openapi.yml
- filename: semantic-visions-s-r-o-watchlists-requests-api-openapi.yml
  format: yaml
  label: Semantic Visions s.r.o Watchlists - Requests API
  slug: semantic-visions-s-r-o-watchlists-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semantic-visions-s-r-o/openapi/semantic-visions-s-r-o-watchlists-requests-api-openapi.yml
- filename: semantic-visions-s-r-o-watchlists-results-api-openapi.yml
  format: yaml
  label: Semantic Visions s.r.o Watchlists - Results API
  slug: semantic-visions-s-r-o-watchlists-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/semantic-visions-s-r-o/openapi/semantic-visions-s-r-o-watchlists-results-api-openapi.yml
consequence_counts:
  read: 26
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Semantic Visions s.r.o Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 29
overview: 'Semantic Visions s.r.o exposes 29 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Semantic Visions s.r.o
provider_slug: semantic-visions-s-r-o
slug: semantic-visions-s-r-o-agentic-access
source_filename: semantic-visions-s-r-o-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-30'\nmethod: generated\nsource: openapi/semantic-visions-s-r-o-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    connected: 26\n    acting: 3\n  by_consequence:\n    read: 26\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /watchlists/v1/monitoring/results/scenarios/{watchlist_id}/{batch_time}\n  method: get\n  operationId: get_monitoring_batch_watchlists_v1_monitoring_results_scenarios__watchlist_id___batch_time__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watchlists/v1/screening/results/scenarios/{screening_id}\n  method: get\n  operationId: get_screening_results_watchlists_v1_screening_results_scenarios__screening_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watchlists/v1/monitoring/results/articles/{watchlist_id}/{batch_time}\n  method: get\n  operationId: get_monitoring_articles_watchlists_v1_monitoring_results_articles__watchlist_id___batch_time__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watchlists/v1/screening/results/articles/{screening_id}\n  method: get\n  operationId: get_screening_articles_watchlists_v1_screening_results_articles__screening_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watchlists/v1/screening/results_status/{screening_id}\n  method: get\n  operationId: get_screening_results_status_watchlists_v1_screening_results_status__screening_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watchlists/v1/monitoring/results_status/{watchlist_id}/{batch_time}\n  method: get\n  operationId: get_monitoring_results_status_watchlists_v1_monitoring_results_status__watchlist_id___batch_time__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watchlists/v1/project_configuration\n  method: get\n  operationId: get_project_configuration_watchlists_v1_project_configuration_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watchlists/v1/screening/{watchlist_id}\n  method: post\n  operationId: submit_screening_watchlist_watchlists_v1_screening__watchlist_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watchlists/v1/screening/watchlist_status/{screening_id}\n  method: get\n  operationId: get_screening_status_watchlists_v1_screening_watchlist_status__screening_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watchlists/v1/monitoring/{watchlist_id}\n  method: post\n  operationId: submit_monitoring_watchlist_watchlists_v1_monitoring__watchlist_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watchlists/v1/monitoring/{watchlist_id}/entities\n\
  \  method: delete\n  operationId: delete_monitoring_entities_watchlists_v1_monitoring__watchlist_id__entities_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /watchlists/v1/monitoring/{watchlist_id}/entities\n  method: get\n  operationId: get_monitoring_entities_watchlists_v1_monitoring__watchlist_id__entities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /watchlists/v1/monitoring/request_status/{monitoring_request_id}\n  method: get\n  operationId: get_monitoring_status_watchlists_v1_monitoring_request_status__monitoring_request_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/v1/entity_types\n  method: get\n  operationId: entity_types_insights_v1_entity_types_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/v1/impact_types\n  method: get\n  operationId: impact_types_insights_v1_impact_types_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/v1/event_categories\n  method: get\n  operationId: event_categories_insights_v1_event_categories_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/v1/event_types\n  method: get\n  operationId: event_types_insights_v1_event_types_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/v1/event_types_for_entity_type\n  method: get\n  operationId: event_types_for_entity_type_insights_v1_event_types_for_entity_type_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/v1/event_types_tree\n  method: get\n  operationId: event_types_tree_insights_v1_event_types_tree_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/v1/languages\n  method: get\n  operationId: languages_insights_v1_languages_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/v1/industries\n  method: get\n  operationId: industries_entities_v1_industries_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/v1/commodities\n  method: get\n  operationId: commodities_entities_v1_commodities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/v1/locations\n  method: get\n  operationId: regions_entities_v1_locations_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/v1/legal_entities\n  method: get\n  operationId: companies_entities_v1_legal_entities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/v1/companies\n  method: get\n  operationId: brands_entities_v1_companies_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/v1/companies/details\n  method: get\n  operationId: company_details_entities_v1_companies_details_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/v1/search_event\n  method: post\n  operationId: search_insights_v1_search_event_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/v1/search_summary\n  method: post\n  operationId: search_summary_insights_v1_search_summary_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /insights/v1/supply_chain\n  method: get\n  operationId: get_supply_chain_insights_v1_supply_chain_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/semantic-visions-s-r-o/agentic-access/semantic-visions-s-r-o-agentic-access.yml
summary_line: 29 operations · 3 acting
tags:
- Risk Intelligence
- Open Source Intelligence
- Supply Chain Mapping
- AML/KYC
- Market Intelligence
- Compliance
---
