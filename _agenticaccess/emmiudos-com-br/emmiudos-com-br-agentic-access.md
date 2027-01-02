---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 7
api_specs:
- filename: emmiudos-com-br-cobertura-api-openapi.yml
  format: yaml
  label: Em Miúdos Cobertura API
  slug: emmiudos-com-br-cobertura-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmiudos-com-br/openapi/emmiudos-com-br-cobertura-api-openapi.yml
- filename: emmiudos-com-br-custas-api-openapi.yml
  format: yaml
  label: Em Miúdos Custas API
  slug: emmiudos-com-br-custas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmiudos-com-br/openapi/emmiudos-com-br-custas-api-openapi.yml
- filename: emmiudos-com-br-em-miudos-itcmd-e-custas-judiciais-com-fonte-api-openapi.yml
  format: yaml
  label: 'Em Miúdos Em Miúdos: ITCMD E Custas Judiciais Com Fonte API'
  slug: emmiudos-com-br-em-miudos-itcmd-e-custas-judiciais-com-fonte-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmiudos-com-br/openapi/emmiudos-com-br-em-miudos-itcmd-e-custas-judiciais-com-fonte-api-openapi.yml
- filename: emmiudos-com-br-inventario-api-openapi.yml
  format: yaml
  label: Em Miúdos Inventario API
  slug: emmiudos-com-br-inventario-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmiudos-com-br/openapi/emmiudos-com-br-inventario-api-openapi.yml
- filename: emmiudos-com-br-itcmd-api-openapi.yml
  format: yaml
  label: Em Miúdos Itcmd API
  slug: emmiudos-com-br-itcmd-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmiudos-com-br/openapi/emmiudos-com-br-itcmd-api-openapi.yml
- filename: emmiudos-com-br-openapi-json-api-openapi.yml
  format: yaml
  label: Em Miúdos Openapi.json API
  slug: emmiudos-com-br-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/emmiudos-com-br/openapi/emmiudos-com-br-openapi-json-api-openapi.yml
consequence_counts:
  read: 7
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Em Miúdos Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Em Miúdos exposes 10 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Em Miúdos
provider_slug: emmiudos-com-br
slug: emmiudos-com-br-agentic-access
source_filename: emmiudos-com-br-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/emmiudos-com-br-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 7\n    acting: 3\n  by_consequence:\n    read: 7\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/cobertura\n  method: get\n  operationId: cobertura\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/itcmd/aliquotas\n  method: get\n  operationId: aliquotasItcmd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/itcmd/calcular\n  method:\
  \ get\n  operationId: calcularItcmd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/itcmd/calcular\n  method: post\n  operationId: calcularItcmdPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/custas/calcular\n  method: get\n  operationId: calcularCustas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/custas/calcular\n  method: post\n  operationId: calcularCustasPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inventario/calcular\n  method: get\n  operationId: calcularInventario\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inventario/calcular\n  method: post\n  operationId: calcularInventarioPost\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /openapi.json\n  method: get\n  operationId: openapi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: raiz\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/emmiudos-com-br/agentic-access/emmiudos-com-br-agentic-access.yml
summary_line: 10 operations · 3 acting
tags:
- Company
- Brazil
- Tax
- ITCMD
- Court Fees
- Legal
- Probate
- MCP
- A2A
- Government Data
- Reference Data
---
