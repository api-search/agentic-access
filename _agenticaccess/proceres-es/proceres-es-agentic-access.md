---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 22
api_specs:
- filename: proceres-es-accidentes-api-openapi.yml
  format: yaml
  label: Próceres Accidentes API
  slug: proceres-es-accidentes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proceres-es/openapi/proceres-es-accidentes-api-openapi.yml
- filename: proceres-es-casos-api-openapi.yml
  format: yaml
  label: Próceres Casos API
  slug: proceres-es-casos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proceres-es/openapi/proceres-es-casos-api-openapi.yml
- filename: proceres-es-directorio-api-openapi.yml
  format: yaml
  label: Próceres Directorio API
  slug: proceres-es-directorio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proceres-es/openapi/proceres-es-directorio-api-openapi.yml
- filename: proceres-es-estatutos-api-openapi.yml
  format: yaml
  label: Próceres Estatutos API
  slug: proceres-es-estatutos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proceres-es/openapi/proceres-es-estatutos-api-openapi.yml
- filename: proceres-es-formacion-api-openapi.yml
  format: yaml
  label: Próceres Formacion API
  slug: proceres-es-formacion-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proceres-es/openapi/proceres-es-formacion-api-openapi.yml
- filename: proceres-es-incapacidad-api-openapi.yml
  format: yaml
  label: Próceres Incapacidad API
  slug: proceres-es-incapacidad-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proceres-es/openapi/proceres-es-incapacidad-api-openapi.yml
- filename: proceres-es-jurisprudencia-api-openapi.yml
  format: yaml
  label: Próceres Jurisprudencia API
  slug: proceres-es-jurisprudencia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proceres-es/openapi/proceres-es-jurisprudencia-api-openapi.yml
- filename: proceres-es-justicia-gratuita-api-openapi.yml
  format: yaml
  label: Próceres Justicia Gratuita API
  slug: proceres-es-justicia-gratuita-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proceres-es/openapi/proceres-es-justicia-gratuita-api-openapi.yml
- filename: proceres-es-mcp-api-openapi.yml
  format: yaml
  label: Próceres MCP API
  slug: proceres-es-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proceres-es/openapi/proceres-es-mcp-api-openapi.yml
- filename: proceres-es-precedentes-api-openapi.yml
  format: yaml
  label: Próceres Precedentes API
  slug: proceres-es-precedentes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proceres-es/openapi/proceres-es-precedentes-api-openapi.yml
- filename: proceres-es-vida-laboral-api-openapi.yml
  format: yaml
  label: Próceres Vida Laboral API
  slug: proceres-es-vida-laboral-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/proceres-es/openapi/proceres-es-vida-laboral-api-openapi.yml
consequence_counts:
  read: 22
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Próceres Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 27
overview: 'Próceres exposes 27 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Próceres
provider_slug: proceres-es
slug: proceres-es-agentic-access
source_filename: proceres-es-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/proceres-es-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    connected: 22\n    acting: 5\n  by_consequence:\n    read: 22\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/accidentes\n  method: get\n  operationId: get_accidentes_baremo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/accidentes\n  method: post\n  operationId: valorar_danos_personales\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ajg/catalogo\n  method: get\n  operationId: get_ajg_catalogo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/casos/catalogo\n  method: get\n  operationId: get_casos_catalogo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/casos/cauce\n  method: get\n  operationId: get_casos_cauce\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/casos/cautelares\n  method: get\n  operationId: get_casos_cautelares\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/casos/doctrina\n  method: get\n  operationId: get_casos_doctrina\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/casos/documentos\n  method: get\n  operationId: get_documentos_catalogo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/casos/documentos\n  method: post\n  operationId: classify_document_text\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/casos/escritos\n  method: get\n  operationId: get_casos_escritos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/casos/expediente\n  method: post\n  operationId: normalize_expediente\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/leyes/literales\n  method: get\n  operationId: get_leyes_literales\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/casos/jurisprudencia\n  method: get\n  operationId: get_casos_jurisprudencia\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/directorio\n  method: get\n  operationId: get_directorio_sedes\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/precedentes\n  method: get\n  operationId: get_precedentes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp/tools\n  method: get\n  operationId: get_mcp_tools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/formacion/auditoria\n  method: get\n  operationId: get_formacion_auditoria\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/formacion/auditoria\n  method: post\n  operationId: auditar_escrito_prueba\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/formacion/criterios\n  method: get\n  operationId: get_formacion_criterios\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/formacion/fondo\n  method: get\n  operationId: get_formacion_fondo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/formacion/doctrina\n  method: get\n  operationId: get_formacion_doctrina\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/formacion/pasajes\n  method: get\n  operationId: get_formacion_pasajes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/incapacidad\n  method: get\n  operationId: get_incapacidad\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/estatutos\n  method: get\n  operationId: get_estatutos_catalogo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/estatutos\n  method: post\n  operationId: componer_estatutos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/vida-laboral/convenios\n  method: get\n  operationId: get_convenios_salariales\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/vida-laboral/convenios/sectores\n  method: get\n  operationId: get_convenios_sectores\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/proceres-es/agentic-access/proceres-es-agentic-access.yml
summary_line: 27 operations · 5 acting
tags:
- Civic Tech
- Legal Tech
- Spain
- Open Source
- Privacy
---
