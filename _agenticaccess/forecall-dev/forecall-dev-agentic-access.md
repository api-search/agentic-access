---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 4
api_specs:
- filename: forecall-dev-evaluations-api-openapi.yml
  format: yaml
  label: forecall-dev Evaluations API
  slug: forecall-dev-evaluations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forecall-dev/openapi/forecall-dev-evaluations-api-openapi.yml
- filename: forecall-dev-me-api-openapi.yml
  format: yaml
  label: forecall-dev Me API
  slug: forecall-dev-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forecall-dev/openapi/forecall-dev-me-api-openapi.yml
- filename: forecall-dev-servers-api-openapi.yml
  format: yaml
  label: forecall-dev Servers API
  slug: forecall-dev-servers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/forecall-dev/openapi/forecall-dev-servers-api-openapi.yml
consequence_counts:
  read: 4
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: forecall-dev Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'forecall-dev exposes 6 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: forecall-dev
provider_slug: forecall-dev
slug: forecall-dev-agentic-access
source_filename: forecall-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/forecall-dev-evaluations-api-openapi.yml, openapi/forecall-dev-me-api-openapi.yml,\n  openapi/forecall-dev-servers-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 4\n    acting: 2\n  by_consequence:\n    read: 4\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/evaluations/{id}\n  method: get\n  operationId: getEvaluation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/servers/{id}/lint\n  method: post\n  operationId: saveLint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/servers/{id}/evaluations/estimate\n  method: post\n  operationId: estimateEvaluation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/servers/{id}/evaluations\n  method: post\n  operationId: startEvaluation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/servers/{id}/lint/latest\n  method: get\n  operationId: getLatestLint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/forecall-dev/agentic-access/forecall-dev-agentic-access.yml
summary_line: 6 operations · 2 acting
tags:
- Static Linter
- Description Scoring
- Failure Records
---
