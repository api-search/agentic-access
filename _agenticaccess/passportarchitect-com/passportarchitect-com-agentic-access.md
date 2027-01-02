---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 15
api_specs:
- filename: passportarchitect-com-countries-api-openapi.yml
  format: yaml
  label: Passport Architect Countries API
  slug: passportarchitect-com-countries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passportarchitect-com/openapi/passportarchitect-com-countries-api-openapi.yml
- filename: passportarchitect-com-indicators-api-openapi.yml
  format: yaml
  label: Passport Architect Indicators API
  slug: passportarchitect-com-indicators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passportarchitect-com/openapi/passportarchitect-com-indicators-api-openapi.yml
- filename: passportarchitect-com-matrix-api-openapi.yml
  format: yaml
  label: Passport Architect Matrix API
  slug: passportarchitect-com-matrix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passportarchitect-com/openapi/passportarchitect-com-matrix-api-openapi.yml
- filename: passportarchitect-com-programmes-api-openapi.yml
  format: yaml
  label: Passport Architect Programmes API
  slug: passportarchitect-com-programmes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passportarchitect-com/openapi/passportarchitect-com-programmes-api-openapi.yml
- filename: passportarchitect-com-scores-api-openapi.yml
  format: yaml
  label: Passport Architect Scores API
  slug: passportarchitect-com-scores-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/passportarchitect-com/openapi/passportarchitect-com-scores-api-openapi.yml
consequence_counts:
  read: 15
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Passport Architect Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 16
overview: 'Passport Architect exposes 16 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Passport Architect
provider_slug: passportarchitect-com
slug: passportarchitect-com-agentic-access
source_filename: passportarchitect-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/passportarchitect-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 15\n    acting: 1\n  by_consequence:\n    read: 15\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/countries\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/countries/{iso2}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/matrix\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/matrix/schema\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/matrix/countries/{iso2}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/matrix/compare\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/indicators\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/indicators/{indicator_id}\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scores\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/compare\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/screen\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rank/{indicator_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/coverage\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/changes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/programmes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/programmes/{programme_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/passportarchitect-com/agentic-access/passportarchitect-com-agentic-access.yml
summary_line: 16 operations · 1 acting
tags:
- Relocation
- Citizenship
- Residency
- Immigration
- Tax
- Country Intelligence
- MCP
- Data API
- Mobility
---
