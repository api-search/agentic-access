---
acting_count: 0
action_class_counts:
  connected: 6
api_specs:
- filename: lightningeo-com-buscar-api-openapi.yml
  format: yaml
  label: Lightning AI Visibility Buscar API
  slug: lightningeo-com-buscar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightningeo-com/openapi/lightningeo-com-buscar-api-openapi.yml
- filename: lightningeo-com-catalogo-api-openapi.yml
  format: yaml
  label: Lightning AI Visibility Catalogo API
  slug: lightningeo-com-catalogo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightningeo-com/openapi/lightningeo-com-catalogo-api-openapi.yml
- filename: lightningeo-com-descarga-api-openapi.yml
  format: yaml
  label: Lightning AI Visibility Descarga API
  slug: lightningeo-com-descarga-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightningeo-com/openapi/lightningeo-com-descarga-api-openapi.yml
- filename: lightningeo-com-estudio-api-openapi.yml
  format: yaml
  label: Lightning AI Visibility Estudio API
  slug: lightningeo-com-estudio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightningeo-com/openapi/lightningeo-com-estudio-api-openapi.yml
- filename: lightningeo-com-metricas-api-openapi.yml
  format: yaml
  label: Lightning AI Visibility Metricas API
  slug: lightningeo-com-metricas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/lightningeo-com/openapi/lightningeo-com-metricas-api-openapi.yml
consequence_counts:
  read: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Lightning AI Visibility Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Lightning AI Visibility exposes 6 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Lightning AI Visibility
provider_slug: lightningeo-com
slug: lightningeo-com-agentic-access
source_filename: lightningeo-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/lightningeo-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 6\n  by_consequence:\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /catalogo\n  method: get\n  operationId: catalogo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buscar\n  method: get\n  operationId: buscar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metricas\n  method: get\n  operationId: metricas\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /estudio/{slug}/ficha\n  method: get\n  operationId: ficha\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /estudio/{slug}\n  method: get\n  operationId: comprarEstudio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /descarga/{archivo}\n  method: get\n  operationId: descarga\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/lightningeo-com/agentic-access/lightningeo-com-agentic-access.yml
summary_line: 6 operations
tags:
- Artificial Intelligence
- Consulting
- Visibility
- Argentina
- Marketing
---
