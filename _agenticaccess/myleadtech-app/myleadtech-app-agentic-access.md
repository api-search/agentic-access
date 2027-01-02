---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 21
api_specs:
- filename: myleadtech-app-answers-api-openapi.yml
  format: yaml
  label: MyLeadTech Answers API
  slug: myleadtech-app-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myleadtech-app/openapi/myleadtech-app-answers-api-openapi.yml
- filename: myleadtech-app-catalog-api-openapi.yml
  format: yaml
  label: MyLeadTech Catalog API
  slug: myleadtech-app-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myleadtech-app/openapi/myleadtech-app-catalog-api-openapi.yml
- filename: myleadtech-app-documents-api-openapi.yml
  format: yaml
  label: MyLeadTech Documents API
  slug: myleadtech-app-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myleadtech-app/openapi/myleadtech-app-documents-api-openapi.yml
- filename: myleadtech-app-downloads-api-openapi.yml
  format: yaml
  label: MyLeadTech Downloads API
  slug: myleadtech-app-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myleadtech-app/openapi/myleadtech-app-downloads-api-openapi.yml
- filename: myleadtech-app-equipment-api-openapi.yml
  format: yaml
  label: MyLeadTech Equipment API
  slug: myleadtech-app-equipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myleadtech-app/openapi/myleadtech-app-equipment-api-openapi.yml
- filename: myleadtech-app-fault-codes-api-openapi.yml
  format: yaml
  label: MyLeadTech Fault Codes API
  slug: myleadtech-app-fault-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myleadtech-app/openapi/myleadtech-app-fault-codes-api-openapi.yml
- filename: myleadtech-app-health-api-openapi.yml
  format: yaml
  label: MyLeadTech Health API
  slug: myleadtech-app-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myleadtech-app/openapi/myleadtech-app-health-api-openapi.yml
- filename: myleadtech-app-search-api-openapi.yml
  format: yaml
  label: MyLeadTech Search API
  slug: myleadtech-app-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myleadtech-app/openapi/myleadtech-app-search-api-openapi.yml
- filename: myleadtech-app-sources-api-openapi.yml
  format: yaml
  label: MyLeadTech Sources API
  slug: myleadtech-app-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myleadtech-app/openapi/myleadtech-app-sources-api-openapi.yml
- filename: myleadtech-app-usage-api-openapi.yml
  format: yaml
  label: MyLeadTech Usage API
  slug: myleadtech-app-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/myleadtech-app/openapi/myleadtech-app-usage-api-openapi.yml
consequence_counts:
  read: 21
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MyLeadTech Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'MyLeadTech exposes 23 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MyLeadTech
provider_slug: myleadtech-app
slug: myleadtech-app-agentic-access
source_filename: myleadtech-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/myleadtech-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    connected: 21\n    acting: 2\n  by_consequence:\n    read: 21\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /health/live\n  method: get\n  operationId: health_live\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/ready\n  method: get\n  operationId: health_ready\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/equipment/resolve\n  method:\
  \ post\n  operationId: resolve_equipment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search\n  method: post\n  operationId: search_documents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fault-codes/lookup\n  method: post\n  operationId: lookup_fault_code\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources/{source_id}\n  method: get\n  operationId: get_source\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/brands\n\
  \  method: get\n  operationId: list_catalog_brands\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/facets\n  method: get\n  operationId: get_catalog_facets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/models\n  method: get\n  operationId: list_catalog_models\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/models/{product_id}\n  method: get\n  operationId: get_catalog_model\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents/{document_version_id}\n  method: get\n  operationId: get_document\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents/{document_version_id}/file\n  method: get\n  operationId: get_document_file\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents/{document_version_id}/file\n  method: head\n  operationId: head_document_file\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/overview\n  method: get\n  operationId: get_catalog_overview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/browse\n  method: get\n  operationId: browse_catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/documents\n  method: get\n  operationId: list_catalog_documents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/documents/{document_version_id}/reader\n  method: get\n  operationId: get_catalog_reader\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/documents/{document_version_id}/search\n  method: get\n  operationId: search_catalog_document\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog/documents/{document_version_id}/pages/{page_number}/hd\n  method: get\n  operationId: get_catalog_page_hd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents/{document_version_id}/pages/{page_number}\n  method: get\n  operationId: get_document_page\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/answers\n  method: post\n  operationId: answer_question\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage\n  method: get\n  operationId: get_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/downloads/{jeton}\n  method: get\n  operationId: download_page\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/myleadtech-app/agentic-access/myleadtech-app-agentic-access.yml
summary_line: 23 operations · 2 acting
tags:
- HVAC
- Artificial Intelligence
- Troubleshooting
- Service Manuals
- Technology
- Company
---
