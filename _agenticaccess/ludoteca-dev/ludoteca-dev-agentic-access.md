---
acting_count: 0
action_class_counts:
  connected: 12
api_specs:
- filename: ludoteca-dev-equivalencias-api-openapi.yml
  format: yaml
  label: ludoteca-dev Equivalencias API
  slug: ludoteca-dev-equivalencias-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ludoteca-dev/openapi/ludoteca-dev-equivalencias-api-openapi.yml
- filename: ludoteca-dev-fichas-api-openapi.yml
  format: yaml
  label: ludoteca-dev Fichas API
  slug: ludoteca-dev-fichas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ludoteca-dev/openapi/ludoteca-dev-fichas-api-openapi.yml
- filename: ludoteca-dev-listados-api-openapi.yml
  format: yaml
  label: ludoteca-dev Listados API
  slug: ludoteca-dev-listados-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ludoteca-dev/openapi/ludoteca-dev-listados-api-openapi.yml
consequence_counts:
  read: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ludoteca-dev Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'ludoteca-dev exposes 12 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ludoteca-dev
provider_slug: ludoteca-dev
slug: ludoteca-dev-agentic-access
source_filename: ludoteca-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/ludoteca-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 12\n  by_consequence:\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /id/{id}\n  method: get\n  operationId: juegoPorId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /juego/{slug}\n  method: get\n  operationId: juegoPorSlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /steam/{appid}\n  method: get\n  operationId: juegoPorAppidSteam\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /externo/{fuente}/{id}\n  method: get\n  operationId: juegoPorIdExterno\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /externo/{fuente}\n  method: get\n  operationId: equivalenciasLote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /externo\n  method: get\n  operationId: fuentes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /steam\n  method: get\n  operationId: steamLote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /buscar\n  method: get\n  operationId: buscar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /empresa/{slug}\n  method: get\n  operationId: empresa\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /indice/{tipo}\n  method: get\n  operationId: indice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /info\n  method: get\n  operationId: info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /aleatorio\n  method: get\n  operationId: aleatorio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ludoteca-dev/agentic-access/ludoteca-dev-agentic-access.yml
summary_line: 12 operations
tags:
- Video Games
- Public APIs
- Open Data
---
