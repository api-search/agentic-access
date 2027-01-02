---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 11
api_specs:
- filename: zetaris-auth-api-openapi.yml
  format: yaml
  label: Zetaris Auth API
  slug: zetaris-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetaris/openapi/zetaris-auth-api-openapi.yml
- filename: zetaris-datacatalog-api-openapi.yml
  format: yaml
  label: Zetaris Data Catalog API
  slug: zetaris-datacatalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetaris/openapi/zetaris-datacatalog-api-openapi.yml
- filename: zetaris-datamart-api-openapi.yml
  format: yaml
  label: Zetaris Data Mart API
  slug: zetaris-datamart-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetaris/openapi/zetaris-datamart-api-openapi.yml
- filename: zetaris-db-query-api-openapi.yml
  format: yaml
  label: Zetaris DB Query API
  slug: zetaris-db-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetaris/openapi/zetaris-db-query-api-openapi.yml
- filename: zetaris-lightningdatabase-api-openapi.yml
  format: yaml
  label: Zetaris Lightning Database API
  slug: zetaris-lightningdatabase-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetaris/openapi/zetaris-lightningdatabase-api-openapi.yml
- filename: zetaris-pipeline-api-openapi.yml
  format: yaml
  label: Zetaris Pipeline API
  slug: zetaris-pipeline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zetaris/openapi/zetaris-pipeline-api-openapi.yml
consequence_counts:
  read: 11
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Zetaris Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'Zetaris exposes 20 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 9 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Zetaris
provider_slug: zetaris
slug: zetaris-agentic-access
source_filename: zetaris-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: generated\nsource: openapi/zetaris-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 11\n    acting: 9\n  by_consequence:\n    read: 11\n    write: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1.0/auth/login\n  method: get\n  operationId: OrgUserLogin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1.0/auth/refresh\n  method: get\n  operationId: RefreshToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1.0/catalog/databases/{Database\
  \ Name}/tables/{table name}/tags\n  method: get\n  operationId: ListTableTag\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1.0/catalog/databases/{Database Name}/tables/{Table Name}/tags\n  method: post\n  operationId: TagTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1.0/catalog/databases/{Database Name}/tables/{table name}/tags/{tag}\n  method: delete\n  operationId: UntagTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1.0/datamart\n  method: get\n  operationId: ListDataMarts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1.0/datamart/{DataMartId}/tables\n  method: get\n  operationId: ListDataMartTables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1.0/lightning-database/databases\n  method: get\n  operationId: ListLightningDatabase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1.0/lightning-database/databases/{Database Name}/file-store-tables\n  method: get\n  operationId: ListFileStoreTableByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1.0/lightning-database/databases/{Database Name}/file-store-tables/{Table Name}/columns\n  method: get\n  operationId: ListFileStoreTableColumnsByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1.0/pipeline/containers\n  method: get\n  operationId: ListPipelineContainer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1.0/pipeline/containers/{PipelineContainerId}/relations\n  method: get\n  operationId: ListPipelineRelation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1.0/pipeline/containers/{PipelineContainerId}/relations/{PipelineRelationId}\n  method: delete\n  operationId: DeletePipelineRelation\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1.0/pipeline/containers/{PipelineContainerId}/relations/{PipelineRelationId}\n  method: patch\n  operationId: PatchPipelineRelation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1.0/pipeline/containers/{PipelineContainerId}/relations/{PipelineRelationId}/execute\n  method: post\n  operationId: ExecutePipelineRelation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1.0/pipeline/clone\n  method: post\n  operationId: ClonePipelineRelation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1.0/pipeline/import\n  method: post\n  operationId: ImportPipelineRelation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1.0/query/sql/start\n  method: post\n  operationId: OpenSqlQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1.0/query/sql/close/{queryToken}\n  method: delete\n  operationId: CloseSqlQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1.0/query/sql/page\n  method: get\n  operationId: PageSqlQuery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/zetaris/agentic-access/zetaris-agentic-access.yml
summary_line: 20 operations · 9 acting
tags:
- Company
- Data Virtualization
- Data Analytics
- Artificial Intelligence
- Data Lakehouse
- Data Governance
- Query Federation
---
