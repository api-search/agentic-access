---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 22
api_specs:
- filename: normatia-com-capas-y-cobertura-api-openapi.yml
  format: yaml
  label: Normatia Capas y cobertura API
  slug: normatia-com-capas-y-cobertura-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normatia-com/openapi/normatia-com-capas-y-cobertura-api-openapi.yml
- filename: normatia-com-comprobaciones-api-openapi.yml
  format: yaml
  label: Normatia Comprobaciones API
  slug: normatia-com-comprobaciones-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normatia-com/openapi/normatia-com-comprobaciones-api-openapi.yml
- filename: normatia-com-consultas-api-openapi.yml
  format: yaml
  label: Normatia Consultas API
  slug: normatia-com-consultas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normatia-com/openapi/normatia-com-consultas-api-openapi.yml
- filename: normatia-com-cuenta-api-openapi.yml
  format: yaml
  label: Normatia Cuenta API
  slug: normatia-com-cuenta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normatia-com/openapi/normatia-com-cuenta-api-openapi.yml
- filename: normatia-com-entorno-de-pruebas-api-openapi.yml
  format: yaml
  label: Normatia Entorno de pruebas API
  slug: normatia-com-entorno-de-pruebas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normatia-com/openapi/normatia-com-entorno-de-pruebas-api-openapi.yml
- filename: normatia-com-municipios-api-openapi.yml
  format: yaml
  label: Normatia Municipios API
  slug: normatia-com-municipios-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normatia-com/openapi/normatia-com-municipios-api-openapi.yml
- filename: normatia-com-normativa-anterior-api-openapi.yml
  format: yaml
  label: Normatia Normativa (anterior) API
  slug: normatia-com-normativa-anterior-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normatia-com/openapi/normatia-com-normativa-anterior-api-openapi.yml
- filename: normatia-com-normativa-api-openapi.yml
  format: yaml
  label: Normatia Normativa API
  slug: normatia-com-normativa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normatia-com/openapi/normatia-com-normativa-api-openapi.yml
- filename: normatia-com-parcelas-api-openapi.yml
  format: yaml
  label: Normatia Parcelas API
  slug: normatia-com-parcelas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normatia-com/openapi/normatia-com-parcelas-api-openapi.yml
- filename: normatia-com-proyectos-api-openapi.yml
  format: yaml
  label: Normatia Proyectos API
  slug: normatia-com-proyectos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normatia-com/openapi/normatia-com-proyectos-api-openapi.yml
- filename: normatia-com-territorio-anterior-api-openapi.yml
  format: yaml
  label: Normatia Territorio (anterior) API
  slug: normatia-com-territorio-anterior-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/normatia-com/openapi/normatia-com-territorio-anterior-api-openapi.yml
consequence_counts:
  read: 22
  safety-critical: 1
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Normatia Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/keys/{key_id}
operation_count: 25
overview: 'Normatia exposes 25 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 2 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Normatia
provider_slug: normatia-com
slug: normatia-com-agentic-access
source_filename: normatia-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/normatia-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 25\n  by_action_class:\n    connected: 22\n    acting: 3\n  by_consequence:\n    read: 22\n    write: 2\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/v1/codes/search\n  method: get\n  operationId: searchCodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/codes/{slug}\n  method: get\n  operationId: getCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/codes/{slug}/latest\n  method: get\n  operationId: getCodeLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/codes/{slug}/{version}\n  method: get\n  operationId: getCodeVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/location/search\n  method: get\n  operationId: searchLocations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/location/{geo_id}\n  method: get\n  operationId: getLocation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/project/info\n  method: get\n  operationId: getProjectInfo\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/verify\n  method: post\n  operationId: verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/ask\n  method: post\n  operationId: askV2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /v1/coverage\n  method: get\n  operationId: getCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: get\n  operationId: listKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys/{key_id}\n  method: delete\n  operationId: revokeKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/layers\n  method: get\n  operationId: listLayers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/parcels\n  method: get\n  operationId: findParcelsAtPoint\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/parcels/{ref}\n  method: get\n  operationId: getParcel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/places\n  method: get\n  operationId: listPlaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/places/{place}\n  method: get\n  operationId: getPlace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/regulations\n  method: get\n  operationId: listRegulations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/regulations/{slug}\n  method: get\n  operationId: getRegulation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/regulations/{slug}/contents\n  method: get\n  operationId: getRegulationContents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/regulations/{slug}/sections/{section}\n  method: get\n  operationId: getRegulationSection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/sandbox\n  method: get\n  operationId: getSandbox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/normatia-com/agentic-access/normatia-com-agentic-access.yml
summary_line: 25 operations · 3 acting · 1 human-in-the-loop
tags:
- Architecture
- Engineering
- Construction
- Regulatory
- Artificial Intelligence
---
