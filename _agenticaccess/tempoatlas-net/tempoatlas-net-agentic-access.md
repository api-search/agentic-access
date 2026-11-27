---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: tempoatlas-net-entities-api-openapi.yml
  format: yaml
  label: TempoAtlas Entities API
  slug: tempoatlas-net-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempoatlas-net/openapi/tempoatlas-net-entities-api-openapi.yml
- filename: tempoatlas-net-jobs-api-openapi.yml
  format: yaml
  label: TempoAtlas Jobs API
  slug: tempoatlas-net-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempoatlas-net/openapi/tempoatlas-net-jobs-api-openapi.yml
- filename: tempoatlas-net-metrics-api-openapi.yml
  format: yaml
  label: TempoAtlas Metrics API
  slug: tempoatlas-net-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempoatlas-net/openapi/tempoatlas-net-metrics-api-openapi.yml
- filename: tempoatlas-net-search-api-openapi.yml
  format: yaml
  label: TempoAtlas Search API
  slug: tempoatlas-net-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempoatlas-net/openapi/tempoatlas-net-search-api-openapi.yml
- filename: tempoatlas-net-validators-api-openapi.yml
  format: yaml
  label: TempoAtlas Validators API
  slug: tempoatlas-net-validators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tempoatlas-net/openapi/tempoatlas-net-validators-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TempoAtlas Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'TempoAtlas exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TempoAtlas
provider_slug: tempoatlas-net
slug: tempoatlas-net-agentic-access
source_filename: tempoatlas-net-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/tempoatlas-net-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /entities\n  method: get\n  operationId: listEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /entities/{slug}\n  method: get\n  operationId: getEntity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /validators\n  method: get\n  operationId: listValidators\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metrics\n  method: get\n  operationId: listMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs\n  method: get\n  operationId: listJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: searchEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tempoatlas-net/agentic-access/tempoatlas-net-agentic-access.yml
summary_line: 6 operations
tags:
- Payments
- Blockchain
- Data
- Ecosystem
- OpenSource
---
