---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: lexgo-be-events-api-openapi.yml
  format: yaml
  label: lexgo-be Events API
  slug: lexgo-be-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexgo-be/openapi/lexgo-be-events-api-openapi.yml
- filename: lexgo-be-functions-api-openapi.yml
  format: yaml
  label: lexgo-be Functions API
  slug: lexgo-be-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexgo-be/openapi/lexgo-be-functions-api-openapi.yml
- filename: lexgo-be-jobs-api-openapi.yml
  format: yaml
  label: lexgo-be Jobs API
  slug: lexgo-be-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexgo-be/openapi/lexgo-be-jobs-api-openapi.yml
- filename: lexgo-be-taxonomies-api-openapi.yml
  format: yaml
  label: lexgo-be Taxonomies API
  slug: lexgo-be-taxonomies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lexgo-be/openapi/lexgo-be-taxonomies-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: lexgo-be Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'lexgo-be exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: lexgo-be
provider_slug: lexgo-be
slug: lexgo-be-agentic-access
source_filename: lexgo-be-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/lexgo-be-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/jobs\n  method: get\n  operationId: searchJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jobs/{id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/functions\n  method: get\n  operationId: listFunctions\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/taxonomies\n  method: get\n  operationId: listTaxonomies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/events/{id}\n  method: get\n  operationId: getEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/lexgo-be/agentic-access/lexgo-be-agentic-access.yml
summary_line: 6 operations
tags:
- Job Board
- Legal News
- Legal Directory
- Talent Pool
- Trainings
- Legal Tools
---
