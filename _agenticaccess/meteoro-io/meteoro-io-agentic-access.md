---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: meteoro-io-meteoro-api-openapi.yml
  format: yaml
  label: Meteoro Minerals Meteoro API
  slug: meteoro-io-meteoro-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/meteoro-io/openapi/meteoro-io-meteoro-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Meteoro Minerals Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Meteoro Minerals exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Meteoro Minerals
provider_slug: meteoro-io
slug: meteoro-io-agentic-access
source_filename: meteoro-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/meteoro-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /buscar_catalogo\n  method: get\n  operationId: buscar_catalogo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ficha_tecnica\n  method: get\n  operationId: ficha_tecnica\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /consultar_norma\n  method: get\n  operationId: consultar_norma\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verificar_cobertura\n  method: get\n  operationId: verificar_cobertura\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /legalidad\n  method: get\n  operationId: legalidad\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /preguntas_frecuentes\n  method: get\n  operationId: preguntas_frecuentes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacto\n  method: get\n  operationId: contacto\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n"
source_yaml_url: https://artifacts.apis.io/meteoro-io/agentic-access/meteoro-io-agentic-access.yml
summary_line: 7 operations
tags:
- Company
- Mining
- Construction Materials
- Aggregates
- Colombia
- MCP
- Agents
- Read Only
---
