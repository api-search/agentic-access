---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 15
api_specs:
- filename: workday-report-writer-agentdefinition-api-openapi.yml
  format: yaml
  label: Workday Report Writer Agent Definition API
  slug: workday-report-writer-agentdefinition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-report-writer/openapi/workday-report-writer-agentdefinition-api-openapi.yml
- filename: workday-report-writer-buckets-api-openapi.yml
  format: yaml
  label: Workday Report Writer Buckets API
  slug: workday-report-writer-buckets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-report-writer/openapi/workday-report-writer-buckets-api-openapi.yml
- filename: workday-report-writer-custom-reports-api-openapi.yml
  format: yaml
  label: Workday Report Writer Custom Reports API
  slug: workday-report-writer-custom-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-report-writer/openapi/workday-report-writer-custom-reports-api-openapi.yml
- filename: workday-report-writer-data-change-tasks-api-openapi.yml
  format: yaml
  label: Workday Report Writer Data Change Tasks API
  slug: workday-report-writer-data-change-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-report-writer/openapi/workday-report-writer-data-change-tasks-api-openapi.yml
- filename: workday-report-writer-data-sources-api-openapi.yml
  format: yaml
  label: Workday Report Writer Data Sources API
  slug: workday-report-writer-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-report-writer/openapi/workday-report-writer-data-sources-api-openapi.yml
- filename: workday-report-writer-datasets-api-openapi.yml
  format: yaml
  label: Workday Report Writer Datasets API
  slug: workday-report-writer-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-report-writer/openapi/workday-report-writer-datasets-api-openapi.yml
- filename: workday-report-writer-query-execution-api-openapi.yml
  format: yaml
  label: Workday Report Writer Query Execution API
  slug: workday-report-writer-query-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-report-writer/openapi/workday-report-writer-query-execution-api-openapi.yml
- filename: workday-report-writer-tables-api-openapi.yml
  format: yaml
  label: Workday Report Writer Tables API
  slug: workday-report-writer-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workday-report-writer/openapi/workday-report-writer-tables-api-openapi.yml
consequence_counts:
  read: 15
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Workday Report Writer Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 21
overview: 'Workday Report Writer exposes 21 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Workday Report Writer
provider_slug: workday-report-writer
slug: workday-report-writer-agentic-access
source_filename: workday-report-writer-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/workday-report-writer-agentdefinition-api-openapi.yml, openapi/workday-report-writer-buckets-api-openapi.yml,\n  openapi/workday-report-writer-custom-reports-api-openapi.yml, openapi/workday-report-writer-data-change-tasks-api-openapi.yml,\n  openapi/workday-report-writer-data-sources-api-openapi.yml, openapi/workday-report-writer-datasets-api-openapi.yml,\n  openapi/workday-report-writer-query-execution-api-openapi.yml, openapi/workday-report-writer-tables-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 21\n  by_action_class:\n    connected: 15\n    acting: 6\n  by_consequence:\n    read: 15\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /agentDefinition\n\
  \  method: get\n  operationId: getAgentDefinition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /agentDefinition\n  method: post\n  operationId: postAgentDefinition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /buckets\n  method: get\n  operationId: listBuckets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets\n  method: post\n  operationId: createBucket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /buckets/{bucketId}\n  method: get\n  operationId: getBucket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /buckets/{bucketId}/files\n  method: post\n  operationId: uploadFileToBucket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /buckets/{bucketId}/complete\n  method: post\n  operationId: completeBucket\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /{reportOwner}/{reportName}\n  method: get\n  operationId: executeCustomReportAsService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataChangeTasks\n  method: get\n  operationId: listDataChangeTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataChangeTasks/{taskId}\n  method: get\n  operationId: getDataChangeTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataSources\n  method: get\n  operationId: listDataSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataSources/{dataSourceId}\n  method: get\n  operationId:\
  \ getDataSource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataSources/{dataSourceId}/fields\n  method: get\n  operationId: listDataSourceFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dataSources/{dataSourceId}/filters\n  method: get\n  operationId: listDataSourceFilters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets\n  method: get\n  operationId: listDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasets/{datasetId}\n  method: get\n  operationId: getDataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /data\n  method: get\n  operationId: executeWqlQuery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tables\n  method: get\n  operationId: listTables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tables\n  method: post\n  operationId: createTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tables/{tableId}\n  method: get\n  operationId: getTable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /tables/{tableId}\n  method: patch\n  operationId: updateTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/workday-report-writer/agentic-access/workday-report-writer-agentic-access.yml
summary_line: 21 operations · 6 acting
tags:
- Analytics
- Enterprise
- ERP
- Finance
- HRMS
- Reporting
- Software-as-a-Service
---
