---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 17
api_specs:
- filename: amazon-entity-resolution-matchingworkflows-api-openapi.yml
  format: yaml
  label: Amazon Entity Resolution Matchingworkflows API
  slug: amazon-entity-resolution-matchingworkflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-entity-resolution/openapi/amazon-entity-resolution-matchingworkflows-api-openapi.yml
- filename: amazon-entity-resolution-schemas-api-openapi.yml
  format: yaml
  label: Amazon Entity Resolution Schemas API
  slug: amazon-entity-resolution-schemas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-entity-resolution/openapi/amazon-entity-resolution-schemas-api-openapi.yml
- filename: amazon-entity-resolution-tags-api-openapi.yml
  format: yaml
  label: Amazon Entity Resolution Tags API
  slug: amazon-entity-resolution-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-entity-resolution/openapi/amazon-entity-resolution-tags-api-openapi.yml
- filename: amazon-entity-resolution-idmappingworkflows-api-openapi.yml
  format: yaml
  label: Amazon Entity Resolution Entity Resolution Idmappingworkflows API
  slug: amazon-entity-resolution-idmappingworkflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-entity-resolution/openapi/amazon-entity-resolution-idmappingworkflows-api-openapi.yml
- filename: amazon-entity-resolution-idnamespaces-api-openapi.yml
  format: yaml
  label: Amazon Entity Resolution Entity Resolution Idnamespaces API
  slug: amazon-entity-resolution-idnamespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-entity-resolution/openapi/amazon-entity-resolution-idnamespaces-api-openapi.yml
- filename: amazon-entity-resolution-jobs-api-openapi.yml
  format: yaml
  label: Amazon Entity Resolution Entity Resolution Jobs API
  slug: amazon-entity-resolution-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-entity-resolution/openapi/amazon-entity-resolution-jobs-api-openapi.yml
- filename: amazon-entity-resolution-operations-api-openapi.yml
  format: yaml
  label: Amazon Entity Resolution Entity Resolution Operations API
  slug: amazon-entity-resolution-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-entity-resolution/openapi/amazon-entity-resolution-operations-api-openapi.yml
- filename: amazon-entity-resolution-policies-api-openapi.yml
  format: yaml
  label: Amazon Entity Resolution Entity Resolution Policies API
  slug: amazon-entity-resolution-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-entity-resolution/openapi/amazon-entity-resolution-policies-api-openapi.yml
consequence_counts:
  read: 17
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Entity Resolution Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 38
overview: 'Amazon Entity Resolution exposes 38 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read and 21 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Entity Resolution
provider_slug: amazon-entity-resolution
slug: amazon-entity-resolution-agentic-access
source_filename: amazon-entity-resolution-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-entity-resolution-idmappingworkflows-api-openapi.yml, openapi/amazon-entity-resolution-idnamespaces-api-openapi.yml,\n  openapi/amazon-entity-resolution-jobs-api-openapi.yml, openapi/amazon-entity-resolution-matchingworkflows-api-openapi.yml,\n  openapi/amazon-entity-resolution-operations-api-openapi.yml, openapi/amazon-entity-resolution-policies-api-openapi.yml,\n  openapi/amazon-entity-resolution-schemas-api-openapi.yml, openapi/amazon-entity-resolution-tags-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 38\n  by_action_class:\n    acting: 21\n    connected: 17\n  by_consequence:\n    write: 21\n    read: 17\n  human_in_the_loop_required: 0\noperations:\n-\
  \ path: /idmappingworkflows\n  method: post\n  operationId: CreateIdMappingWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /idmappingworkflows\n  method: get\n  operationId: ListIdMappingWorkflows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /idmappingworkflows/{workflowName}\n  method: delete\n  operationId: DeleteIdMappingWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /idmappingworkflows/{workflowName}\n\
  \  method: get\n  operationId: GetIdMappingWorkflow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /idmappingworkflows/{workflowName}\n  method: put\n  operationId: UpdateIdMappingWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /idnamespaces\n  method: post\n  operationId: CreateIdNamespace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /idnamespaces\n  method: get\n  operationId: ListIdNamespaces\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /idnamespaces/{idNamespaceName}\n  method: delete\n  operationId: DeleteIdNamespace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /idnamespaces/{idNamespaceName}\n  method: get\n  operationId: GetIdNamespace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /idnamespaces/{idNamespaceName}\n  method: put\n  operationId: UpdateIdNamespace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /idmappingworkflows/{workflowName}/jobs/{jobId}\n  method: get\n  operationId: GetIdMappingJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /matchingworkflows/{workflowName}/jobs/{jobId}\n  method: get\n  operationId: GetMatchingJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /idmappingworkflows/{workflowName}/jobs\n  method: get\n  operationId: ListIdMappingJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /idmappingworkflows/{workflowName}/jobs\n  method: post\n  operationId: StartIdMappingJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /matchingworkflows/{workflowName}/jobs\n  method: get\n  operationId: ListMatchingJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /matchingworkflows/{workflowName}/jobs\n  method: post\n  operationId: StartMatchingJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /matchingworkflows\n  method: post\n  operationId: CreateMatchingWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /matchingworkflows\n  method: get\n  operationId: ListMatchingWorkflows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /matchingworkflows/{workflowName}\n  method: delete\n  operationId: DeleteMatchingWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /matchingworkflows/{workflowName}\n  method: get\n  operationId: GetMatchingWorkflow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /matchingworkflows/{workflowName}\n  method: put\n  operationId: UpdateMatchingWorkflow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /matchingworkflows/{workflowName}/uniqueids\n  method: delete\n  operationId: BatchDeleteUniqueId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /matchingworkflows/{workflowName}/generateMatches\n  method: post\n  operationId: GenerateMatchId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /matchingworkflows/{workflowName}/matches\n  method: post\n  operationId: GetMatchId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providerservices/{providerName}/{providerServiceName}\n  method: get\n  operationId: GetProviderService\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /providerservices\n  method: get\n  operationId: ListProviderServices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /policies/{arn}/{statementId}\n  method: post\n  operationId: AddPolicyStatement\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /policies/{arn}/{statementId}\n  method: delete\n  operationId: DeletePolicyStatement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /policies/{arn}\n  method: get\n  operationId: GetPolicy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /policies/{arn}\n  method: put\n  operationId: PutPolicy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schemas\n  method: post\n  operationId: CreateSchemaMapping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schemas\n  method: get\n  operationId: ListSchemaMappings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schemas/{schemaName}\n  method: delete\n  operationId: DeleteSchemaMapping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /schemas/{schemaName}\n  method: get\n  operationId: GetSchemaMapping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /schemas/{schemaName}\n  method: put\n  operationId: UpdateSchemaMapping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{resourceArn}\n  method: get\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags/{resourceArn}\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags/{resourceArn}\n  method: delete\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-entity-resolution/agentic-access/amazon-entity-resolution-agentic-access.yml
summary_line: 38 operations · 21 acting
tags:
- Amazon Web Services
- Data Integration
- Data Matching
- Entity Resolution
- Machine Learning
---
