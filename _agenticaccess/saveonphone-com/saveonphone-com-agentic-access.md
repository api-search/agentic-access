---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 6
api_specs:
- filename: saveonphone-com-articles-api-openapi.yml
  format: yaml
  label: SaveOnPhone Articles API
  slug: saveonphone-com-articles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saveonphone-com/openapi/saveonphone-com-articles-api-openapi.yml
- filename: saveonphone-com-carriers-api-openapi.yml
  format: yaml
  label: SaveOnPhone Carriers API
  slug: saveonphone-com-carriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saveonphone-com/openapi/saveonphone-com-carriers-api-openapi.yml
- filename: saveonphone-com-comparisons-api-openapi.yml
  format: yaml
  label: SaveOnPhone Comparisons API
  slug: saveonphone-com-comparisons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saveonphone-com/openapi/saveonphone-com-comparisons-api-openapi.yml
- filename: saveonphone-com-health-api-openapi.yml
  format: yaml
  label: SaveOnPhone Health API
  slug: saveonphone-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saveonphone-com/openapi/saveonphone-com-health-api-openapi.yml
- filename: saveonphone-com-plans-api-openapi.yml
  format: yaml
  label: SaveOnPhone Plans API
  slug: saveonphone-com-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/saveonphone-com/openapi/saveonphone-com-plans-api-openapi.yml
consequence_counts:
  read: 6
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SaveOnPhone Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'SaveOnPhone exposes 7 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SaveOnPhone
provider_slug: saveonphone-com
slug: saveonphone-com-agentic-access
source_filename: saveonphone-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/saveonphone-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 6\n    acting: 1\n  by_consequence:\n    read: 6\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/health\n  method: get\n  operationId: health_api_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/carriers\n  method: get\n  operationId: carriers_api_v1_carriers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/plans/search\n  method: post\n  operationId: search_api_v1_plans_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/plans/{plan_id}\n  method: get\n  operationId: details_api_v1_plans__plan_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/comparisons\n  method: post\n  operationId: compare_api_v1_comparisons_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/articles\n  method: get\n  operationId: articles_api_v1_articles_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/plans/{plan_id}/switching-guide\n  method: get\n  operationId: guide_api_v1_plans__plan_id__switching_guide_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/saveonphone-com/agentic-access/saveonphone-com-agentic-access.yml
summary_line: 7 operations · 1 acting
tags:
- Telecommunications
- Consumer
- Mobile
- Comparison
- US
---
