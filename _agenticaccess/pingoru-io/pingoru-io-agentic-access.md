---
acting_count: 0
action_class_counts:
  connected: 10
api_specs:
- filename: pingoru-io-providers-api-openapi.yml
  format: yaml
  label: Pingoru Providers API
  slug: pingoru-io-providers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingoru-io/openapi/pingoru-io-providers-api-openapi.yml
- filename: pingoru-io-providers-recent-incidents-api-openapi.yml
  format: yaml
  label: Pingoru Providers Recent Incidents API
  slug: pingoru-io-providers-recent-incidents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingoru-io/openapi/pingoru-io-providers-recent-incidents-api-openapi.yml
- filename: pingoru-io-search-api-openapi.yml
  format: yaml
  label: Pingoru Search API
  slug: pingoru-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pingoru-io/openapi/pingoru-io-search-api-openapi.yml
consequence_counts:
  read: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Pingoru Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Pingoru exposes 10 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pingoru
provider_slug: pingoru-io
slug: pingoru-io-agentic-access
source_filename: pingoru-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/pingoru-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 10\n  by_consequence:\n    read: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /api/providers\n  method: get\n  operationId: list_providers_api_providers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/providers-recent-incidents\n  method: get\n  operationId: providers_recent_incidents_api_providers_recent_incidents_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/providers/{slug}\n  method: get\n  operationId: provider_detail_api_providers__slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/providers/{slug}/uptime\n  method: get\n  operationId: provider_uptime_api_providers__slug__uptime_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/providers/{slug}/components-uptime\n  method: get\n  operationId: provider_components_uptime_api_providers__slug__components_uptime_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/providers/{slug}/outage-history\n  method: get\n  operationId: provider_outage_history_api_providers__slug__outage_history_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/providers/{slug}/incidents/{incident_id}\n  method: get\n  operationId: provider_incident_detail_api_providers__slug__incidents__incident_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search/providers\n  method: get\n  operationId: search_providers_api_search_providers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search/count\n  method: get\n  operationId: provider_count_api_search_count_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/search/popular\n  method: get\n  operationId: popular_providers_api_search_popular_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pingoru-io/agentic-access/pingoru-io-agentic-access.yml
summary_line: 10 operations
tags:
- Company
- Status Pages
- Monitoring
- Incidents
- Uptime
- MCP
- Agents
- Software-as-a-Service
---
