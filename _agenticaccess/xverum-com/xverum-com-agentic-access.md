---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 5
api_specs:
- filename: xverum-com-companies-api-openapi.yml
  format: yaml
  label: Xverum Companies API
  slug: xverum-com-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xverum-com/openapi/xverum-com-companies-api-openapi.yml
- filename: xverum-com-lookup-api-openapi.yml
  format: yaml
  label: Xverum Lookup API
  slug: xverum-com-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xverum-com/openapi/xverum-com-lookup-api-openapi.yml
- filename: xverum-com-profiles-api-openapi.yml
  format: yaml
  label: Xverum Profiles API
  slug: xverum-com-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xverum-com/openapi/xverum-com-profiles-api-openapi.yml
- filename: xverum-com-search-api-openapi.yml
  format: yaml
  label: Xverum Search API
  slug: xverum-com-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xverum-com/openapi/xverum-com-search-api-openapi.yml
consequence_counts:
  read: 5
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Xverum Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Xverum exposes 7 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Xverum
provider_slug: xverum-com
slug: xverum-com-agentic-access
source_filename: xverum-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/xverum-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 2\n    connected: 5\n  by_consequence:\n    write: 2\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/search\n  method: post\n  operationId: v1_search_v1_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/profiles/{id}\n  method: get\n  operationId: v1_profile_v1_profiles__id__get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/profiles/{id}/job-change\n  method: get\n  operationId: v1_job_change_prediction_v1_profiles__id__job_change_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/profiles/{id}/email\n  method: get\n  operationId: v1_profile_email_v1_profiles__id__email_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/profiles/{id}/phone\n  method: get\n  operationId: v1_profile_phone_v1_profiles__id__phone_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lookup\n  method: post\n  operationId: v1_lookup_v1_lookup_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/companies/{company_id}\n  method: get\n  operationId: v1_company_v1_companies__company_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/xverum-com/agentic-access/xverum-com-agentic-access.yml
summary_line: 7 operations · 2 acting
tags:
- B2B Data
- Software-as-a-Service
- Artificial Intelligence
- Datasets
- Compliance
---
