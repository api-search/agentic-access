---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 8
api_specs:
- filename: ninox-fields-api-openapi.yml
  format: yaml
  label: Ninox Fields API
  slug: ninox-fields-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ninox/openapi/ninox-fields-api-openapi.yml
- filename: ninox-modules-api-openapi.yml
  format: yaml
  label: Ninox Modules API
  slug: ninox-modules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ninox/openapi/ninox-modules-api-openapi.yml
- filename: ninox-records-api-openapi.yml
  format: yaml
  label: Ninox Records API
  slug: ninox-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ninox/openapi/ninox-records-api-openapi.yml
- filename: ninox-tables-api-openapi.yml
  format: yaml
  label: Ninox Tables API
  slug: ninox-tables-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ninox/openapi/ninox-tables-api-openapi.yml
- filename: ninox-workspace-api-openapi.yml
  format: yaml
  label: Ninox Workspace API
  slug: ninox-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ninox/openapi/ninox-workspace-api-openapi.yml
consequence_counts:
  read: 8
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ninox Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 23
overview: 'Ninox exposes 23 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 15 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ninox
provider_slug: ninox
slug: ninox-agentic-access
source_filename: ninox-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/ninox-fields-api-openapi.yml, openapi/ninox-modules-api-openapi.yml, openapi/ninox-records-api-openapi.yml,\n  openapi/ninox-tables-api-openapi.yml, openapi/ninox-workspace-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    acting: 15\n    connected: 8\n  by_consequence:\n    write: 15\n    read: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/workspace/{workspaceId}/modules/{moduleName}/tables/{tableName}/fields\n  method: post\n  operationId: FieldsV1Controller_createField\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspace/{workspaceId}/modules/{moduleName}/tables/{tableName}/fields\n  method: get\n  operationId: FieldsV1Controller_getFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspace/{workspaceId}/modules/{moduleName}/tables/{tableName}/fields/batch\n  method: post\n  operationId: FieldsV1Controller_createFieldsBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspace/{workspaceId}/modules/{moduleName}/tables/{tableName}/fields/batch\n  method: delete\n  operationId: FieldsV1Controller_deleteFieldsBatch\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspace/{workspaceId}/modules/{moduleName}/tables/{tableName}/fields/{fieldName}\n  method: delete\n  operationId: FieldsV1Controller_deleteField\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspace/{workspaceId}/modules/{moduleName}/tables/{tableName}/fields/{fieldName}\n  method: get\n  operationId: FieldsV1Controller_getField\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/v1/workspace/{workspaceId}/modules/{moduleName}/tables/{tableName}/fields/{fieldName}\n  method: patch\n  operationId: FieldsV1Controller_updateField\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspace/{workspaceId}/modules\n  method: post\n  operationId: ModulesV1Controller_createModule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspace/{workspaceId}/modules\n  method: get\n  operationId: ModulesV1Controller_getModules\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspace/{workspaceId}/modules/{moduleName}\n  method: delete\n  operationId: ModulesV1Controller_deleteModule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspace/{workspaceId}/modules/{moduleName}\n  method: get\n  operationId: ModulesV1Controller_getModule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspace/{workspaceId}/modules/{moduleName}\n  method: patch\n  operationId: ModulesV1Controller_updateModule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspace/{workspaceId}/modules/{moduleName}/tables/{tableName}/records\n  method: post\n  operationId: RowsV1Controller_addRows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspace/{workspaceId}/modules/{moduleName}/tables/{tableName}/records\n  method: delete\n  operationId: RowsV1Controller_deleteRows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /api/v1/workspace/{workspaceId}/modules/{moduleName}/tables/{tableName}/records\n  method: get\n  operationId: RowsV1Controller_getRows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspace/{workspaceId}/modules/{moduleName}/tables/{tableName}/records\n  method: patch\n  operationId: RowsV1Controller_updateRows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspace/{workspaceId}/modules/{moduleName}/tables/{tableName}/records/import/csv\n  method: post\n  operationId: RowsV1Controller_importCSV\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspace/{workspaceId}/modules/{moduleName}/tables\n  method: post\n  operationId: TablesV1Controller_createTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspace/{workspaceId}/modules/{moduleName}/tables\n  method: get\n  operationId: TablesV1Controller_getTables\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspace/{workspaceId}/modules/{moduleName}/tables/{tableName}\n  method: delete\n  operationId: TablesV1Controller_deleteTable\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspace/{workspaceId}/modules/{moduleName}/tables/{tableName}\n  method: get\n  operationId: TablesV1Controller_getTable\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/workspace/{workspaceId}/modules/{moduleName}/tables/{tableName}\n  method: patch\n  operationId: TablesV1Controller_updateTable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/workspace/{workspaceId}\n\
  \  method: get\n  operationId: WorkspacesV1Controller_getWorkspace\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ninox/agentic-access/ninox-agentic-access.yml
summary_line: 23 operations · 15 acting
tags:
- Company
- Low-Code
- Database
- No-Code
- Application Development
- Workflow Automation
- Business Apps
- Productivity
---
