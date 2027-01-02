---
acting_count: 124
action_class_counts:
  acting: 124
  connected: 92
api_specs:
- filename: checkflow-io-auth-api-openapi.yml
  format: yaml
  label: CheckFlow Auth API
  slug: checkflow-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-auth-api-openapi.yml
- filename: checkflow-io-authentication-api-openapi.yml
  format: yaml
  label: CheckFlow Authentication API
  slug: checkflow-io-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-authentication-api-openapi.yml
- filename: checkflow-io-checklist-api-openapi.yml
  format: yaml
  label: CheckFlow Checklist API
  slug: checkflow-io-checklist-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-checklist-api-openapi.yml
- filename: checkflow-io-checklists-api-openapi.yml
  format: yaml
  label: CheckFlow Checklists API
  slug: checkflow-io-checklists-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-checklists-api-openapi.yml
- filename: checkflow-io-devices-api-openapi.yml
  format: yaml
  label: CheckFlow Devices API
  slug: checkflow-io-devices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-devices-api-openapi.yml
- filename: checkflow-io-drafts-api-openapi.yml
  format: yaml
  label: CheckFlow Drafts API
  slug: checkflow-io-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-drafts-api-openapi.yml
- filename: checkflow-io-members-api-openapi.yml
  format: yaml
  label: CheckFlow Members API
  slug: checkflow-io-members-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-members-api-openapi.yml
- filename: checkflow-io-notifications-api-openapi.yml
  format: yaml
  label: CheckFlow Notifications API
  slug: checkflow-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-notifications-api-openapi.yml
- filename: checkflow-io-schedules-api-openapi.yml
  format: yaml
  label: CheckFlow Schedules API
  slug: checkflow-io-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-schedules-api-openapi.yml
- filename: checkflow-io-schema-api-openapi.yml
  format: yaml
  label: CheckFlow Schema API
  slug: checkflow-io-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-schema-api-openapi.yml
- filename: checkflow-io-sync-api-openapi.yml
  format: yaml
  label: CheckFlow Sync API
  slug: checkflow-io-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-sync-api-openapi.yml
- filename: checkflow-io-tags-api-openapi.yml
  format: yaml
  label: CheckFlow Tags API
  slug: checkflow-io-tags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-tags-api-openapi.yml
- filename: checkflow-io-task-api-openapi.yml
  format: yaml
  label: CheckFlow Task API
  slug: checkflow-io-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-task-api-openapi.yml
- filename: checkflow-io-tasks-api-openapi.yml
  format: yaml
  label: CheckFlow Tasks API
  slug: checkflow-io-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-tasks-api-openapi.yml
- filename: checkflow-io-team-api-openapi.yml
  format: yaml
  label: CheckFlow Team API
  slug: checkflow-io-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-team-api-openapi.yml
- filename: checkflow-io-template-api-openapi.yml
  format: yaml
  label: CheckFlow Template API
  slug: checkflow-io-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-template-api-openapi.yml
- filename: checkflow-io-templates-api-openapi.yml
  format: yaml
  label: CheckFlow Templates API
  slug: checkflow-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-templates-api-openapi.yml
- filename: checkflow-io-webhook-api-openapi.yml
  format: yaml
  label: CheckFlow Web Hook API
  slug: checkflow-io-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-webhook-api-openapi.yml
- filename: checkflow-io-webhooks-api-openapi.yml
  format: yaml
  label: CheckFlow Webhooks API
  slug: checkflow-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-webhooks-api-openapi.yml
- filename: checkflow-io-workspace-api-openapi.yml
  format: yaml
  label: CheckFlow Workspace API
  slug: checkflow-io-workspace-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-workspace-api-openapi.yml
- filename: checkflow-io-datasets-api-openapi.yml
  format: yaml
  label: CheckFlow Datasets API
  slug: checkflow-io-datasets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/checkflow-io/openapi/checkflow-io-datasets-api-openapi.yml
consequence_counts:
  physical: 1
  read: 92
  safety-critical: 2
  write: 121
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: CheckFlow Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v3/checklists/{key}/share
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v3/devices/{deviceKey}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/checklists/{checklistKey}/tasks/{taskKey}/fields/{fieldKey}/send
operation_count: 216
overview: 'CheckFlow exposes 216 API operations that an AI agent could call, of which 124 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 92 read, 121 write, 1 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CheckFlow
provider_slug: checkflow-io
slug: checkflow-io-agentic-access
source_filename: checkflow-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/checkflow-io-openapi.yml, openapi/checkflow-io-v1-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 216\n  by_action_class:\n    connected: 92\n    acting: 124\n  by_consequence:\n    read: 92\n    write: 121\n    safety-critical: 2\n    physical: 1\n  human_in_the_loop_required: 2\noperations:\n- path: /v3/auth/test\n  method: get\n  operationId: TestAuth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/checklists\n  method: get\n  operationId: ListChecklists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v3/checklists\n  method: post\n  operationId: CreateChecklist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/checklists/search\n  method: post\n  operationId: SearchChecklists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/checklists/{key}\n  method: get\n  operationId: GetChecklist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/checklists/{key}\n  method: patch\n  operationId: UpdateChecklist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/checklists/{key}\n  method: delete\n  operationId: DeleteChecklist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/checklists/{key}/activity\n  method: get\n  operationId: GetChecklistActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/checklists/{key}/info\n  method: get\n  operationId: GetChecklistInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v3/checklists/{key}/attached-tasks\n  method: get\n  operationId: ListAttachedTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/checklists/{key}/archive\n  method: post\n  operationId: ArchiveChecklist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/checklists/{key}/archive\n  method: delete\n  operationId: UnarchiveChecklist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/checklists/{key}/complete\n\
  \  method: post\n  operationId: CompleteChecklist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/checklists/{key}/complete\n  method: delete\n  operationId: ReopenChecklist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/checklists/{key}/tags\n  method: get\n  operationId: GetChecklistTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/checklists/{key}/tags\n  method: post\n  operationId: AddChecklistTags\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/checklists/{key}/tags\n  method: delete\n  operationId: RemoveChecklistTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/checklists/{key}/share\n  method: get\n  operationId: GetChecklistShare\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/checklists/{key}/share\n  method: put\n  operationId: SetChecklistShare\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/checklists/{key}/share\n  method: delete\n  operationId: StopSharingChecklist\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v3/checklists/views\n  method: get\n  operationId: ListChecklistViews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/checklists/views/{viewKey}/keys\n  method: get\n  operationId: GetChecklistViewKeys\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/data-sets\n  method: get\n  operationId: ListDataSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/data-sets\n  method: post\n  operationId: CreateDataSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/data-sets/{dataSetKey}\n  method: get\n  operationId: GetDataSet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/data-sets/{dataSetKey}\n  method: patch\n  operationId: UpdateDataSet\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/data-sets/{dataSetKey}\n  method: delete\n  operationId: DeleteDataSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/data-sets/{dataSetKey}/fields\n  method: get\n  operationId: ListDataSetFields\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/data-sets/{dataSetKey}/fields\n  method: post\n  operationId: CreateDataSetField\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/data-sets/{dataSetKey}/fields/{fieldKey}\n  method: patch\n  operationId: UpdateDataSetField\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/data-sets/{dataSetKey}/fields/{fieldKey}\n  method: delete\n  operationId: DeleteDataSetField\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/data-sets/{dataSetKey}/records\n\
  \  method: get\n  operationId: ListDataSetRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/data-sets/{dataSetKey}/records\n  method: post\n  operationId: CreateDataSetRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/data-sets/{dataSetKey}/records/{recordKey}\n  method: get\n  operationId: GetDataSetRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/data-sets/{dataSetKey}/records/{recordKey}\n  method: patch\n  operationId: UpdateDataSetRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/data-sets/{dataSetKey}/records/{recordKey}\n  method: delete\n  operationId: DeleteDataSetRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/data-sets/{dataSetKey}/records/bulk\n  method: post\n  operationId: BulkCreateDataSetRecords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/data-sets/{dataSetKey}/records/bulk\n\
  \  method: delete\n  operationId: BulkDeleteDataSetRecords\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/data-sets/{dataSetKey}/views\n  method: get\n  operationId: ListDataSetViews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/data-sets/{dataSetKey}/views\n  method: post\n  operationId: CreateDataSetView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/data-sets/{dataSetKey}/views/{viewKey}\n  method:\
  \ get\n  operationId: GetDataSetView\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/data-sets/{dataSetKey}/views/{viewKey}\n  method: patch\n  operationId: UpdateDataSetView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/data-sets/{dataSetKey}/views/{viewKey}\n  method: delete\n  operationId: DeleteDataSetView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/data-sets/{dataSetKey}/connections\n  method:\
  \ get\n  operationId: ListDataSetConnections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/data-sets/import\n  method: post\n  operationId: CreateDataSetFromCsv\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/data-sets/{dataSetKey}/import\n  method: post\n  operationId: ReplaceDataSetRecordsFromCsv\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/data-sets/{dataSetKey}/export\n  method: get\n  operationId:\
  \ ExportDataSetCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/devices\n  method: post\n  operationId: RegisterDevice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/devices/{deviceKey}\n  method: delete\n  operationId: DeleteDevice\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v3/schema/guide\n  method: get\n  operationId: GetAuthoringGuide\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/schema/document\n  method: get\n  operationId: GetTemplateSchema\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/schema/content-types\n  method: get\n  operationId: ListContentTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/schema/content-types/{type}\n  method: get\n  operationId: DescribeContentType\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/schema/condition-operators\n  method: get\n  operationId: ListConditionOperators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/schema/due-dates\n  method: get\n  operationId: ListDueDateScenarios\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/workspace\n  method: get\n  operationId: GetWorkspaceInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/drafts\n  method: post\n  operationId: CreateDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/drafts\n  method: get\n  operationId: ListDrafts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v3/drafts/{key}\n  method: get\n  operationId: GetDraft\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/drafts/{key}\n  method: put\n  operationId: UpdateDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/drafts/{key}\n  method: patch\n  operationId: PatchDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/drafts/{key}\n  method: delete\n  operationId:\
  \ DeleteDraft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/drafts/{key}/operations\n  method: post\n  operationId: ApplyDraftOperations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/drafts/{key}/validate\n  method: post\n  operationId: ValidateDraft\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/drafts/{key}/commit\n  method: post\n  operationId: CommitDraft\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/drafts/{key}/commit\n  method: get\n  operationId: GetDraftCommit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/members\n  method: get\n  operationId: ListMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/members/{id}\n  method: get\n  operationId: GetMember\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/groups\n  method: get\n  operationId: ListGroups\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/groups/{id}\n  method: get\n  operationId: GetGroup\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/my-work\n  method: get\n  operationId: ListMyWork\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/my-work/snooze\n  method: post\n  operationId: SnoozeTasks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/my-work/snooze\n  method: delete\n  operationId: EndSnoozeTasks\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/my-work/views\n  method: get\n  operationId: ListMyWorkViews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/my-work/views\n  method: post\n  operationId: CreateMyWorkView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/my-work/views/{viewKey}\n  method: get\n  operationId: GetMyWorkView\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v3/my-work/views/{viewKey}\n  method: put\n  operationId: UpdateMyWorkView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/my-work/views/{viewKey}\n  method: delete\n  operationId: DeleteMyWorkView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/me/notifications\n  method: get\n  operationId: GetNotificationSettings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/me/notifications\n\
  \  method: patch\n  operationId: UpdateNotificationSettings\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/schedules\n  method: get\n  operationId: ListSchedules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/schedules\n  method: post\n  operationId: CreateSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/schedules/{id}\n  method: get\n  operationId: GetSchedule\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/schedules/{id}\n  method: patch\n  operationId: UpdateSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/schedules/{id}\n  method: delete\n  operationId: DeleteSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/schedules/{id}/runs\n  method: get\n  operationId: ListScheduleRuns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v3/schedules/{id}/runs/{runId}\n  method: get\n  operationId: GetScheduleRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/schedules/{id}/runs/{runId}\n  method: delete\n  operationId: DeleteScheduleRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/schedules/{id}/runs/{runId}/checklist\n  method: post\n  operationId: CreateScheduleRunChecklist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v3/tasks\n  method: post\n  operationId: RaiseTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/tasks/{taskKey}\n  method: get\n  operationId: GetStandaloneTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/tasks/{taskKey}\n  method: patch\n  operationId: UpdateStandaloneTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/tasks/{taskKey}\n  method: delete\n  operationId:\
  \ DeleteStandaloneTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/tasks/{taskKey}/complete\n  method: post\n  operationId: CompleteStandaloneTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/tasks/{taskKey}/complete\n  method: delete\n  operationId: UncompleteStandaloneTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v3/tasks/{taskKey}/not-applicable\n  method: post\n  operationId: MarkStandaloneTaskNotApplicable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/tasks/{taskKey}/not-applicable\n  method: delete\n  operationId: ClearStandaloneTaskNotApplicable\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/tasks/{taskKey}/snooze\n  method: get\n  operationId: GetStandaloneTaskSnooze\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/tasks/{taskKey}/snooze\n  method: put\n  operationId: SetStandaloneTaskSnooze\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/tasks/{taskKey}/snooze\n  method: delete\n  operationId: EndStandaloneTaskSnooze\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/tasks/{taskKey}/activity\n  method: get\n  operationId: GetStandaloneTaskActivity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v3/tasks/{taskKey}/tags\n  method: get\n  operationId: GetStandaloneTaskTags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/tasks/{taskKey}/tags\n  method: post\n  operationId: AddStandaloneTaskTags\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/tasks/{taskKey}/tags\n  method: delete\n  operationId: RemoveStandaloneTaskTag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v3/tasks/{taskKey}/comments\n  method: get\n  operationId: GetStandaloneTaskComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/tasks/{taskKey}/comments\n  method: post\n  operationId: AddStandaloneTaskComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/tasks/{taskKey}/comments/by-key/{commentKey}/annotations\n  method: put\n  operationId: SetStandaloneTaskCommentAnnotations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v3/tasks/{taskKey}/comments/{commentId}\n  method: delete\n  operationId: RemoveStandaloneTaskComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/tasks/{taskKey}/files\n  method: get\n  operationId: GetStandaloneTaskFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/tasks/{taskKey}/files\n  method: post\n  operationId: AddStandaloneTaskFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n\n\n# --- truncated at 32 KB (63 KB total) ---\n# Full source: https://artifacts.apis.io/checkflow-io/agentic-access/checkflow-io-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/checkflow-io/agentic-access/checkflow-io-agentic-access.yml
summary_line: 216 operations · 124 acting · 2 human-in-the-loop
tags:
- Checklists
- Process Management
- Workflows
- Standard Operating Procedures
- Onboarding
- Compliance
- Task Management
- MCP
- Webhook
---
