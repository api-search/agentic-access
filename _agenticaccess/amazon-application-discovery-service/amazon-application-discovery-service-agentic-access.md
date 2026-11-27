---
acting_count: 25
action_class_counts:
  acting: 25
  connected: 3
api_specs:
- filename: amazon-application-discovery-service-agents-api-openapi.yml
  format: yaml
  label: Amazon Application Discovery Service Agents API
  slug: amazon-application-discovery-service-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-discovery-service/openapi/amazon-application-discovery-service-agents-api-openapi.yml
- filename: amazon-application-discovery-service-applications-api-openapi.yml
  format: yaml
  label: Amazon Application Discovery Service Applications API
  slug: amazon-application-discovery-service-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-discovery-service/openapi/amazon-application-discovery-service-applications-api-openapi.yml
- filename: amazon-application-discovery-service-configurations-api-openapi.yml
  format: yaml
  label: Amazon Application Discovery Service Configurations API
  slug: amazon-application-discovery-service-configurations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-discovery-service/openapi/amazon-application-discovery-service-configurations-api-openapi.yml
- filename: amazon-application-discovery-service-exports-api-openapi.yml
  format: yaml
  label: Amazon Application Discovery Service Exports API
  slug: amazon-application-discovery-service-exports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-discovery-service/openapi/amazon-application-discovery-service-exports-api-openapi.yml
- filename: amazon-application-discovery-service-imports-api-openapi.yml
  format: yaml
  label: Amazon Application Discovery Service Imports API
  slug: amazon-application-discovery-service-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-discovery-service/openapi/amazon-application-discovery-service-imports-api-openapi.yml
- filename: amazon-application-discovery-service-tags-api-openapi.yml
  format: yaml
  label: Amazon Application Discovery Service Tags API
  slug: amazon-application-discovery-service-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-discovery-service/openapi/amazon-application-discovery-service-tags-api-openapi.yml
- filename: amazon-application-discovery-service-operations-api-openapi.yml
  format: yaml
  label: Amazon Application Discovery Service Application Discovery Service Operations API
  slug: amazon-application-discovery-service-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-application-discovery-service/openapi/amazon-application-discovery-service-operations-api-openapi.yml
consequence_counts:
  read: 3
  safety-critical: 2
  write: 23
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Application Discovery Service Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#StopContinuousExport
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /#StopDataCollectionByAgentIds
operation_count: 28
overview: 'Amazon Application Discovery Service exposes 28 API operations that an AI agent could call, of which 25 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 23 write, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Application Discovery Service
provider_slug: amazon-application-discovery-service
slug: amazon-application-discovery-service-agentic-access
source_filename: amazon-application-discovery-service-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-application-discovery-service-agents-api-openapi.yml, openapi/amazon-application-discovery-service-applications-api-openapi.yml,\n  openapi/amazon-application-discovery-service-configurations-api-openapi.yml, openapi/amazon-application-discovery-service-exports-api-openapi.yml,\n  openapi/amazon-application-discovery-service-imports-api-openapi.yml, openapi/amazon-application-discovery-service-operations-api-openapi.yml,\n  openapi/amazon-application-discovery-service-tags-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    acting: 25\n    connected: 3\n  by_consequence:\n    write: 23\n    read: 3\n    safety-critical: 2\n  human_in_the_loop_required:\
  \ 2\noperations:\n- path: /#BatchDeleteAgents\n  method: post\n  operationId: BatchDeleteAgents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeAgents\n  method: post\n  operationId: DescribeAgents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#CreateApplication\n  method: post\n  operationId: CreateApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteApplications\n  method: post\n  operationId: DeleteApplications\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#UpdateApplication\n  method: post\n  operationId: UpdateApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeConfigurations\n  method: post\n  operationId: DescribeConfigurations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ExportConfigurations\n  method: post\n  operationId: ExportConfigurations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#ListConfigurations\n  method: post\n  operationId: ListConfigurations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#DescribeContinuousExports\n  method: post\n  operationId: DescribeContinuousExports\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#StartContinuousExport\n  method: post\n  operationId: StartContinuousExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#StopContinuousExport\n  method: post\n  operationId: StopContinuousExport\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#DescribeExportTasks\n  method: post\n  operationId: DescribeExportTasks\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#StartExportTask\n  method: post\n  operationId: StartExportTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#BatchDeleteImportData\n  method: post\n  operationId: BatchDeleteImportData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeImportTasks\n  method: post\n\
  \  operationId: DescribeImportTasks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#StartImportTask\n  method: post\n  operationId: StartImportTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#AssociateConfigurationItemsToApplication\n  method: post\n  operationId: AssociateConfigurationItemsToApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /#DisassociateConfigurationItemsFromApplication\n  method: post\n  operationId: DisassociateConfigurationItemsFromApplication\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeBatchDeleteConfigurationTask\n  method: post\n  operationId: DescribeBatchDeleteConfigurationTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#StartBatchDeleteConfigurationTask\n  method: post\n  operationId: StartBatchDeleteConfigurationTask\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeExportConfigurations\n  method: post\n  operationId: DescribeExportConfigurations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#GetDiscoverySummary\n  method: post\n  operationId: GetDiscoverySummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#ListServerNeighbors\n  method: post\n  operationId: ListServerNeighbors\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#StartDataCollectionByAgentIds\n  method: post\n  operationId: StartDataCollectionByAgentIds\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#StopDataCollectionByAgentIds\n  method: post\n  operationId: StopDataCollectionByAgentIds\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /#CreateTags\n  method: post\n  operationId: CreateTags\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DeleteTags\n  method: post\n  operationId: DeleteTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#DescribeTags\n  method: post\n  operationId: DescribeTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-application-discovery-service/agentic-access/amazon-application-discovery-service-agentic-access.yml
summary_line: 28 operations · 25 acting · 2 human-in-the-loop
tags:
- Amazon Application Discovery Service
- Migration
- Discovery
- Infrastructure
- Amazon Web Services
---
