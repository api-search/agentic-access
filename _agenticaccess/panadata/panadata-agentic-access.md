---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 38
api_specs:
- filename: panadata-catalog-api-openapi.yml
  format: yaml
  label: Panadata Catalog API
  slug: panadata-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-catalog-api-openapi.yml
- filename: panadata-context-api-openapi.yml
  format: yaml
  label: Panadata Context API
  slug: panadata-context-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-context-api-openapi.yml
- filename: panadata-documents-api-openapi.yml
  format: yaml
  label: Panadata Documents API
  slug: panadata-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-documents-api-openapi.yml
- filename: panadata-downloads-api-openapi.yml
  format: yaml
  label: Panadata Downloads API
  slug: panadata-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-downloads-api-openapi.yml
- filename: panadata-entities-api-openapi.yml
  format: yaml
  label: Panadata Entities API
  slug: panadata-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-entities-api-openapi.yml
- filename: panadata-estimates-api-openapi.yml
  format: yaml
  label: Panadata Estimates API
  slug: panadata-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-estimates-api-openapi.yml
- filename: panadata-gov-entities-api-openapi.yml
  format: yaml
  label: Panadata Gov Entities API
  slug: panadata-gov-entities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-gov-entities-api-openapi.yml
- filename: panadata-missing-records-api-openapi.yml
  format: yaml
  label: Panadata Missing Records API
  slug: panadata-missing-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-missing-records-api-openapi.yml
- filename: panadata-resolve-api-openapi.yml
  format: yaml
  label: Panadata Resolve API
  slug: panadata-resolve-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-resolve-api-openapi.yml
- filename: panadata-search-api-openapi.yml
  format: yaml
  label: Panadata Search API
  slug: panadata-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-search-api-openapi.yml
- filename: panadata-update-requests-api-openapi.yml
  format: yaml
  label: Panadata Update Requests API
  slug: panadata-update-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/panadata/openapi/panadata-update-requests-api-openapi.yml
consequence_counts:
  physical: 1
  read: 38
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Panadata Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v5/resolve/batch
operation_count: 49
overview: 'Panadata exposes 49 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 38 read, 10 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Panadata
provider_slug: panadata
slug: panadata-agentic-access
source_filename: panadata-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/panadata-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 49\n  by_action_class:\n    connected: 38\n    acting: 11\n  by_consequence:\n    read: 38\n    write: 10\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v5/entities\n  method: get\n  operationId: getEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/resolve\n  method: post\n  operationId: postResolve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/resolve/batch\n  method: post\n  operationId: postResolveBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/entities/{id}\n  method: get\n  operationId: getEntitiesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/update\n  method: post\n  operationId: postEntitiesByIdUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/missing-records\n  method: post\n  operationId: postMissingRecords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/update-requests/{id}\n  method: get\n  operationId: getUpdateRequestsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/estimates\n  method: post\n  operationId: postEstimates\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v5/estimates/{id}\n  method: get\n  operationId: getEstimatesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/estimates/{id}/rows\n  method: post\n  operationId: postEstimatesByIdRows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/estimates/{id}/calculate\n  method: post\n  operationId: postEstimatesByIdCalculate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/entities/batch\n\
  \  method: post\n  operationId: postEntitiesBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/entities/{id}/real-estate\n  method: get\n  operationId: getEntitiesByIdRealEstate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/dockets\n  method: get\n  operationId: getEntitiesByIdDockets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/dockets/{docket_id}\n  method: get\n  operationId: getEntitiesByIdDocketsByDocketId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/documents/{id}/download\n  method: post\n  operationId: postDocumentsByIdDownload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/downloads/{token}\n  method: get\n  operationId: getDownloadsByToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/importaciones\n  method: get\n  operationId: getEntitiesByIdImportaciones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/exportaciones\n  method: get\n  operationId: getEntitiesByIdExportaciones\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/trade-profile\n  method: get\n  operationId: getEntitiesByIdTradeProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/licitaciones\n  method: get\n  operationId: getEntitiesByIdLicitaciones\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/contraloria\n  method: get\n  operationId: getEntitiesByIdContraloria\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/avisos\n  method: get\n  operationId: getEntitiesByIdAvisos\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/marcas\n  method: get\n  operationId: getEntitiesByIdMarcas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/gacetas\n  method: get\n  operationId: getEntitiesByIdGacetas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/noticias\n  method: get\n  operationId: getEntitiesByIdNoticias\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/css-morosos\n  method: get\n  operationId: getEntitiesByIdCssMorosos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/legal\n  method: get\n  operationId: getEntitiesByIdLegal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/screening\n  method: get\n  operationId: getEntitiesByIdScreening\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/partidos-politicos\n  method: get\n  operationId: getEntitiesByIdPartidosPoliticos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/naves\n  method: get\n  operationId: getEntitiesByIdNaves\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v5/entities/{id}/fincas\n  method: get\n  operationId: getEntitiesByIdFincas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/propiedades\n  method: get\n  operationId: getEntitiesByIdPropiedades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/movable-assets\n  method: get\n  operationId: getEntitiesByIdMovableAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/fideicomisos\n  method: get\n  operationId: getEntitiesByIdFideicomisos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/licenses\n\
  \  method: get\n  operationId: getEntitiesByIdLicenses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/immigration\n  method: get\n  operationId: getEntitiesByIdImmigration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/planillas\n  method: get\n  operationId: getEntitiesByIdPlanillas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/proponente-dossier\n  method: get\n  operationId: getEntitiesByIdProponenteDossier\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/network\n  method: get\n  operationId:\
  \ getEntitiesByIdNetwork\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/entities/{id}/score\n  method: get\n  operationId: getEntitiesByIdScore\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/search/{surface}\n  method: post\n  operationId: postSearchBySurface\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/context/search\n  method: get\n  operationId: getContextSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/context/mentions\n\
  \  method: get\n  operationId: getContextMentions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/context/documents/{id}\n  method: get\n  operationId: getContextDocumentsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/gov-entities\n  method: get\n  operationId: getGovEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/gov-entities/{id}\n  method: get\n  operationId: getGovEntitiesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v5/gov-entities/resolve\n  method: post\n  operationId: postGovEntitiesResolve\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v5/catalog\n  method: get\n  operationId: getCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/panadata/agentic-access/panadata-agentic-access.yml
summary_line: 49 operations · 11 acting
tags:
- Company
- Public Records
- KYC
- KYB
- AML
- Due Diligence
- Compliance
- Sanctions Screening
- Corporate Registry
- Panama
- MCP
---
