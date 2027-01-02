---
acting_count: 0
action_class_counts:
  connected: 8
api_specs:
- filename: residuoapi-com-br-notas-api-openapi.yml
  format: yaml
  label: ResíduoAPI Notas API
  slug: residuoapi-com-br-notas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/residuoapi-com-br/openapi/residuoapi-com-br-notas-api-openapi.yml
- filename: residuoapi-com-br-residuos-api-openapi.yml
  format: yaml
  label: ResíduoAPI Residuos API
  slug: residuoapi-com-br-residuos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/residuoapi-com-br/openapi/residuoapi-com-br-residuos-api-openapi.yml
- filename: residuoapi-com-br-status-api-openapi.yml
  format: yaml
  label: ResíduoAPI Status API
  slug: residuoapi-com-br-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/residuoapi-com-br/openapi/residuoapi-com-br-status-api-openapi.yml
consequence_counts:
  read: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ResíduoAPI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'ResíduoAPI exposes 8 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ResíduoAPI
provider_slug: residuoapi-com-br
slug: residuoapi-com-br-agentic-access
source_filename: residuoapi-com-br-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/residuoapi-com-br-consulta-de-res-duos-ibama-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 8\n  by_consequence:\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/notas\n  method: get\n  operationId: get_v1-notas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/residuos\n  method: get\n  operationId: get_v1-residuos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/residuos/0101\n  method: get\n\
  \  operationId: get_v1-residuos-1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/residuos/0101/filhos\n  method: get\n  operationId: get_v1-residuos-0101-filhos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/residuos/busca?q=mineração\n  method: get\n  operationId: get_v1-residuos-busca-q-minera-o\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/residuos/lote\n  method: get\n  operationId: get_v1-residuos-lote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/residuos/perigosos\n  method: get\n  operationId: get_v1-residuos-perigosos\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/status\n  method: get\n  operationId: get_v1-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/residuoapi-com-br/agentic-access/residuoapi-com-br-agentic-access.yml
summary_line: 8 operations
tags:
- Company
- Waste Management
- Environmental
- Brazil
---
