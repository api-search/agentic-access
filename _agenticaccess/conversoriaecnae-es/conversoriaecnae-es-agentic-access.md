---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 18
api_specs:
- filename: conversoriaecnae-es-b-squeda-api-openapi.yml
  format: yaml
  label: Conversor IAE CNAE Búsqueda API
  slug: conversoriaecnae-es-b-squeda-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversoriaecnae-es/openapi/conversoriaecnae-es-b-squeda-api-openapi.yml
- filename: conversoriaecnae-es-b2b-api-openapi.yml
  format: yaml
  label: Conversor IAE CNAE B2B API
  slug: conversoriaecnae-es-b2b-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversoriaecnae-es/openapi/conversoriaecnae-es-b2b-api-openapi.yml
- filename: conversoriaecnae-es-c-digos-api-openapi.yml
  format: yaml
  label: Conversor IAE CNAE Códigos API
  slug: conversoriaecnae-es-c-digos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversoriaecnae-es/openapi/conversoriaecnae-es-c-digos-api-openapi.yml
- filename: conversoriaecnae-es-cuenta-api-openapi.yml
  format: yaml
  label: Conversor IAE CNAE Cuenta API
  slug: conversoriaecnae-es-cuenta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversoriaecnae-es/openapi/conversoriaecnae-es-cuenta-api-openapi.yml
- filename: conversoriaecnae-es-fiscal-api-openapi.yml
  format: yaml
  label: Conversor IAE CNAE Fiscal API
  slug: conversoriaecnae-es-fiscal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/conversoriaecnae-es/openapi/conversoriaecnae-es-fiscal-api-openapi.yml
consequence_counts:
  read: 18
  safety-critical: 1
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Conversor IAE CNAE Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /keys
operation_count: 23
overview: 'Conversor IAE CNAE exposes 23 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 4 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Conversor IAE CNAE
provider_slug: conversoriaecnae-es
slug: conversoriaecnae-es-agentic-access
source_filename: conversoriaecnae-es-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/conversoriaecnae-es-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 18\n    acting: 5\n  by_consequence:\n    read: 18\n    write: 4\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /iae/{code}\n  method: get\n  operationId: getIaeByCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cnae/{code}\n  method: get\n  operationId: getCnaeByCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cnae-2009/{code}\n\
  \  method: get\n  operationId: getCnae2009Correspondence\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /search\n  method: get\n  operationId: searchCodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /modulos/{code}\n  method: get\n  operationId: getModulosByCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tarifa-at-ep/{code}\n  method: get\n  operationId: getTarifaAtEpByCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /obligaciones/{code_type}/{code}\n  method: get\n  operationId: getObligaciones\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bulk\n  method: post\n  operationId: bulkLookup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calendario/{code_type}/{code}\n  method: get\n  operationId: getCalendario\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /signup\n  method: post\n  operationId: createApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscribe\n  method: post\n  operationId: createSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys\n  method: post\n  operationId: rotateOrRevokeApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /kyb/enrich\n  method: post\n  operationId: kybEnrich\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /onboarding/activity\n  method: post\n  operationId: onboardingActivity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dias-habiles\n  method: get\n  operationId: getDiasHabiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /utils/nif-info/{nif}\n  method: get\n  operationId: getNifInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subvenciones\n  method: get\n  operationId: listSubvenciones\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /legislacion\n  method: get\n  operationId: searchLegislacion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /legislacion/{boe_id}\n  method: get\n  operationId: getLegislacionArticulo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /empresas/{cnae}\n  method: get\n  operationId: getEmpresasPorActividad\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dgt\n  method: get\n  operationId: searchDgtConsultas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /dgt/{slug}\n  method: get\n  operationId: getDgtConsultaBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/conversoriaecnae-es/agentic-access/conversoriaecnae-es-agentic-access.yml
summary_line: 23 operations · 5 acting · 1 human-in-the-loop
tags:
- Company
- Tax
- Spain
- Business Classification
- CNAE
- IAE
- Open Data
- MCP
---
