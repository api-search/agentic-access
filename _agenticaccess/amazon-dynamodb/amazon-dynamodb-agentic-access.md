---
acting_count: 47
action_class_counts:
  acting: 47
  connected: 11
api_specs:
- filename: amazon-dynamodb-batch-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Batch API
  slug: amazon-dynamodb-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-batch-api-openapi.yml
- filename: amazon-dynamodb-items-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Items API
  slug: amazon-dynamodb-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-items-api-openapi.yml
- filename: amazon-dynamodb-queries-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Queries API
  slug: amazon-dynamodb-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-queries-api-openapi.yml
- filename: amazon-dynamodb-tables-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Tables API
  slug: amazon-dynamodb-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-tables-api-openapi.yml
- filename: amazon-dynamodb-transactions-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Transactions API
  slug: amazon-dynamodb-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-transactions-api-openapi.yml
- filename: amazon-dynamodb-backups-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Backups API
  slug: amazon-dynamodb-backups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-backups-api-openapi.yml
- filename: amazon-dynamodb-contributor-insights-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Contributor Insights API
  slug: amazon-dynamodb-contributor-insights-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-contributor-insights-api-openapi.yml
- filename: amazon-dynamodb-exports-imports-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Exports Imports API
  slug: amazon-dynamodb-exports-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-exports-imports-api-openapi.yml
- filename: amazon-dynamodb-global-tables-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Global Tables API
  slug: amazon-dynamodb-global-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-global-tables-api-openapi.yml
- filename: amazon-dynamodb-operations-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Operations API
  slug: amazon-dynamodb-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-operations-api-openapi.yml
- filename: amazon-dynamodb-resource-policies-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Resource Policies API
  slug: amazon-dynamodb-resource-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-resource-policies-api-openapi.yml
- filename: amazon-dynamodb-streams-kinesis-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Streams Kinesis API
  slug: amazon-dynamodb-streams-kinesis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-streams-kinesis-api-openapi.yml
- filename: amazon-dynamodb-tags-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Tags API
  slug: amazon-dynamodb-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-tags-api-openapi.yml
- filename: amazon-dynamodb-ttl-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Ttl API
  slug: amazon-dynamodb-ttl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-ttl-api-openapi.yml
- filename: amazon-dynamodb-bulk-operation-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Bulk Operation API
  slug: amazon-dynamodb-bulk-operation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-bulk-operation-api-openapi.yml
- filename: amazon-dynamodb-cluster-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Cluster API
  slug: amazon-dynamodb-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-cluster-api-openapi.yml
- filename: amazon-dynamodb-parameter-group-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Parameter Group API
  slug: amazon-dynamodb-parameter-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-parameter-group-api-openapi.yml
- filename: amazon-dynamodb-subnet-group-api-openapi.yml
  format: yaml
  label: Amazon DynamoDB Dynamodb Subnet Group API
  slug: amazon-dynamodb-subnet-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-dynamodb/openapi/amazon-dynamodb-subnet-group-api-openapi.yml
consequence_counts:
  read: 11
  safety-critical: 1
  write: 46
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon DynamoDB Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#DisableKinesisStreamingDestination
operation_count: 58
overview: 'Amazon DynamoDB exposes 58 API operations that an AI agent could call, of which 47 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 46 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon DynamoDB
provider_slug: amazon-dynamodb
slug: amazon-dynamodb-agentic-access
source_filename: amazon-dynamodb-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-dynamodb-backups-api-openapi.yml, openapi/amazon-dynamodb-batch-api-openapi.yml,\n  openapi/amazon-dynamodb-contributor-insights-api-openapi.yml, openapi/amazon-dynamodb-exports-imports-api-openapi.yml,\n  openapi/amazon-dynamodb-global-tables-api-openapi.yml, openapi/amazon-dynamodb-items-api-openapi.yml,\n  openapi/amazon-dynamodb-operations-api-openapi.yml, openapi/amazon-dynamodb-queries-api-openapi.yml,\n  openapi/amazon-dynamodb-resource-policies-api-openapi.yml, openapi/amazon-dynamodb-streams-kinesis-api-openapi.yml,\n  openapi/amazon-dynamodb-tables-api-openapi.yml, openapi/amazon-dynamodb-tags-api-openapi.yml,\n  openapi/amazon-dynamodb-transactions-api-openapi.yml, openapi/amazon-dynamodb-ttl-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n\
  \  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 58\n  by_action_class:\n    acting: 47\n    connected: 11\n  by_consequence:\n    write: 46\n    read: 11\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /#CreateBackup\n  method: post\n  operationId: CreateBackup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteBackup\n  method: post\n  operationId: DeleteBackup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeBackup\n  method: post\n\
  \  operationId: DescribeBackup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeContinuousBackups\n  method: post\n  operationId: DescribeContinuousBackups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListBackups\n  method: post\n  operationId: ListBackups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#RestoreTableFromBackup\n  method: post\n  operationId: RestoreTableFromBackup\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#RestoreTableToPointInTime\n  method: post\n  operationId: RestoreTableToPointInTime\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateContinuousBackups\n  method: post\n  operationId: UpdateContinuousBackups\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /#BatchExecuteStatement\n  method: post\n  operationId: BatchExecuteStatement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#BatchGetItem\n  method: post\n  operationId: BatchGetItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#BatchWriteItem\n  method: post\n  operationId: BatchWriteItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeContributorInsights\n  method: post\n  operationId: DescribeContributorInsights\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListContributorInsights\n  method: post\n  operationId: ListContributorInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateContributorInsights\n  method: post\n  operationId: UpdateContributorInsights\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /#DescribeExport\n  method: post\n  operationId: DescribeExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeImport\n  method: post\n  operationId: DescribeImport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ExportTableToPointInTime\n  method: post\n  operationId: ExportTableToPointInTime\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ImportTable\n  method: post\n  operationId: ImportTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListExports\n  method: post\n  operationId: ListExports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListImports\n  method: post\n  operationId: ListImports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateGlobalTable\n  method: post\n  operationId: CreateGlobalTable\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeGlobalTable\n  method: post\n  operationId: DescribeGlobalTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeGlobalTableSettings\n  method: post\n  operationId: DescribeGlobalTableSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListGlobalTables\n\
  \  method: post\n  operationId: ListGlobalTables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateGlobalTable\n  method: post\n  operationId: UpdateGlobalTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateGlobalTableSettings\n  method: post\n  operationId: UpdateGlobalTableSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteItem\n  method: post\n  operationId: DeleteItem\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetItem\n  method: post\n  operationId: GetItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutItem\n  method: post\n  operationId: PutItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateItem\n  method: post\n  operationId: UpdateItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#SearchVectors\n  method: post\n  operationId: SearchVectors\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UntagResource\n  method: post\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ExecuteStatement\n  method: post\n  operationId: ExecuteStatement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n \
  \     - abnormal\n      - high-value\n    audit: required\n- path: /#ExecuteTransaction\n  method: post\n  operationId: ExecuteTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#Query\n  method: post\n  operationId: Query\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#Scan\n  method: post\n  operationId: Scan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteResourcePolicy\n  method: post\n  operationId:\
  \ DeleteResourcePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetResourcePolicy\n  method: post\n  operationId: GetResourcePolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutResourcePolicy\n  method: post\n  operationId: PutResourcePolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeKinesisStreamingDestination\n  method: post\n  operationId: DescribeKinesisStreamingDestination\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DisableKinesisStreamingDestination\n  method: post\n  operationId: DisableKinesisStreamingDestination\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#EnableKinesisStreamingDestination\n  method: post\n  operationId: EnableKinesisStreamingDestination\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateKinesisStreamingDestination\n  method: post\n  operationId: UpdateKinesisStreamingDestination\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateTable\n  method: post\n  operationId: CreateTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteTable\n  method: post\n  operationId: DeleteTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeEndpoints\n  method: post\n  operationId: DescribeEndpoints\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeLimits\n  method: post\n  operationId: DescribeLimits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeTable\n  method: post\n  operationId: DescribeTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeTableReplicaAutoScaling\n  method: post\n  operationId: DescribeTableReplicaAutoScaling\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListTables\n  method: post\n  operationId: ListTables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateTable\n  method: post\n  operationId: UpdateTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateTableReplicaAutoScaling\n  method: post\n  operationId: UpdateTableReplicaAutoScaling\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListTagsOfResource\n  method: post\n  operationId: ListTagsOfResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#TagResource\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#TransactGetItems\n  method: post\n  operationId: TransactGetItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#TransactWriteItems\n  method: post\n  operationId: TransactWriteItems\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeTimeToLive\n  method: post\n  operationId: DescribeTimeToLive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateTimeToLive\n  method: post\n  operationId: UpdateTimeToLive\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-dynamodb/agentic-access/amazon-dynamodb-agentic-access.yml
summary_line: 58 operations · 47 acting · 1 human-in-the-loop
tags:
- Amazon Web Services
- Database
- Document Store
- Key-Value Store
- NoSQL
- Serverless
---
