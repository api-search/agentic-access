---
acting_count: 0
action_class_counts:
  connected: 12
api_specs:
- filename: foretak-dev-companies-api-openapi.yml
  format: yaml
  label: Foretak.dev Companies API
  slug: foretak-dev-companies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foretak-dev/openapi/foretak-dev-companies-api-openapi.yml
- filename: foretak-dev-meta-api-openapi.yml
  format: yaml
  label: Foretak.dev Meta API
  slug: foretak-dev-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foretak-dev/openapi/foretak-dev-meta-api-openapi.yml
consequence_counts:
  read: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Foretak.dev Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Foretak.dev exposes 12 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Foretak.dev
provider_slug: foretak-dev
slug: foretak-dev-agentic-access
source_filename: foretak-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-08'\nmethod: generated\nsource: openapi/foretak-dev-openapi.json, openapi/foretak-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 12\n  by_consequence:\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/countries\n  method: get\n  operationId: get_countries_v1_countries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{country}/company/{id}\n\
  \  method: get\n  operationId: get_company_v1__country__company__id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{country}/search\n  method: get\n  operationId: search_companies_v1__country__search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{country}/company/{id}/deadlines\n  method: get\n  operationId: get_deadlines_v1__country__company__id__deadlines_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{country}/validate/{id}\n  method: get\n  operationId: validate_id_v1__country__validate__id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/countries\n  method: get\n  operationId: get_countries_v1_countries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{country}/company/{id}\n  method: get\n  operationId: get_company_v1__country__company__id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{country}/search\n  method: get\n  operationId: search_companies_v1__country__search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{country}/company/{id}/deadlines\n  method:\
  \ get\n  operationId: get_deadlines_v1__country__company__id__deadlines_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{country}/validate/{id}\n  method: get\n  operationId: validate_id_v1__country__validate__id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/foretak-dev/agentic-access/foretak-dev-agentic-access.yml
summary_line: 12 operations
tags:
- Company
- Registry
- Norway
- United Kingdom
- Sweden
---
