---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 19
api_specs:
- filename: goformz-files-api-openapi.yml
  format: yaml
  label: GoFormz Files API
  slug: goformz-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goformz/openapi/goformz-files-api-openapi.yml
- filename: goformz-formz-api-openapi.yml
  format: yaml
  label: GoFormz Formz API
  slug: goformz-formz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goformz/openapi/goformz-formz-api-openapi.yml
- filename: goformz-groups-api-openapi.yml
  format: yaml
  label: GoFormz Groups API
  slug: goformz-groups-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goformz/openapi/goformz-groups-api-openapi.yml
- filename: goformz-queue-api-openapi.yml
  format: yaml
  label: GoFormz Queue API
  slug: goformz-queue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goformz/openapi/goformz-queue-api-openapi.yml
- filename: goformz-templates-api-openapi.yml
  format: yaml
  label: GoFormz Templates API
  slug: goformz-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goformz/openapi/goformz-templates-api-openapi.yml
- filename: goformz-users-api-openapi.yml
  format: yaml
  label: GoFormz Users API
  slug: goformz-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goformz/openapi/goformz-users-api-openapi.yml
- filename: goformz-webhooks-api-openapi.yml
  format: yaml
  label: GoFormz Webhooks API
  slug: goformz-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goformz/openapi/goformz-webhooks-api-openapi.yml
- filename: goformz-data-sources-api-openapi.yml
  format: yaml
  label: GoFormz Data Sources API
  slug: goformz-data-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/goformz/openapi/goformz-data-sources-api-openapi.yml
consequence_counts:
  read: 19
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: GoFormz Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 38
overview: 'GoFormz exposes 38 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read and 19 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GoFormz
provider_slug: goformz
slug: goformz-agentic-access
source_filename: goformz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: generated\nsource: openapi/goformz-api-settings-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 38\n  by_action_class:\n    connected: 19\n    acting: 19\n  by_consequence:\n    read: 19\n    write: 19\n  human_in_the_loop_required: 0\noperations:\n- path: /datasources\n  method: get\n  operationId: get-a-list-of-data-sources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasources/\n  method: post\n  operationId: create-a-data-source\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasources/{dataSourceId}/rows\n  method: post\n  operationId: create-a-data-source-row\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasources/{dataSourceId}/rows\n  method: get\n  operationId: get-a-list-of-data-source-rows\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasources/{dataSourceId}/rows/batch\n  method: post\n  operationId: batch-create-data-source-rows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n  \
  \  escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasources/{dataSourceId}/rows/batch\n  method: patch\n  operationId: batch-update-data-source-rows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasources/{dataSourceId}/rows/batch\n  method: delete\n  operationId: batch-delete-data-source-rows\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasources/{dataSourceId}/rows/{rowId}\n  method: get\n  operationId: get-a-data-source-row\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /datasources/{dataSourceId}/rows/{rowId}\n  method: patch\n  operationId: update-an-existing-data-source-row\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasources/{dataSourceId}/rows/{rowId}\n  method: delete\n  operationId: delete-a-data-source-row\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasources/{id}\n  method: patch\n  operationId: update-an-existing-data-source-1\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /datasources/{id}/\n  method: get\n  operationId: get-a-data-source\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /files\n  method: post\n  operationId: uploading-a-file\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files/{id}\n  method: get\n  operationId: retrieving-a-file\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /formz\n  method: post\n  operationId: create-a-form\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /formz\n  method: get\n  operationId: get-a-list-of-formz\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /formz/{formId}/exports\n  method: post\n  operationId: export-a-form-to-pdf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /formz/{formId}/exports/{exportId}\n\
  \  method: get\n  operationId: get-metadata-for-an-exported-pdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /formz/{formId}/publicforms\n  method: post\n  operationId: post_formz-formid-publicforms\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /formz/{id}\n  method: get\n  operationId: get_formz-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /formz/{id}\n  method: patch\n  operationId: update-an-existing-form\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /formz/{id}\n  method: delete\n  operationId: delete-a-form\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /formz/{id}/status\n  method: post\n  operationId: re-open-a-form\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /formz/{id}/transfer\n  method: post\n  operationId: get-metadata-for-an-exported-pdf-1\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups\n  method: get\n  operationId: get-a-list-of-groups\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /groups/{id}\n  method: get\n  operationId: get-a-group\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /queue/{id}\n  method: get\n  operationId: get-the-status-of-resource-being-processed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates\n  method: get\n  operationId: get-a-list-of-templates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{id}\n\
  \  method: get\n  operationId: get-a-template\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{templateId}/formz\n  method: get\n  operationId: get-a-list-of-formz-for-a-template\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{templateId}/publicforms\n  method: post\n  operationId: post_templates-templateid-publicforms\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /users\n  method: get\n  operationId: get-a-list-of-users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{id}\n  method: get\n  operationId: get-a-user\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: get\n  operationId: get-webhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks\n  method: post\n  operationId: create-a-webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: get\n  operationId: get-a-webhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /webhooks/{id}\n  method: put\n  operationId: update-an-existing-webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/{id}\n  method: delete\n  operationId: delete-a-webhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/goformz/agentic-access/goformz-agentic-access.yml
summary_line: 38 operations · 19 acting
tags:
- Mobile Forms
- Field Data
- Enterprise Software
- Automation
- Compliance
---
