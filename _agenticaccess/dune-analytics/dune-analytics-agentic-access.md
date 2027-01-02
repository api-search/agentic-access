---
acting_count: 26
action_class_counts:
  acting: 26
  connected: 23
api_specs:
- filename: dune-analytics-query-api-openapi.yml
  format: yaml
  label: Dune Analytics Query API
  slug: dune-analytics-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-analytics/openapi/dune-analytics-query-api-openapi.yml
- filename: dune-analytics-contracts-api-openapi.yml
  format: yaml
  label: Dune Analytics Contracts API
  slug: dune-analytics-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-analytics/openapi/dune-analytics-contracts-api-openapi.yml
- filename: dune-analytics-dashboards-api-openapi.yml
  format: yaml
  label: Dune Analytics Dashboards API
  slug: dune-analytics-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-analytics/openapi/dune-analytics-dashboards-api-openapi.yml
- filename: dune-analytics-datasets-api-openapi.yml
  format: yaml
  label: Dune Analytics Datasets API
  slug: dune-analytics-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-analytics/openapi/dune-analytics-datasets-api-openapi.yml
- filename: dune-analytics-endpoints-api-openapi.yml
  format: yaml
  label: Dune Analytics Endpoints API
  slug: dune-analytics-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-analytics/openapi/dune-analytics-endpoints-api-openapi.yml
- filename: dune-analytics-materialized-views-api-openapi.yml
  format: yaml
  label: Dune Analytics Materialized Views API
  slug: dune-analytics-materialized-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-analytics/openapi/dune-analytics-materialized-views-api-openapi.yml
- filename: dune-analytics-pipelines-api-openapi.yml
  format: yaml
  label: Dune Analytics Pipelines API
  slug: dune-analytics-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-analytics/openapi/dune-analytics-pipelines-api-openapi.yml
- filename: dune-analytics-queries-api-openapi.yml
  format: yaml
  label: Dune Analytics Queries API
  slug: dune-analytics-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-analytics/openapi/dune-analytics-queries-api-openapi.yml
- filename: dune-analytics-sql-api-openapi.yml
  format: yaml
  label: Dune Analytics Sql API
  slug: dune-analytics-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-analytics/openapi/dune-analytics-sql-api-openapi.yml
- filename: dune-analytics-uploads-api-openapi.yml
  format: yaml
  label: Dune Analytics Uploads API
  slug: dune-analytics-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-analytics/openapi/dune-analytics-uploads-api-openapi.yml
- filename: dune-analytics-usage-api-openapi.yml
  format: yaml
  label: Dune Analytics Usage API
  slug: dune-analytics-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-analytics/openapi/dune-analytics-usage-api-openapi.yml
- filename: dune-analytics-visualizations-api-openapi.yml
  format: yaml
  label: Dune Analytics Visualizations API
  slug: dune-analytics-visualizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-analytics/openapi/dune-analytics-visualizations-api-openapi.yml
- filename: dune-analytics-content-api-openapi.yml
  format: yaml
  label: Dune Analytics Content API
  slug: dune-analytics-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-analytics/openapi/dune-analytics-content-api-openapi.yml
- filename: dune-analytics-folders-api-openapi.yml
  format: yaml
  label: Dune Analytics Folders API
  slug: dune-analytics-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-analytics/openapi/dune-analytics-folders-api-openapi.yml
- filename: dune-analytics-schedules-api-openapi.yml
  format: yaml
  label: Dune Analytics Schedules API
  slug: dune-analytics-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-analytics/openapi/dune-analytics-schedules-api-openapi.yml
- filename: dune-analytics-execution-api-openapi.yml
  format: yaml
  label: Dune Analytics Execution API
  slug: dune-analytics-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-analytics/openapi/dune-analytics-execution-api-openapi.yml
consequence_counts:
  read: 23
  write: 26
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Dune Analytics Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 49
overview: 'Dune Analytics exposes 49 API operations that an AI agent could call, of which 26 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read and 26 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Dune Analytics
provider_slug: dune-analytics
slug: dune-analytics-agentic-access
source_filename: dune-analytics-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/dune-analytics-contracts-api-openapi.yml, openapi/dune-analytics-dashboards-api-openapi.yml,\n  openapi/dune-analytics-datasets-api-openapi.yml, openapi/dune-analytics-endpoints-api-openapi.yml,\n  openapi/dune-analytics-execution-api-openapi.yml, openapi/dune-analytics-materialized-views-api-openapi.yml,\n  openapi/dune-analytics-pipelines-api-openapi.yml, openapi/dune-analytics-queries-api-openapi.yml,\n  openapi/dune-analytics-query-api-openapi.yml, openapi/dune-analytics-sql-api-openapi.yml,\n  openapi/dune-analytics-uploads-api-openapi.yml, openapi/dune-analytics-usage-api-openapi.yml,\n  openapi/dune-analytics-visualizations-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n \
  \ operations: 49\n  by_action_class:\n    acting: 26\n    connected: 23\n  by_consequence:\n    write: 26\n    read: 23\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/contracts/decode\n  method: post\n  operationId: postV1ContractsDecode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contracts/submissions\n  method: get\n  operationId: getV1ContractsSubmissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dashboards\n  method: post\n  operationId: postV1Dashboards\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dashboards/by-slug/{owner_handle}/{slug}\n  method: get\n  operationId: getV1DashboardsBySlugByOwnerHandleBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dashboards/{dashboard_id}\n  method: get\n  operationId: getV1DashboardsByDashboardId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dashboards/{dashboard_id}\n  method: patch\n  operationId: patchV1DashboardsByDashboardId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/dashboards/{dashboard_id}/archive\n  method: post\n  operationId: postV1DashboardsByDashboardIdArchive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datasets\n  method: get\n  operationId: getV1Datasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/search\n  method: post\n  operationId: postV1DatasetsSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/search-by-contract\n  method: post\n  operationId: postV1DatasetsSearchByContract\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/{slug}\n  method: get\n  operationId: getV1DatasetsBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/endpoints/{handle}/{endpoint_slug}/results\n  method: get\n  operationId: getV1EndpointsByHandleByEndpointSlugResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/execution/{execution_id}/cancel\n  method: post\n  operationId: postV1ExecutionByExecutionIdCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/execution/{execution_id}/results\n\
  \  method: get\n  operationId: getV1ExecutionByExecutionIdResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/execution/{execution_id}/results/csv\n  method: get\n  operationId: getV1ExecutionByExecutionIdResultsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/execution/{execution_id}/status\n  method: get\n  operationId: getV1ExecutionByExecutionIdStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/materialized-views\n  method: get\n  operationId: getV1MaterializedViews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/materialized-views\n \
  \ method: post\n  operationId: postV1MaterializedViews\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/materialized-views/{name}\n  method: delete\n  operationId: deleteV1MaterializedViewsByName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/materialized-views/{name}\n  method: get\n  operationId: getV1MaterializedViewsByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/materialized-views/{name}/refresh\n\
  \  method: post\n  operationId: postV1MaterializedViewsByNameRefresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pipelines/execute\n  method: post\n  operationId: postV1PipelinesExecute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pipelines/executions/{pipeline_execution_id}/status\n  method: get\n  operationId: getV1PipelinesExecutionsByPipelineExecutionIdStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/queries\n  method: get\n  operationId: getV1Queries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/queries/{query_id}/visualizations\n  method: get\n  operationId: getV1QueriesByQueryIdVisualizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/queries/{query_id}/visualizations\n  method: post\n  operationId: postV1QueriesByQueryIdVisualizations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/query\n  method: post\n  operationId: postV1Query\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/query/{queryId}\n  method: get\n  operationId: getV1QueryByQueryId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/query/{queryId}\n  method: patch\n  operationId: patchV1QueryByQueryId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/query/{queryId}/archive\n  method: post\n  operationId: postV1QueryByQueryIdArchive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/query/{queryId}/private\n  method: post\n  operationId: postV1QueryByQueryIdPrivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/query/{queryId}/unarchive\n  method: post\n  operationId: postV1QueryByQueryIdUnarchive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/query/{queryId}/unprivate\n  method: post\n  operationId: postV1QueryByQueryIdUnprivate\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/query/{query_id}/execute\n  method: post\n  operationId: postV1QueryByQueryIdExecute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/query/{query_id}/pipeline\n  method: get\n  operationId: getV1QueryByQueryIdPipeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/query/{query_id}/pipeline/execute\n  method: post\n  operationId: postV1QueryByQueryIdPipelineExecute\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/query/{query_id}/results\n  method: get\n  operationId: getV1QueryByQueryIdResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/query/{query_id}/results/csv\n  method: get\n  operationId: getV1QueryByQueryIdResultsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sql/execute\n  method: post\n  operationId: postV1SqlExecute\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads\n  method: get\n  operationId: getV1Uploads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/uploads\n  method: post\n  operationId: postV1Uploads\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads/csv\n  method: post\n  operationId: postV1UploadsCsv\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/uploads/{namespace}/{table_name}\n  method: delete\n  operationId: deleteV1UploadsByNamespaceByTableName\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads/{namespace}/{table_name}/clear\n  method: post\n  operationId: postV1UploadsByNamespaceByTableNameClear\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads/{namespace}/{table_name}/insert\n  method: post\n  operationId: postV1UploadsByNamespaceByTableNameInsert\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage\n  method: post\n  operationId: postV1Usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/visualizations/{visualization_id}\n  method: delete\n  operationId: deleteV1VisualizationsByVisualizationId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/visualizations/{visualization_id}\n  method: get\n  operationId: getV1VisualizationsByVisualizationId\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/visualizations/{visualization_id}\n  method: put\n  operationId: putV1VisualizationsByVisualizationId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/dune-analytics/agentic-access/dune-analytics-agentic-access.yml
summary_line: 49 operations · 26 acting
tags:
- Web3
- Analytics
- SQL
- Dashboards
- Blockchain
- Onchain
- Multi-Chain
- Ethereum
---
