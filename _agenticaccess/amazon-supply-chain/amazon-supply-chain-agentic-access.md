---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 15
api_specs:
- filename: amazon-supply-chain-bill-of-materials-api-openapi.yml
  format: yaml
  label: Amazon Supply Chain Bill of Materials API
  slug: amazon-supply-chain-bill-of-materials-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-supply-chain/openapi/amazon-supply-chain-bill-of-materials-api-openapi.yml
- filename: amazon-supply-chain-data-integration-events-api-openapi.yml
  format: yaml
  label: Amazon Supply Chain Data Integration Events API
  slug: amazon-supply-chain-data-integration-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-supply-chain/openapi/amazon-supply-chain-data-integration-events-api-openapi.yml
- filename: amazon-supply-chain-data-integration-flows-api-openapi.yml
  format: yaml
  label: Amazon Supply Chain Data Integration Flows API
  slug: amazon-supply-chain-data-integration-flows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-supply-chain/openapi/amazon-supply-chain-data-integration-flows-api-openapi.yml
- filename: amazon-supply-chain-instances-api-openapi.yml
  format: yaml
  label: Amazon Supply Chain Instances API
  slug: amazon-supply-chain-instances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-supply-chain/openapi/amazon-supply-chain-instances-api-openapi.yml
- filename: amazon-supply-chain-tags-api-openapi.yml
  format: yaml
  label: Amazon Supply Chain Tags API
  slug: amazon-supply-chain-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-supply-chain/openapi/amazon-supply-chain-tags-api-openapi.yml
- filename: amazon-supply-chain-datalake-api-openapi.yml
  format: yaml
  label: Amazon Supply Chain Datalake API
  slug: amazon-supply-chain-datalake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-supply-chain/openapi/amazon-supply-chain-datalake-api-openapi.yml
- filename: amazon-supply-chain-namespaces-api-openapi.yml
  format: yaml
  label: Amazon Supply Chain Supply Chain Namespaces API
  slug: amazon-supply-chain-namespaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-supply-chain/openapi/amazon-supply-chain-namespaces-api-openapi.yml
- filename: amazon-supply-chain-operations-api-openapi.yml
  format: yaml
  label: Amazon Supply Chain Supply Chain Operations API
  slug: amazon-supply-chain-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-supply-chain/openapi/amazon-supply-chain-operations-api-openapi.yml
consequence_counts:
  physical: 1
  read: 15
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon Supply Chain Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api-data/data-integration/instance/{instanceId}/data-integration-events
operation_count: 32
overview: 'Amazon Supply Chain exposes 32 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 16 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon Supply Chain
provider_slug: amazon-supply-chain
slug: amazon-supply-chain-agentic-access
source_filename: amazon-supply-chain-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-supply-chain-bill-of-materials-api-openapi.yml, openapi/amazon-supply-chain-data-integration-events-api-openapi.yml,\n  openapi/amazon-supply-chain-data-integration-flows-api-openapi.yml, openapi/amazon-supply-chain-datalake-api-openapi.yml,\n  openapi/amazon-supply-chain-instances-api-openapi.yml, openapi/amazon-supply-chain-namespaces-api-openapi.yml,\n  openapi/amazon-supply-chain-operations-api-openapi.yml, openapi/amazon-supply-chain-tags-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    acting: 17\n    connected: 15\n  by_consequence:\n    write: 16\n    read: 15\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n-\
  \ path: /api/configuration/instances/{instanceId}/bill-of-materials-import-jobs\n  method: post\n  operationId: CreateBillOfMaterialsImportJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/configuration/instances/{instanceId}/bill-of-materials-import-jobs/{jobId}\n  method: get\n  operationId: GetBillOfMaterialsImportJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-data/data-integration/instance/{instanceId}/data-integration-events/{eventId}\n  method: get\n  operationId: GetDataIntegrationEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api-data/data-integration/instance/{instanceId}/data-integration-events\n  method: get\n  operationId: ListDataIntegrationEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-data/data-integration/instance/{instanceId}/data-integration-events\n  method: post\n  operationId: SendDataIntegrationEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/data-integration/instance/{instanceId}/data-integration-flows/{name}\n  method: put\n  operationId: CreateDataIntegrationFlow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/data-integration/instance/{instanceId}/data-integration-flows/{name}\n  method: get\n  operationId: GetDataIntegrationFlow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/data-integration/instance/{instanceId}/data-integration-flows/{name}\n  method: patch\n  operationId: UpdateDataIntegrationFlow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/data-integration/instance/{instanceId}/data-integration-flows/{name}\n  method: delete\n  operationId:\
  \ DeleteDataIntegrationFlow\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/data-integration/instance/{instanceId}/data-integration-flows\n  method: get\n  operationId: ListDataIntegrationFlows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/datalake/instance/{instanceId}/namespaces/{namespace}/datasets/{name}\n  method: put\n  operationId: CreateDataLakeDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /api/datalake/instance/{instanceId}/namespaces/{namespace}/datasets/{name}\n  method: get\n  operationId: GetDataLakeDataset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/datalake/instance/{instanceId}/namespaces/{namespace}/datasets/{name}\n  method: patch\n  operationId: UpdateDataLakeDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/datalake/instance/{instanceId}/namespaces/{namespace}/datasets/{name}\n  method: delete\n  operationId: DeleteDataLakeDataset\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/datalake/instance/{instanceId}/namespaces/{namespace}/datasets\n  method: get\n  operationId: ListDataLakeDatasets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/datalake/instance/{instanceId}/namespaces/{name}\n  method: put\n  operationId: CreateDataLakeNamespace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/datalake/instance/{instanceId}/namespaces\n  method: get\n  operationId: ListDataLakeNamespaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/instance\n  method: post\n  operationId: CreateInstance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/instance\n  method: get\n  operationId: ListInstances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/instance/{instanceId}\n  method: get\n  operationId: GetInstance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/instance/{instanceId}\n  method: patch\n  operationId: UpdateInstance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/instance/{instanceId}\n  method: delete\n  operationId: DeleteInstance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/datalake/instance/{instanceId}/namespaces/{name}\n  method: put\n  operationId: CreateDataLakeNamespace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/datalake/instance/{instanceId}/namespaces/{name}\n\
  \  method: get\n  operationId: GetDataLakeNamespace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/datalake/instance/{instanceId}/namespaces/{name}\n  method: patch\n  operationId: UpdateDataLakeNamespace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/datalake/instance/{instanceId}/namespaces/{name}\n  method: delete\n  operationId: DeleteDataLakeNamespace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/datalake/instance/{instanceId}/namespaces\n  method: get\n  operationId: ListDataLakeNamespaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-data/data-integration/instance/{instanceId}/data-integration-flows/{flowName}/executions/{executionId}\n  method: get\n  operationId: GetDataIntegrationFlowExecution\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-data/data-integration/instance/{instanceId}/data-integration-flows/{flowName}/executions\n  method: get\n  operationId: ListDataIntegrationFlowExecutions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tags/{resourceArn}\n  method: get\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/tags/{resourceArn}\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tags/{resourceArn}\n  method: delete\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/amazon-supply-chain/agentic-access/amazon-supply-chain-agentic-access.yml
summary_line: 32 operations · 17 acting
tags:
- Amazon Web Services
- ERP Integration
- Logistics
- Machine Learning
- Supply Chain
---
