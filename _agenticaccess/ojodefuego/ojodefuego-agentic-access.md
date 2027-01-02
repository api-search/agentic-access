---
acting_count: 0
action_class_counts:
  connected: 5
api_specs:
- filename: ojodefuego-estudio-api-openapi.yml
  format: yaml
  label: Ojo de Fuego Estudio API
  slug: ojodefuego-estudio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ojodefuego/openapi/ojodefuego-estudio-api-openapi.yml
- filename: ojodefuego-radar-api-openapi.yml
  format: yaml
  label: Ojo de Fuego Radar API
  slug: ojodefuego-radar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ojodefuego/openapi/ojodefuego-radar-api-openapi.yml
consequence_counts:
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ojo de Fuego Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Ojo de Fuego exposes 5 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ojo de Fuego
provider_slug: ojodefuego
slug: ojodefuego-agentic-access
source_filename: ojodefuego-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-05'\nmethod: generated\nsource: openapi/ojodefuego-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 5\n  by_consequence:\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/radar/processes\n  method: get\n  operationId: listarProcesos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/radar/processes/{process_id}\n  method: get\n  operationId: verProceso\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/radar/documents\n  method: get\n  operationId:\
  \ listarDocumentos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/radar/administraciones\n  method: get\n  operationId: listarAdministraciones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats\n  method: get\n  operationId: verCifras\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ojodefuego/agentic-access/ojodefuego-agentic-access.yml
summary_line: 5 operations
tags:
- Company
- Education
- Recruiting
- Firefighter
- Spain
---
