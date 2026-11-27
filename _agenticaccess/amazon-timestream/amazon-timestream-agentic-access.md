---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 6
api_specs:
- filename: amazon-timestream-databases-api-openapi.yml
  format: yaml
  label: Amazon Timestream Databases API
  slug: amazon-timestream-databases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-timestream/openapi/amazon-timestream-databases-api-openapi.yml
- filename: amazon-timestream-query-api-openapi.yml
  format: yaml
  label: Amazon Timestream Query API
  slug: amazon-timestream-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-timestream/openapi/amazon-timestream-query-api-openapi.yml
- filename: amazon-timestream-tables-api-openapi.yml
  format: yaml
  label: Amazon Timestream Tables API
  slug: amazon-timestream-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-timestream/openapi/amazon-timestream-tables-api-openapi.yml
- filename: amazon-timestream-write-api-openapi.yml
  format: yaml
  label: Amazon Timestream Write API
  slug: amazon-timestream-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-timestream/openapi/amazon-timestream-write-api-openapi.yml
- filename: amazon-timestream-batch-load-task-api-openapi.yml
  format: yaml
  label: Amazon Timestream Timestream Batch Load Task API
  slug: amazon-timestream-batch-load-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-timestream/openapi/amazon-timestream-batch-load-task-api-openapi.yml
- filename: amazon-timestream-operations-api-openapi.yml
  format: yaml
  label: Amazon Timestream Timestream Operations API
  slug: amazon-timestream-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-timestream/openapi/amazon-timestream-operations-api-openapi.yml
- filename: amazon-timestream-scheduled-query-api-openapi.yml
  format: yaml
  label: Amazon Timestream Timestream Scheduled Query API
  slug: amazon-timestream-scheduled-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-timestream/openapi/amazon-timestream-scheduled-query-api-openapi.yml
- filename: amazon-timestream-db-backup-api-openapi.yml
  format: yaml
  label: Amazon Timestream Timestream Db Backup API
  slug: amazon-timestream-db-backup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-timestream/openapi/amazon-timestream-db-backup-api-openapi.yml
- filename: amazon-timestream-db-cluster-api-openapi.yml
  format: yaml
  label: Amazon Timestream Timestream Db Cluster API
  slug: amazon-timestream-db-cluster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-timestream/openapi/amazon-timestream-db-cluster-api-openapi.yml
- filename: amazon-timestream-db-instance-api-openapi.yml
  format: yaml
  label: Amazon Timestream Timestream Db Instance API
  slug: amazon-timestream-db-instance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-timestream/openapi/amazon-timestream-db-instance-api-openapi.yml
- filename: amazon-timestream-db-parameter-group-api-openapi.yml
  format: yaml
  label: Amazon Timestream Timestream Db Parameter Group API
  slug: amazon-timestream-db-parameter-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-timestream/openapi/amazon-timestream-db-parameter-group-api-openapi.yml
consequence_counts:
  read: 6
  write: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Timestream Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 30
overview: 'Amazon Timestream exposes 30 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 24 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Timestream
provider_slug: amazon-timestream
slug: amazon-timestream-agentic-access
source_filename: amazon-timestream-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-timestream-batch-load-task-api-openapi.yml, openapi/amazon-timestream-databases-api-openapi.yml,\n  openapi/amazon-timestream-operations-api-openapi.yml, openapi/amazon-timestream-query-api-openapi.yml,\n  openapi/amazon-timestream-scheduled-query-api-openapi.yml, openapi/amazon-timestream-tables-api-openapi.yml,\n  openapi/amazon-timestream-write-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 30\n  by_action_class:\n    acting: 24\n    connected: 6\n  by_consequence:\n    write: 24\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /#CreateBatchLoadTask\n  method: post\n  operationId: CreateBatchLoadTask\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeBatchLoadTask\n  method: post\n  operationId: DescribeBatchLoadTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListBatchLoadTasks\n  method: post\n  operationId: ListBatchLoadTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateDatabase\n  method: post\n  operationId: CreateDatabase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteDatabase\n  method: post\n  operationId: DeleteDatabase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeDatabase\n  method: post\n  operationId: DescribeDatabase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListDatabases\n  method: post\n  operationId: ListDatabases\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateDatabase\n  method: post\n  operationId: UpdateDatabase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ResumeBatchLoadTask\n  method: post\n  operationId: ResumeBatchLoadTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#PrepareQuery\n  method: post\n  operationId: PrepareQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeEndpoints\n  method: post\n  operationId: DescribeEndpoints\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListTagsForResource\n  method: post\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#TagResource\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UntagResource\n  method: post\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeAccountSettings\n  method: post\n  operationId: DescribeAccountSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateAccountSettings\n  method: post\n  operationId: UpdateAccountSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CancelQuery\n  method: post\n  operationId: CancelQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#Query\n  method: post\n  operationId: Query\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#CreateScheduledQuery\n  method: post\n  operationId: CreateScheduledQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteScheduledQuery\n  method: post\n  operationId: DeleteScheduledQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeScheduledQuery\n  method: post\n  operationId: DescribeScheduledQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ExecuteScheduledQuery\n  method: post\n  operationId: ExecuteScheduledQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListScheduledQueries\n  method: post\n  operationId: ListScheduledQueries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#UpdateScheduledQuery\n  method: post\n  operationId: UpdateScheduledQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateTable\n  method: post\n  operationId: CreateTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteTable\n  method: post\n  operationId: DeleteTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeTable\n  method: post\n  operationId: DescribeTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListTables\n  method: post\n  operationId: ListTables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /#UpdateTable\n  method: post\n  operationId: UpdateTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#WriteRecords\n  method: post\n  operationId: WriteRecords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-timestream/agentic-access/amazon-timestream-agentic-access.yml
summary_line: 30 operations · 24 acting
tags:
- Amazon Web Services
- Database
- IoT
- Time Series
---
