---
acting_count: 40
action_class_counts:
  acting: 40
  connected: 30
api_specs:
- filename: amazon-athena-data-catalogs-api-openapi.yml
  format: yaml
  label: Amazon Athena Data Catalogs API
  slug: amazon-athena-data-catalogs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-athena/openapi/amazon-athena-data-catalogs-api-openapi.yml
- filename: amazon-athena-databases-api-openapi.yml
  format: yaml
  label: Amazon Athena Databases API
  slug: amazon-athena-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-athena/openapi/amazon-athena-databases-api-openapi.yml
- filename: amazon-athena-named-queries-api-openapi.yml
  format: yaml
  label: Amazon Athena Named Queries API
  slug: amazon-athena-named-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-athena/openapi/amazon-athena-named-queries-api-openapi.yml
- filename: amazon-athena-prepared-statements-api-openapi.yml
  format: yaml
  label: Amazon Athena Prepared Statements API
  slug: amazon-athena-prepared-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-athena/openapi/amazon-athena-prepared-statements-api-openapi.yml
- filename: amazon-athena-query-executions-api-openapi.yml
  format: yaml
  label: Amazon Athena Query Executions API
  slug: amazon-athena-query-executions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-athena/openapi/amazon-athena-query-executions-api-openapi.yml
- filename: amazon-athena-table-metadata-api-openapi.yml
  format: yaml
  label: Amazon Athena Table Metadata API
  slug: amazon-athena-table-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-athena/openapi/amazon-athena-table-metadata-api-openapi.yml
- filename: amazon-athena-tags-api-openapi.yml
  format: yaml
  label: Amazon Athena Tags API
  slug: amazon-athena-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-athena/openapi/amazon-athena-tags-api-openapi.yml
- filename: amazon-athena-work-groups-api-openapi.yml
  format: yaml
  label: Amazon Athena Work Groups API
  slug: amazon-athena-work-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-athena/openapi/amazon-athena-work-groups-api-openapi.yml
- filename: amazon-athena-calculation-execution-api-openapi.yml
  format: yaml
  label: Amazon Athena Athena Calculation Execution API
  slug: amazon-athena-calculation-execution-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-athena/openapi/amazon-athena-calculation-execution-api-openapi.yml
- filename: amazon-athena-capacity-reservation-api-openapi.yml
  format: yaml
  label: Amazon Athena Athena Capacity Reservation API
  slug: amazon-athena-capacity-reservation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-athena/openapi/amazon-athena-capacity-reservation-api-openapi.yml
- filename: amazon-athena-notebook-api-openapi.yml
  format: yaml
  label: Amazon Athena Athena Notebook API
  slug: amazon-athena-notebook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-athena/openapi/amazon-athena-notebook-api-openapi.yml
- filename: amazon-athena-notebook-metadata-api-openapi.yml
  format: yaml
  label: Amazon Athena Athena Notebook Metadata API
  slug: amazon-athena-notebook-metadata-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-athena/openapi/amazon-athena-notebook-metadata-api-openapi.yml
- filename: amazon-athena-operations-api-openapi.yml
  format: yaml
  label: Amazon Athena Athena Operations API
  slug: amazon-athena-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-athena/openapi/amazon-athena-operations-api-openapi.yml
- filename: amazon-athena-session-api-openapi.yml
  format: yaml
  label: Amazon Athena Athena Session API
  slug: amazon-athena-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-athena/openapi/amazon-athena-session-api-openapi.yml
- filename: amazon-athena-system-table-configuration-api-openapi.yml
  format: yaml
  label: Amazon Athena Athena System Table Configuration API
  slug: amazon-athena-system-table-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-athena/openapi/amazon-athena-system-table-configuration-api-openapi.yml
consequence_counts:
  read: 30
  safety-critical: 3
  write: 37
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Athena Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#StopCalculationExecution
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#StopQueryExecution
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#TerminateSession
operation_count: 70
overview: 'Amazon Athena exposes 70 API operations that an AI agent could call, of which 40 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read, 37 write, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Athena
provider_slug: amazon-athena
slug: amazon-athena-agentic-access
source_filename: amazon-athena-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-athena-calculation-execution-api-openapi.yml, openapi/amazon-athena-capacity-reservation-api-openapi.yml,\n  openapi/amazon-athena-data-catalogs-api-openapi.yml, openapi/amazon-athena-databases-api-openapi.yml,\n  openapi/amazon-athena-named-queries-api-openapi.yml, openapi/amazon-athena-notebook-api-openapi.yml,\n  openapi/amazon-athena-notebook-metadata-api-openapi.yml, openapi/amazon-athena-operations-api-openapi.yml,\n  openapi/amazon-athena-prepared-statements-api-openapi.yml, openapi/amazon-athena-query-executions-api-openapi.yml,\n  openapi/amazon-athena-session-api-openapi.yml, openapi/amazon-athena-table-metadata-api-openapi.yml,\n  openapi/amazon-athena-tags-api-openapi.yml, openapi/amazon-athena-work-groups-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review\
  \ and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 70\n  by_action_class:\n    connected: 30\n    acting: 40\n  by_consequence:\n    read: 30\n    write: 37\n    safety-critical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /#GetCalculationExecution\n  method: post\n  operationId: GetCalculationExecution\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListCalculationExecutions\n  method: post\n  operationId: ListCalculationExecutions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#StartCalculationExecution\n  method: post\n  operationId: StartCalculationExecution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#StopCalculationExecution\n  method: post\n  operationId: StopCalculationExecution\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#CancelCapacityReservation\n  method: post\n  operationId: CancelCapacityReservation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateCapacityReservation\n  method: post\n  operationId: CreateCapacityReservation\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteCapacityReservation\n  method: post\n  operationId: DeleteCapacityReservation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetCapacityReservation\n  method: post\n  operationId: GetCapacityReservation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListCapacityReservations\n  method: post\n  operationId: ListCapacityReservations\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateCapacityReservation\n  method: post\n  operationId: UpdateCapacityReservation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateDataCatalog\n  method: post\n  operationId: CreateDataCatalog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteDataCatalog\n  method: post\n  operationId: DeleteDataCatalog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetDataCatalog\n  method: post\n  operationId: GetDataCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListDataCatalogs\n  method: post\n  operationId: ListDataCatalogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateDataCatalog\n  method: post\n  operationId: UpdateDataCatalog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /#GetDatabase\n  method: post\n  operationId: GetDatabase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListDatabases\n  method: post\n  operationId: ListDatabases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#BatchGetNamedQuery\n  method: post\n  operationId: BatchGetNamedQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateNamedQuery\n  method: post\n  operationId: CreateNamedQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteNamedQuery\n  method: post\n  operationId: DeleteNamedQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetNamedQuery\n  method: post\n  operationId: GetNamedQuery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListNamedQueries\n  method: post\n  operationId: ListNamedQueries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateNamedQuery\n  method: post\n  operationId: UpdateNamedQuery\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateNotebook\n  method: post\n  operationId: CreateNotebook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteNotebook\n  method: post\n  operationId: DeleteNotebook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ExportNotebook\n\
  \  method: post\n  operationId: ExportNotebook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ImportNotebook\n  method: post\n  operationId: ImportNotebook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateNotebook\n  method: post\n  operationId: UpdateNotebook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /#GetNotebookMetadata\n  method: post\n  operationId: GetNotebookMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListNotebookMetadata\n  method: post\n  operationId: ListNotebookMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateNotebookMetadata\n  method: post\n  operationId: UpdateNotebookMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#TerminateSession\n  method: post\n  operationId: TerminateSession\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#CreatePresignedNotebookUrl\n  method: post\n  operationId: CreatePresignedNotebookUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetCalculationExecutionCode\n  method: post\n  operationId: GetCalculationExecutionCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#GetCalculationExecutionStatus\n  method: post\n  operationId: GetCalculationExecutionStatus\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#GetCapacityAssignmentConfiguration\n  method: post\n  operationId: GetCapacityAssignmentConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutCapacityAssignmentConfiguration\n  method: post\n  operationId: PutCapacityAssignmentConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetQueryResults\n  method: post\n  operationId: GetQueryResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#GetQueryRuntimeStatistics\n\
  \  method: post\n  operationId: GetQueryRuntimeStatistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#GetResourceDashboard\n  method: post\n  operationId: GetResourceDashboard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#GetSessionEndpoint\n  method: post\n  operationId: GetSessionEndpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetSessionStatus\n  method: post\n  operationId: GetSessionStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListApplicationDPUSizes\n  method: post\n  operationId: ListApplicationDPUSizes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListEngineVersions\n  method: post\n  operationId: ListEngineVersions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListExecutors\n  method: post\n  operationId: ListExecutors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListNotebookSessions\n  method: post\n  operationId: ListNotebookSessions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#TagResource\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UntagResource\n  method: post\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#BatchGetPreparedStatement\n  method: post\n  operationId: BatchGetPreparedStatement\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreatePreparedStatement\n  method: post\n  operationId: CreatePreparedStatement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeletePreparedStatement\n  method: post\n  operationId: DeletePreparedStatement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /#GetPreparedStatement\n  method: post\n  operationId: GetPreparedStatement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListPreparedStatements\n  method: post\n  operationId: ListPreparedStatements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdatePreparedStatement\n  method: post\n  operationId: UpdatePreparedStatement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#BatchGetQueryExecution\n  method: post\n  operationId: BatchGetQueryExecution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetQueryExecution\n  method: post\n  operationId: GetQueryExecution\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListQueryExecutions\n  method: post\n  operationId: ListQueryExecutions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#StartQueryExecution\n  method: post\n  operationId: StartQueryExecution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /#StopQueryExecution\n  method: post\n  operationId: StopQueryExecution\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#GetSession\n  method: post\n  operationId: GetSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListSessions\n  method: post\n  operationId: ListSessions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#StartSession\n  method: post\n  operationId: StartSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetTableMetadata\n  method: post\n  operationId: GetTableMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListTableMetadata\n  method: post\n  operationId: ListTableMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListTagsForResource\n  method: post\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateWorkGroup\n  method: post\n  operationId: CreateWorkGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteWorkGroup\n  method: post\n  operationId: DeleteWorkGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetWorkGroup\n  method: post\n  operationId: GetWorkGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /#ListWorkGroups\n  method: post\n  operationId: ListWorkGroups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateWorkGroup\n  method: post\n  operationId: UpdateWorkGroup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-athena/agentic-access/amazon-athena-agentic-access.yml
summary_line: 70 operations · 40 acting · 3 human-in-the-loop
tags:
- Amazon Athena
- SQL
- Analytics
- Serverless
- Amazon Web Services
---
