---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: songlinks-io-lookup-api-openapi.yml
  format: yaml
  label: Songlinks Lookup API
  slug: songlinks-io-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songlinks-io/openapi/songlinks-io-lookup-api-openapi.yml
- filename: songlinks-io-persons-api-openapi.yml
  format: yaml
  label: Songlinks Persons API
  slug: songlinks-io-persons-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songlinks-io/openapi/songlinks-io-persons-api-openapi.yml
- filename: songlinks-io-service-api-openapi.yml
  format: yaml
  label: Songlinks Service API
  slug: songlinks-io-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/songlinks-io/openapi/songlinks-io-service-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Songlinks Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Songlinks exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Songlinks
provider_slug: songlinks-io
slug: songlinks-io-agentic-access
source_filename: songlinks-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/songlinks-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/version\n  method: get\n  operationId: version_v1_version_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lookup\n  method: get\n  operationId: lookup_v1_lookup_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/explain\n  method: get\n  operationId: explain_v1_explain_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/person/{person_id}\n  method: get\n  operationId: person_v1_person__person_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/writers\n  method: get\n  operationId: writers_v1_writers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/songwriters\n  method: get\n  operationId: songwriters_v1_songwriters_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/songlinks-io/agentic-access/songlinks-io-agentic-access.yml
summary_line: 7 operations
tags:
- Songwriter
- Music Rights
- Lookup
- Free
- Beta
---
