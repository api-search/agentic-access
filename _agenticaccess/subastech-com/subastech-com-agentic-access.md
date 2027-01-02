---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 9
api_specs:
- filename: subastech-com-adjudicaciones-api-openapi.yml
  format: yaml
  label: Subastech Adjudicaciones API
  slug: subastech-com-adjudicaciones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subastech-com/openapi/subastech-com-adjudicaciones-api-openapi.yml
- filename: subastech-com-buscar-api-openapi.yml
  format: yaml
  label: Subastech Buscar API
  slug: subastech-com-buscar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subastech-com/openapi/subastech-com-buscar-api-openapi.yml
- filename: subastech-com-informe-api-openapi.yml
  format: yaml
  label: Subastech Informe API
  slug: subastech-com-informe-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subastech-com/openapi/subastech-com-informe-api-openapi.yml
- filename: subastech-com-pay-api-openapi.yml
  format: yaml
  label: Subastech Pay API
  slug: subastech-com-pay-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subastech-com/openapi/subastech-com-pay-api-openapi.yml
- filename: subastech-com-provincias-api-openapi.yml
  format: yaml
  label: Subastech Provincias API
  slug: subastech-com-provincias-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subastech-com/openapi/subastech-com-provincias-api-openapi.yml
- filename: subastech-com-status-api-openapi.yml
  format: yaml
  label: Subastech Status API
  slug: subastech-com-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subastech-com/openapi/subastech-com-status-api-openapi.yml
- filename: subastech-com-subastas-api-openapi.yml
  format: yaml
  label: Subastech Subastas API
  slug: subastech-com-subastas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subastech-com/openapi/subastech-com-subastas-api-openapi.yml
- filename: subastech-com-tipos-api-openapi.yml
  format: yaml
  label: Subastech Tipos API
  slug: subastech-com-tipos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/subastech-com/openapi/subastech-com-tipos-api-openapi.yml
consequence_counts:
  read: 9
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Subastech Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Subastech exposes 11 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Subastech
provider_slug: subastech-com
slug: subastech-com-agentic-access
source_filename: subastech-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/subastech-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 9\n    acting: 2\n  by_consequence:\n    read: 9\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subastas\n  method: get\n  operationId: listSubastas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subastas/{id}\n  method: get\n  operationId:\
  \ getSubasta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/buscar\n  method: get\n  operationId: buscar\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/provincias\n  method: get\n  operationId: listProvincias\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/provincias/{prov}/municipios\n  method: get\n  operationId: listMunicipios\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tipos\n  method: get\n  operationId: listTipos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/adjudicaciones\n  method: get\n  operationId: listAdjudicaciones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pay/informe\n  method: post\n  operationId: payInforme\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pay/nota-simple\n  method: post\n  operationId: payNotaSimple\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/informe/{publicId}/{tier}\n  method: get\n  operationId:\
  \ x402Informe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/subastech-com/agentic-access/subastech-com-agentic-access.yml
summary_line: 11 operations · 2 acting
tags:
- Company
---
