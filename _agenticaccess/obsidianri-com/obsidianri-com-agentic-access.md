---
acting_count: 0
action_class_counts:
  connected: 36
api_specs:
- filename: obsidianri-com-enforcement-api-openapi.yml
  format: yaml
  label: Obsidian Enforcement API
  slug: obsidianri-com-enforcement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsidianri-com/openapi/obsidianri-com-enforcement-api-openapi.yml
- filename: obsidianri-com-health-api-openapi.yml
  format: yaml
  label: Obsidian Health API
  slug: obsidianri-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsidianri-com/openapi/obsidianri-com-health-api-openapi.yml
- filename: obsidianri-com-monitoring-api-openapi.yml
  format: yaml
  label: Obsidian Monitoring API
  slug: obsidianri-com-monitoring-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsidianri-com/openapi/obsidianri-com-monitoring-api-openapi.yml
- filename: obsidianri-com-news-api-openapi.yml
  format: yaml
  label: Obsidian News API
  slug: obsidianri-com-news-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsidianri-com/openapi/obsidianri-com-news-api-openapi.yml
- filename: obsidianri-com-reference-api-openapi.yml
  format: yaml
  label: Obsidian Reference API
  slug: obsidianri-com-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsidianri-com/openapi/obsidianri-com-reference-api-openapi.yml
- filename: obsidianri-com-regulatory-api-openapi.yml
  format: yaml
  label: Obsidian Regulatory API
  slug: obsidianri-com-regulatory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsidianri-com/openapi/obsidianri-com-regulatory-api-openapi.yml
- filename: obsidianri-com-standards-api-openapi.yml
  format: yaml
  label: Obsidian Standards API
  slug: obsidianri-com-standards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obsidianri-com/openapi/obsidianri-com-standards-api-openapi.yml
consequence_counts:
  read: 36
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Obsidian Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 36
overview: 'Obsidian exposes 36 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 36 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Obsidian
provider_slug: obsidianri-com
slug: obsidianri-com-agentic-access
source_filename: obsidianri-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/obsidianri-com-openapi.json, openapi/openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    connected: 36\n  by_consequence:\n    read: 36\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/news\n  method: get\n  operationId: list_news_v1_news_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news/search\n  method: get\n  operationId: search_news_v1_news_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news/latest\n\
  \  method: get\n  operationId: latest_news_v1_news_latest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news/stats\n  method: get\n  operationId: news_stats_v1_news_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news/{news_id}\n  method: get\n  operationId: get_news_v1_news__news_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/industries\n  method: get\n  operationId: list_industries_v1_industries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/industries/{industry_id}\n  method: get\n  operationId: get_industry_v1_industries__industry_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/frameworks\n  method: get\n  operationId: list_frameworks_v1_frameworks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources\n  method: get\n  operationId: list_sources_v1_sources_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources/{source_id}\n  method: get\n  operationId: get_source_v1_sources__source_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/countries\n  method: get\n  operationId: list_countries_v1_countries_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/regulatory/search\n  method: get\n  operationId: regulatory_search_v1_regulatory_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/enforcement/search\n  method: get\n  operationId: enforcement_search_v1_enforcement_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/standards/search\n  method: get\n  operationId: standards_search_v1_standards_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/monitoring/news\n  method: get\n  operationId: monitoring_news_v1_monitoring_news_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/monitoring/watches\n  method: get\n  operationId: monitoring_watches_v1_monitoring_watches_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news\n  method: get\n  operationId: list_news_v1_news_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news/search\n  method: get\n\
  \  operationId: search_news_v1_news_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news/latest\n  method: get\n  operationId: latest_news_v1_news_latest_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news/stats\n  method: get\n  operationId: news_stats_v1_news_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/news/{news_id}\n  method: get\n  operationId: get_news_v1_news__news_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/industries\n  method: get\n  operationId: list_industries_v1_industries_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/industries/{industry_id}\n  method: get\n  operationId: get_industry_v1_industries__industry_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/frameworks\n  method: get\n  operationId: list_frameworks_v1_frameworks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources\n  method: get\n  operationId: list_sources_v1_sources_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources/{source_id}\n  method: get\n  operationId: get_source_v1_sources__source_id__get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/countries\n  method: get\n  operationId: list_countries_v1_countries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/regulatory/search\n  method: get\n  operationId: regulatory_search_v1_regulatory_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/enforcement/search\n  method: get\n  operationId: enforcement_search_v1_enforcement_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/standards/search\n  method: get\n  operationId: standards_search_v1_standards_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/monitoring/news\n  method: get\n  operationId: monitoring_news_v1_monitoring_news_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/monitoring/watches\n  method: get\n  operationId: monitoring_watches_v1_monitoring_watches_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/obsidianri-com/agentic-access/obsidianri-com-agentic-access.yml
summary_line: 36 operations
tags:
- Regulatory
- Intelligence
- Compliance
- Monitoring
- Mapping
---
