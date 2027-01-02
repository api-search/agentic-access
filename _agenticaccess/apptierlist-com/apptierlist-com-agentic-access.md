---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: apptierlist-com-apps-api-openapi.yml
  format: yaml
  label: AppTierList Apps API
  slug: apptierlist-com-apps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apptierlist-com/openapi/apptierlist-com-apps-api-openapi.yml
- filename: apptierlist-com-changes-api-openapi.yml
  format: yaml
  label: AppTierList Changes API
  slug: apptierlist-com-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apptierlist-com/openapi/apptierlist-com-changes-api-openapi.yml
- filename: apptierlist-com-lists-api-openapi.yml
  format: yaml
  label: AppTierList Lists API
  slug: apptierlist-com-lists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apptierlist-com/openapi/apptierlist-com-lists-api-openapi.yml
- filename: apptierlist-com-search-api-openapi.yml
  format: yaml
  label: AppTierList Search API
  slug: apptierlist-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apptierlist-com/openapi/apptierlist-com-search-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: AppTierList Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'AppTierList exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AppTierList
provider_slug: apptierlist-com
slug: apptierlist-com-agentic-access
source_filename: apptierlist-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: generated\nsource: openapi/apptierlist-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /lists\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /lists/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{key}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{key}/explain\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /apps/{key}/alternatives\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /changes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/apptierlist-com/agentic-access/apptierlist-com-agentic-access.yml
summary_line: 7 operations
tags:
- Company
- iOS
- Application
- Rankings
- Data
---
