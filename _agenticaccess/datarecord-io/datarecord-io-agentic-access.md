---
acting_count: 0
action_class_counts:
  connected: 11
api_specs:
- filename: datarecord-io-category-api-api-openapi.yml
  format: yaml
  label: DataRecord Category API
  slug: datarecord-io-category-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-category-api-api-openapi.yml
- filename: datarecord-io-changes-api-openapi.yml
  format: yaml
  label: DataRecord Changes API
  slug: datarecord-io-changes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-changes-api-openapi.yml
- filename: datarecord-io-datarecord-api-api-openapi.yml
  format: yaml
  label: DataRecord DataRecord API
  slug: datarecord-io-datarecord-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-datarecord-api-api-openapi.yml
- filename: datarecord-io-datasets-api-openapi.yml
  format: yaml
  label: DataRecord Datasets API
  slug: datarecord-io-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-datasets-api-openapi.yml
- filename: datarecord-io-demo-api-openapi.yml
  format: yaml
  label: DataRecord Demo API
  slug: datarecord-io-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-demo-api-openapi.yml
- filename: datarecord-io-export-api-openapi.yml
  format: yaml
  label: DataRecord Export API
  slug: datarecord-io-export-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-export-api-openapi.yml
- filename: datarecord-io-history-api-openapi.yml
  format: yaml
  label: DataRecord History API
  slug: datarecord-io-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-history-api-openapi.yml
- filename: datarecord-io-meta-api-openapi.yml
  format: yaml
  label: DataRecord Meta API
  slug: datarecord-io-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-meta-api-openapi.yml
- filename: datarecord-io-search-api-openapi.yml
  format: yaml
  label: DataRecord Search API
  slug: datarecord-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-search-api-openapi.yml
- filename: datarecord-io-stats-api-openapi.yml
  format: yaml
  label: DataRecord Stats API
  slug: datarecord-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datarecord-io/openapi/datarecord-io-stats-api-openapi.yml
consequence_counts:
  read: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: DataRecord Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'DataRecord exposes 11 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: DataRecord
provider_slug: datarecord-io
slug: datarecord-io-agentic-access
source_filename: datarecord-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/datarecord-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 11\n  by_consequence:\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/{category}\n  method: get\n  operationId: listCategoryRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{category}/{id}\n  method: get\n  operationId: getCategoryRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{category}/changes\n  method: get\n  operationId:\
  \ listCategoryChanges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{category}/history\n  method: get\n  operationId: getCategoryRecordHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{category}/meta\n  method: get\n  operationId: getCategoryMeta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/{category}/export\n  method: get\n  operationId: exportCategoryRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1\n  method: get\n  operationId: listCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets\n  method: get\n  operationId: listDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/{id}/records\n  method: get\n  operationId: listDatasetRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: getSearchExample\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/datarecord-io/agentic-access/datarecord-io-agentic-access.yml
summary_line: 11 operations
tags:
- Company
- Web Data
- Datasets
- Price Data
- Job Postings
- Real Estate
- MCP
- Data Marketplace
---
