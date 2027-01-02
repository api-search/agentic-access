---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 7
api_specs:
- filename: argenfields-com-emergencias-api-openapi.yml
  format: yaml
  label: ArgenFields Emergencias API
  slug: argenfields-com-emergencias-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-emergencias-api-openapi.yml
- filename: argenfields-com-eudr-api-openapi.yml
  format: yaml
  label: ArgenFields Eudr API
  slug: argenfields-com-eudr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-eudr-api-openapi.yml
- filename: argenfields-com-eventos-api-openapi.yml
  format: yaml
  label: ArgenFields Eventos API
  slug: argenfields-com-eventos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-eventos-api-openapi.yml
- filename: argenfields-com-historia-api-openapi.yml
  format: yaml
  label: ArgenFields Historia API
  slug: argenfields-com-historia-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-historia-api-openapi.yml
- filename: argenfields-com-normas-api-openapi.yml
  format: yaml
  label: ArgenFields Normas API
  slug: argenfields-com-normas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-normas-api-openapi.yml
- filename: argenfields-com-noticias-api-openapi.yml
  format: yaml
  label: ArgenFields Noticias API
  slug: argenfields-com-noticias-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-noticias-api-openapi.yml
- filename: argenfields-com-precios-api-openapi.yml
  format: yaml
  label: ArgenFields Precios API
  slug: argenfields-com-precios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-precios-api-openapi.yml
- filename: argenfields-com-suelo-api-openapi.yml
  format: yaml
  label: ArgenFields Suelo API
  slug: argenfields-com-suelo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-suelo-api-openapi.yml
- filename: argenfields-com-tierra-api-openapi.yml
  format: yaml
  label: ArgenFields Tierra API
  slug: argenfields-com-tierra-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-tierra-api-openapi.yml
- filename: argenfields-com-valor-api-openapi.yml
  format: yaml
  label: ArgenFields Valor API
  slug: argenfields-com-valor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-valor-api-openapi.yml
- filename: argenfields-com-zona-api-openapi.yml
  format: yaml
  label: ArgenFields Zona API
  slug: argenfields-com-zona-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argenfields-com/openapi/argenfields-com-zona-api-openapi.yml
consequence_counts:
  read: 7
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ArgenFields Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'ArgenFields exposes 11 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ArgenFields
provider_slug: argenfields-com
slug: argenfields-com-agentic-access
source_filename: argenfields-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/argenfields-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    acting: 4\n    connected: 7\n  by_consequence:\n    write: 4\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /suelo\n  method: post\n  operationId: suelo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /valor\n  method: post\n  operationId: valor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /historia\n  method: post\n  operationId: historia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /eudr\n  method: post\n  operationId: eudr\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /precios\n  method: get\n  operationId: precios\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tierra\n  method: get\n  operationId: tierra\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /zona\n  method: get\n  operationId: zona\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /emergencias\n  method: get\n  operationId: emergencias\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /noticias\n  method: get\n  operationId: noticias\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /eventos\n  method: get\n  operationId: eventos\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /normas\n  method: get\n  operationId: normas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/argenfields-com/agentic-access/argenfields-com-agentic-access.yml
summary_line: 11 operations · 4 acting
tags:
- Company
- Agriculture
- Farmland
- Geospatial
- Soil Data
- Land Valuation
- EUDR
- Commodity Prices
- Latin America
- MCP
---
