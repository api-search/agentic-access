---
acting_count: 22
action_class_counts:
  acting: 22
  connected: 18
api_specs:
- filename: amazon-iot-twinmaker-pricingplan-api-openapi.yml
  format: yaml
  label: Amazon IoT TwinMaker Pricingplan API
  slug: amazon-iot-twinmaker-pricingplan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iot-twinmaker/openapi/amazon-iot-twinmaker-pricingplan-api-openapi.yml
- filename: amazon-iot-twinmaker-queries-api-openapi.yml
  format: yaml
  label: Amazon IoT TwinMaker Queries API
  slug: amazon-iot-twinmaker-queries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iot-twinmaker/openapi/amazon-iot-twinmaker-queries-api-openapi.yml
- filename: amazon-iot-twinmaker-sync-jobs-api-openapi.yml
  format: yaml
  label: Amazon IoT TwinMaker Sync Jobs API
  slug: amazon-iot-twinmaker-sync-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iot-twinmaker/openapi/amazon-iot-twinmaker-sync-jobs-api-openapi.yml
- filename: amazon-iot-twinmaker-tags-api-openapi.yml
  format: yaml
  label: Amazon IoT TwinMaker Tags API
  slug: amazon-iot-twinmaker-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iot-twinmaker/openapi/amazon-iot-twinmaker-tags-api-openapi.yml
- filename: amazon-iot-twinmaker-tags-list-api-openapi.yml
  format: yaml
  label: Amazon IoT TwinMaker Tags List API
  slug: amazon-iot-twinmaker-tags-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iot-twinmaker/openapi/amazon-iot-twinmaker-tags-list-api-openapi.yml
- filename: amazon-iot-twinmaker-workspaces-api-openapi.yml
  format: yaml
  label: Amazon IoT TwinMaker Workspaces API
  slug: amazon-iot-twinmaker-workspaces-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iot-twinmaker/openapi/amazon-iot-twinmaker-workspaces-api-openapi.yml
- filename: amazon-iot-twinmaker-workspaces-list-api-openapi.yml
  format: yaml
  label: Amazon IoT TwinMaker Workspaces List API
  slug: amazon-iot-twinmaker-workspaces-list-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iot-twinmaker/openapi/amazon-iot-twinmaker-workspaces-list-api-openapi.yml
- filename: amazon-iot-twinmaker-operations-api-openapi.yml
  format: yaml
  label: Amazon IoT TwinMaker Iot Twinmaker Operations API
  slug: amazon-iot-twinmaker-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/amazon-iot-twinmaker/openapi/amazon-iot-twinmaker-operations-api-openapi.yml
consequence_counts:
  physical: 3
  read: 18
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Amazon IoT TwinMaker Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /metadata-transfer-jobs
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /metadata-transfer-jobs-list
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /metadata-transfer-jobs/{metadataTransferJobId}/cancel
operation_count: 40
overview: 'Amazon IoT TwinMaker exposes 40 API operations that an AI agent could call, of which 22 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read, 19 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Amazon IoT TwinMaker
provider_slug: amazon-iot-twinmaker
slug: amazon-iot-twinmaker-agentic-access
source_filename: amazon-iot-twinmaker-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/amazon-iot-twinmaker-component-types-api-openapi.yml, openapi/amazon-iot-twinmaker-entities-api-openapi.yml,\n  openapi/amazon-iot-twinmaker-entity-properties-api-openapi.yml, openapi/amazon-iot-twinmaker-operations-api-openapi.yml,\n  openapi/amazon-iot-twinmaker-pricingplan-api-openapi.yml, openapi/amazon-iot-twinmaker-queries-api-openapi.yml,\n  openapi/amazon-iot-twinmaker-scenes-api-openapi.yml, openapi/amazon-iot-twinmaker-sync-jobs-api-openapi.yml,\n  openapi/amazon-iot-twinmaker-tags-api-openapi.yml, openapi/amazon-iot-twinmaker-tags-list-api-openapi.yml,\n  openapi/amazon-iot-twinmaker-workspaces-api-openapi.yml, openapi/amazon-iot-twinmaker-workspaces-list-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\n\
  summary:\n  operations: 40\n  by_action_class:\n    acting: 22\n    connected: 18\n  by_consequence:\n    write: 19\n    read: 18\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /workspaces/{workspaceId}/component-types/{componentTypeId}\n  method: post\n  operationId: CreateComponentType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/component-types/{componentTypeId}\n  method: delete\n  operationId: DeleteComponentType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /workspaces/{workspaceId}/component-types/{componentTypeId}\n  method: get\n  operationId: GetComponentType\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/component-types/{componentTypeId}\n  method: put\n  operationId: UpdateComponentType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/entities\n  method: post\n  operationId: CreateEntity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /workspaces/{workspaceId}/entities/{entityId}\n  method: delete\n  operationId: DeleteEntity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/entities/{entityId}\n  method: get\n  operationId: GetEntity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/entities/{entityId}\n  method: put\n  operationId: UpdateEntity\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /workspaces/{workspaceId}/entity-properties\n  method: post\n  operationId: BatchPutPropertyValues\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/entity-properties/value\n  method: post\n  operationId: GetPropertyValue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/entity-properties/history\n  method: post\n  operationId: GetPropertyValueHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata-transfer-jobs/{metadataTransferJobId}/cancel\n  method: put\n\
  \  operationId: CancelMetadataTransferJob\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /metadata-transfer-jobs\n  method: post\n  operationId: CreateMetadataTransferJob\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /metadata-transfer-jobs/{metadataTransferJobId}\n  method: get\n  operationId: GetMetadataTransferJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/entities/{entityId}/components-list\n  method: post\n  operationId: ListComponents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/component-types-list\n  method: post\n  operationId: ListComponentTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/entities-list\n  method: post\n  operationId: ListEntities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metadata-transfer-jobs-list\n  method: post\n  operationId: ListMetadataTransferJobs\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/properties-list\n  method: post\n  operationId: ListProperties\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/scenes-list\n  method: post\n  operationId: ListScenes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/sync-jobs-list\n  method: post\n  operationId: ListSyncJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/sync-jobs/{syncSource}/resources-list\n\
  \  method: post\n  operationId: ListSyncResources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricingplan\n  method: get\n  operationId: GetPricingPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricingplan\n  method: post\n  operationId: UpdatePricingPlan\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /queries/execution\n  method: post\n  operationId: ExecuteQuery\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/scenes\n  method: post\n  operationId: CreateScene\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/scenes/{sceneId}\n  method: delete\n  operationId: DeleteScene\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/scenes/{sceneId}\n  method: get\n  operationId: GetScene\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}/scenes/{sceneId}\n  method: put\n  operationId: UpdateScene\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/sync-jobs/{syncSource}\n  method: post\n  operationId: CreateSyncJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}/sync-jobs/{syncSource}\n  method: delete\n  operationId: DeleteSyncJob\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sync-jobs/{syncSource}\n  method: get\n  operationId: GetSyncJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tags\n  method: post\n  operationId: TagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags\n  method: delete\n  operationId: UntagResource\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tags-list\n  method: post\n  operationId: ListTagsForResource\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}\n  method: post\n  operationId: CreateWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}\n  method: delete\n  operationId: DeleteWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /workspaces/{workspaceId}\n  method: get\n  operationId: GetWorkspace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workspaces/{workspaceId}\n  method: put\n  operationId: UpdateWorkspace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workspaces-list\n  method: post\n  operationId: ListWorkspaces\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/amazon-iot-twinmaker/agentic-access/amazon-iot-twinmaker-agentic-access.yml
summary_line: 40 operations · 22 acting
tags:
- Amazon Web Services
- 3D Visualization
- Digital Twin
- Industrial IoT
- IoT
---
