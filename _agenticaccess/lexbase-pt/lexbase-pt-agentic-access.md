---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: lexbase-pt-diploma-api-openapi.yml
  format: yaml
  label: Lexbase Diploma API
  slug: lexbase-pt-diploma-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexbase-pt/openapi/lexbase-pt-diploma-api-openapi.yml
- filename: lexbase-pt-diplomas-api-openapi.yml
  format: yaml
  label: Lexbase Diplomas API
  slug: lexbase-pt-diplomas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexbase-pt/openapi/lexbase-pt-diplomas-api-openapi.yml
- filename: lexbase-pt-fragment-api-openapi.yml
  format: yaml
  label: Lexbase Fragment API
  slug: lexbase-pt-fragment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexbase-pt/openapi/lexbase-pt-fragment-api-openapi.yml
- filename: lexbase-pt-health-api-openapi.yml
  format: yaml
  label: Lexbase Health API
  slug: lexbase-pt-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexbase-pt/openapi/lexbase-pt-health-api-openapi.yml
- filename: lexbase-pt-search-api-openapi.yml
  format: yaml
  label: Lexbase Search API
  slug: lexbase-pt-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexbase-pt/openapi/lexbase-pt-search-api-openapi.yml
- filename: lexbase-pt-themes-api-openapi.yml
  format: yaml
  label: Lexbase Themes API
  slug: lexbase-pt-themes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexbase-pt/openapi/lexbase-pt-themes-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Lexbase Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Lexbase exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Lexbase
provider_slug: lexbase-pt
slug: lexbase-pt-agentic-access
source_filename: lexbase-pt-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/lexbase-pt-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /diplomas\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /diploma/{diploma_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fragment/{fragment_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fragment/{fragment_id}/amendments\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /themes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/lexbase-pt/agentic-access/lexbase-pt-agentic-access.yml
summary_line: 7 operations
tags:
- Legal Tech
- Portuguese Law
- Search
- AI Integration
---
