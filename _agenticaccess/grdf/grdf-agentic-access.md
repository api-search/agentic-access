---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 22
api_specs:
- filename: grdf-catalog-api-openapi.yml
  format: yaml
  label: GRDF Catalog API
  slug: grdf-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-catalog-api-openapi.yml
- filename: grdf-dataset-api-openapi.yml
  format: yaml
  label: GRDF Dataset API
  slug: grdf-dataset-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-dataset-api-openapi.yml
- filename: grdf-donn-es-contractuelles-api-openapi.yml
  format: yaml
  label: GRDF Données contractuelles API
  slug: grdf-donn-es-contractuelles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-donn-es-contractuelles-api-openapi.yml
- filename: grdf-donn-es-d-injection-api-openapi.yml
  format: yaml
  label: GRDF Données d'injection API
  slug: grdf-donn-es-d-injection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-donn-es-d-injection-api-openapi.yml
- filename: grdf-donn-es-de-consommation-api-openapi.yml
  format: yaml
  label: GRDF Données de consommation API
  slug: grdf-donn-es-de-consommation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-donn-es-de-consommation-api-openapi.yml
- filename: grdf-donn-es-techniques-api-openapi.yml
  format: yaml
  label: GRDF Données techniques API
  slug: grdf-donn-es-techniques-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-donn-es-techniques-api-openapi.yml
- filename: grdf-droits-d-acc-s-api-openapi.yml
  format: yaml
  label: GRDF Droits d'accès API
  slug: grdf-droits-d-acc-s-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/grdf/openapi/grdf-droits-d-acc-s-api-openapi.yml
consequence_counts:
  read: 22
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GRDF Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'GRDF exposes 26 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GRDF
provider_slug: grdf
slug: grdf-agentic-access
source_filename: grdf-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/grdf-adict-openapi.yml, openapi/grdf-opendata-explore-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    connected: 22\n    acting: 4\n  by_consequence:\n    read: 22\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /pce/{id_pce}/donnees_consos_informatives\n  method: get\n  operationId: getPceId_pceDonnees_consos_informatives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pce/{id_pce}/donnees_contractuelles\n  method: get\n  operationId: getPceId_pceDonnees_contractuelles\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pce/{id_pce}/donnees_techniques\n  method: get\n  operationId: getPceId_pceDonnees_techniques\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /droit_acces/{id_droit_acces}\n  method: patch\n  operationId: fin_acces\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pce/{id_pce}/donnees_consos_publiees\n  method: get\n  operationId: getPceId_pceDonnees_consos_publiees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pce/{id_pce}/donnees_injections_publiees\n\
  \  method: get\n  operationId: getPceId_pceDonnees_injections_publiees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /droit_acces/{id_droit_acces}/preuves\n  method: put\n  operationId: preuve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pce/{id_pce}/droit_acces\n  method: put\n  operationId: droit_acces\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /droits_acces\n  method: get\n  operationId: consulter_acces\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /droits_acces\n  method: post\n  operationId: POST /droits_acces\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /catalog/datasets\n  method: get\n  operationId: getDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/exports\n  method: get\n  operationId: listExportFormats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/exports/{format}\n  method: get\n  operationId:\
  \ exportDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/exports/csv\n  method: get\n  operationId: exportCatalogCSV\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/exports/dcat{dcat_ap_format}\n  method: get\n  operationId: exportCatalogDCAT\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/facets\n  method: get\n  operationId: getDatasetsFacets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/datasets/{dataset_id}/records\n  method: get\n  operationId: getRecords\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/datasets/{dataset_id}/exports\n  method: get\n  operationId: listDatasetExportFormats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/datasets/{dataset_id}/exports/{format}\n  method: get\n  operationId: exportRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/datasets/{dataset_id}/exports/csv\n  method: get\n  operationId: exportRecordsCSV\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/datasets/{dataset_id}/exports/parquet\n  method: get\n  operationId: exportRecordsParquet\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/datasets/{dataset_id}/exports/gpx\n  method: get\n  operationId: exportRecordsGPX\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/datasets/{dataset_id}\n  method: get\n  operationId: getDataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/datasets/{dataset_id}/facets\n  method: get\n  operationId: getRecordsFacets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/datasets/{dataset_id}/attachments\n  method: get\n  operationId: getDatasetAttachments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /catalog/datasets/{dataset_id}/records/{record_id}\n  method: get\n  operationId: getRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/grdf/agentic-access/grdf-agentic-access.yml
summary_line: 26 operations · 4 acting
tags:
- Company
- Energy
- Natural Gas
- Utilities
- Smart Metering
- Open Data
- Consumption Data
- France
---
