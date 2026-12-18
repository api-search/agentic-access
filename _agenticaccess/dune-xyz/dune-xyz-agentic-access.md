---
acting_count: 35
action_class_counts:
  acting: 35
  connected: 26
api_specs:
- filename: dune-xyz-content-api-openapi.yml
  format: yaml
  label: Dune Content API
  slug: dune-xyz-content-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-content-api-openapi.yml
- filename: dune-xyz-contracts-api-openapi.yml
  format: yaml
  label: Dune Contracts API
  slug: dune-xyz-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-contracts-api-openapi.yml
- filename: dune-xyz-dashboards-api-openapi.yml
  format: yaml
  label: Dune Dashboards API
  slug: dune-xyz-dashboards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-dashboards-api-openapi.yml
- filename: dune-xyz-datasets-api-openapi.yml
  format: yaml
  label: Dune Datasets API
  slug: dune-xyz-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-datasets-api-openapi.yml
- filename: dune-xyz-endpoints-api-openapi.yml
  format: yaml
  label: Dune Endpoints API
  slug: dune-xyz-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-endpoints-api-openapi.yml
- filename: dune-xyz-execution-api-openapi.yml
  format: yaml
  label: Dune Execution API
  slug: dune-xyz-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-execution-api-openapi.yml
- filename: dune-xyz-folders-api-openapi.yml
  format: yaml
  label: Dune Folders API
  slug: dune-xyz-folders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-folders-api-openapi.yml
- filename: dune-xyz-materialized-views-api-openapi.yml
  format: yaml
  label: Dune Materialized Views API
  slug: dune-xyz-materialized-views-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-materialized-views-api-openapi.yml
- filename: dune-xyz-pipelines-api-openapi.yml
  format: yaml
  label: Dune Pipelines API
  slug: dune-xyz-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-pipelines-api-openapi.yml
- filename: dune-xyz-queries-api-openapi.yml
  format: yaml
  label: Dune Queries API
  slug: dune-xyz-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-queries-api-openapi.yml
- filename: dune-xyz-query-api-openapi.yml
  format: yaml
  label: Dune Query API
  slug: dune-xyz-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-query-api-openapi.yml
- filename: dune-xyz-schedules-api-openapi.yml
  format: yaml
  label: Dune Schedules API
  slug: dune-xyz-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-schedules-api-openapi.yml
- filename: dune-xyz-sql-api-openapi.yml
  format: yaml
  label: Dune Sql API
  slug: dune-xyz-sql-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-sql-api-openapi.yml
- filename: dune-xyz-uploads-api-openapi.yml
  format: yaml
  label: Dune Uploads API
  slug: dune-xyz-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-uploads-api-openapi.yml
- filename: dune-xyz-usage-api-openapi.yml
  format: yaml
  label: Dune Usage API
  slug: dune-xyz-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-usage-api-openapi.yml
- filename: dune-xyz-visualizations-api-openapi.yml
  format: yaml
  label: Dune Visualizations API
  slug: dune-xyz-visualizations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dune-xyz/openapi/dune-xyz-visualizations-api-openapi.yml
consequence_counts:
  read: 26
  write: 35
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Dune Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 61
overview: 'Dune exposes 61 API operations that an AI agent could call, of which 35 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 26 read and 35 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Dune
provider_slug: dune-xyz
slug: dune-xyz-agentic-access
source_filename: dune-xyz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/dune-xyz-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 61\n  by_action_class:\n    acting: 35\n    connected: 26\n  by_consequence:\n    write: 35\n    read: 26\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/content/move\n  method: post\n  operationId: moveContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contracts/decode\n  method: post\n  operationId: submitContractsForDecoding\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/contracts/submissions\n  method: get\n  operationId: listContractSubmissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dashboards\n  method: post\n  operationId: createDashboard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dashboards/by-slug/{owner_handle}/{slug}\n  method: get\n  operationId: getDashboardBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dashboards/{dashboard_id}\n  method: get\n  operationId: getDashboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dashboards/{dashboard_id}\n  method: patch\n  operationId: updateDashboard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dashboards/{dashboard_id}/archive\n  method: post\n  operationId: archiveDashboard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/dashboards/{dashboard_id}/schedule\n  method: delete\n  operationId: deleteDashboardSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dashboards/{dashboard_id}/schedule\n  method: put\n  operationId: setDashboardSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/datasets\n  method: get\n  operationId: listDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /v1/datasets/search\n  method: post\n  operationId: searchDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/search-by-contract\n  method: post\n  operationId: searchDatasetsByContractAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/datasets/{slug}\n  method: get\n  operationId: getDataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/endpoints/{handle}/{endpoint_slug}/results\n  method: get\n  operationId: getCustomEndpointResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/execution/{execution_id}/cancel\n\
  \  method: post\n  operationId: cancelExecution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/execution/{execution_id}/results\n  method: get\n  operationId: getExecutionResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/execution/{execution_id}/results/csv\n  method: get\n  operationId: getExecutionResultsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/execution/{execution_id}/status\n  method: get\n  operationId: getExecutionStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/folders\n  method: get\n  operationId: listFolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/folders\n  method: post\n  operationId: createFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/folders/{folder_id}\n  method: delete\n  operationId: deleteFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/folders/{folder_id}\n\
  \  method: get\n  operationId: getFolder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/folders/{folder_id}\n  method: patch\n  operationId: updateFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/folders/{folder_id}/move\n  method: post\n  operationId: moveFolder\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/materialized-views\n  method: get\n  operationId: listMaterializedViews\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/materialized-views\n  method: post\n  operationId: upsertMaterializedView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/materialized-views/{name}\n  method: delete\n  operationId: deleteMaterializedView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/materialized-views/{name}\n  method: get\n  operationId: getMaterializedView\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/materialized-views/{name}/refresh\n  method: post\n  operationId: refreshMaterializedView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pipelines/execute\n  method: post\n  operationId: executePipeline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pipelines/executions/{pipeline_execution_id}/status\n  method: get\n  operationId: getPipelineExecutionStatus\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/queries\n  method: get\n  operationId: listQueries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/queries/{query_id}/schedule\n  method: delete\n  operationId: deleteQuerySchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/queries/{query_id}/schedule\n  method: put\n  operationId: setQuerySchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/queries/{query_id}/visualizations\n  method: get\n  operationId: listQueryVisualizations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/queries/{query_id}/visualizations\n  method: post\n  operationId: createVisualization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/query\n  method: post\n  operationId: createQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/query/{queryId}\n  method: get\n  operationId: getQuery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/query/{queryId}\n  method: patch\n  operationId: updateQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/query/{queryId}/archive\n  method: post\n  operationId: archiveQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/query/{queryId}/private\n  method: post\n  operationId: makeQueryPrivate\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/query/{queryId}/unarchive\n  method: post\n  operationId: unarchiveQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/query/{queryId}/unprivate\n  method: post\n  operationId: makeQueryPublic\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/query/{query_id}/execute\n  method: post\n  operationId: executeQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/query/{query_id}/pipeline\n  method: get\n  operationId: getQueryPipeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/query/{query_id}/pipeline/execute\n  method: post\n  operationId: executeQueryPipeline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/query/{query_id}/results\n\
  \  method: get\n  operationId: getQueryResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/query/{query_id}/results/csv\n  method: get\n  operationId: getQueryResultsCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/schedules\n  method: get\n  operationId: listSchedules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sql/execute\n  method: post\n  operationId: executeSql\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads\n\
  \  method: get\n  operationId: listUploadedTables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/uploads\n  method: post\n  operationId: createUploadedTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads/csv\n  method: post\n  operationId: uploadCsvTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads/{namespace}/{table_name}\n  method: delete\n  operationId: deleteUploadedTable\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads/{namespace}/{table_name}/clear\n  method: post\n  operationId: clearUploadedTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads/{namespace}/{table_name}/insert\n  method: post\n  operationId: insertUploadedTableRows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/usage\n  method: post\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/visualizations/{visualization_id}\n  method: delete\n  operationId: deleteVisualization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/visualizations/{visualization_id}\n  method: get\n  operationId: getVisualization\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/visualizations/{visualization_id}\n  method: put\n  operationId: updateVisualization\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/dune-xyz/agentic-access/dune-xyz-agentic-access.yml
summary_line: 61 operations · 35 acting
tags:
- Company
- Blockchain
- Onchain Data
- Crypto
- Analytics
- SQL
- Data Warehouse
- Stablecoins
---
