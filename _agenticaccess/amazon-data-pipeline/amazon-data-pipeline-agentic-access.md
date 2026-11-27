---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 5
api_specs:
- filename: amazon-data-pipeline-pipeline-objects-api-openapi.yml
  format: yaml
  label: Amazon Data Pipeline Objects API
  slug: amazon-data-pipeline-pipeline-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-data-pipeline/openapi/amazon-data-pipeline-pipeline-objects-api-openapi.yml
- filename: amazon-data-pipeline-pipeline-runs-api-openapi.yml
  format: yaml
  label: Amazon Data Pipeline Runs API
  slug: amazon-data-pipeline-pipeline-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-data-pipeline/openapi/amazon-data-pipeline-pipeline-runs-api-openapi.yml
- filename: amazon-data-pipeline-pipelines-api-openapi.yml
  format: yaml
  label: Amazon Data Pipeline Pipelines API
  slug: amazon-data-pipeline-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-data-pipeline/openapi/amazon-data-pipeline-pipelines-api-openapi.yml
- filename: amazon-data-pipeline-tags-api-openapi.yml
  format: yaml
  label: Amazon Data Pipeline Tags API
  slug: amazon-data-pipeline-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-data-pipeline/openapi/amazon-data-pipeline-tags-api-openapi.yml
- filename: amazon-data-pipeline-operations-api-openapi.yml
  format: yaml
  label: Amazon Data Pipeline Data Pipeline Operations API
  slug: amazon-data-pipeline-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-data-pipeline/openapi/amazon-data-pipeline-operations-api-openapi.yml
consequence_counts:
  read: 5
  write: 17
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Data Pipeline Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 22
overview: 'Amazon Data Pipeline exposes 22 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 17 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Data Pipeline
provider_slug: amazon-data-pipeline
slug: amazon-data-pipeline-agentic-access
source_filename: amazon-data-pipeline-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-data-pipeline-operations-api-openapi.yml, openapi/amazon-data-pipeline-pipeline-objects-api-openapi.yml,\n  openapi/amazon-data-pipeline-pipeline-runs-api-openapi.yml, openapi/amazon-data-pipeline-pipelines-api-openapi.yml,\n  openapi/amazon-data-pipeline-tags-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    acting: 17\n    connected: 5\n  by_consequence:\n    write: 17\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /#ActivatePipeline\n  method: post\n  operationId: ActivatePipeline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeactivatePipeline\n  method: post\n  operationId: DeactivatePipeline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#EvaluateExpression\n  method: post\n  operationId: EvaluateExpression\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#PollForTask\n  method: post\n  operationId: PollForTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#QueryObjects\n  method: post\n  operationId: QueryObjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ReportTaskProgress\n  method: post\n  operationId: ReportTaskProgress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ReportTaskRunnerHeartbeat\n  method: post\n  operationId: ReportTaskRunnerHeartbeat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#SetStatus\n  method: post\n  operationId: SetStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#SetTaskStatus\n  method: post\n  operationId: SetTaskStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetPipelineDefinition\n  method: post\n  operationId: GetPipelineDefinition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#PutPipelineDefinition\n  method: post\n  operationId: PutPipelineDefinition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ValidatePipelineDefinition\n  method: post\n  operationId: ValidatePipelineDefinition\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ActivatePipeline\n  method: post\n  operationId: ActivatePipeline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /#DeactivatePipeline\n  method: post\n  operationId: DeactivatePipeline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#QueryObjects\n  method: post\n  operationId: QueryObjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#DescribeObjects\n  method: post\n  operationId: DescribeObjects\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreatePipeline\n  method: post\n\
  \  operationId: CreatePipeline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeletePipeline\n  method: post\n  operationId: DeletePipeline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribePipelines\n  method: post\n  operationId: DescribePipelines\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /#ListPipelines\n  method: post\n  operationId: ListPipelines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#AddTags\n  method: post\n  operationId: AddTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#RemoveTags\n  method: post\n  operationId: RemoveTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-data-pipeline/agentic-access/amazon-data-pipeline-agentic-access.yml
summary_line: 22 operations · 17 acting
tags:
- Amazon Web Services
- Data Processing
- ETL
- Workflows
- Data Pipeline
- Automation
---
