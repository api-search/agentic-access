---
acting_count: 25
action_class_counts:
  acting: 25
  connected: 18
api_specs:
- filename: datanika-io-catalog-api-openapi.yml
  format: yaml
  label: Datanika Catalog API
  slug: datanika-io-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-catalog-api-openapi.yml
- filename: datanika-io-connections-api-openapi.yml
  format: yaml
  label: Datanika Connections API
  slug: datanika-io-connections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-connections-api-openapi.yml
- filename: datanika-io-import-api-openapi.yml
  format: yaml
  label: Datanika Import API
  slug: datanika-io-import-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-import-api-openapi.yml
- filename: datanika-io-notifications-api-openapi.yml
  format: yaml
  label: Datanika Notifications API
  slug: datanika-io-notifications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-notifications-api-openapi.yml
- filename: datanika-io-pipelines-api-openapi.yml
  format: yaml
  label: Datanika Pipelines API
  slug: datanika-io-pipelines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-pipelines-api-openapi.yml
- filename: datanika-io-runs-api-openapi.yml
  format: yaml
  label: Datanika Runs API
  slug: datanika-io-runs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-runs-api-openapi.yml
- filename: datanika-io-schedules-api-openapi.yml
  format: yaml
  label: Datanika Schedules API
  slug: datanika-io-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-schedules-api-openapi.yml
- filename: datanika-io-transformations-api-openapi.yml
  format: yaml
  label: Datanika Transformations API
  slug: datanika-io-transformations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-transformations-api-openapi.yml
- filename: datanika-io-uploads-api-openapi.yml
  format: yaml
  label: Datanika Uploads API
  slug: datanika-io-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/datanika-io/openapi/datanika-io-uploads-api-openapi.yml
consequence_counts:
  read: 18
  write: 25
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Datanika Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 43
overview: 'Datanika exposes 43 API operations that an AI agent could call, of which 25 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 25 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Datanika
provider_slug: datanika-io
slug: datanika-io-agentic-access
source_filename: datanika-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/datanika-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 43\n  by_action_class:\n    connected: 18\n    acting: 25\n  by_consequence:\n    read: 18\n    write: 25\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/connections\n  method: get\n  operationId: getApiV1Connections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/connections\n  method: post\n  operationId: postApiV1Connections\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/connections/{id}\n  method: get\n  operationId: getApiV1ConnectionsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/connections/{id}\n  method: put\n  operationId: putApiV1ConnectionsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/connections/{id}\n  method: delete\n  operationId: deleteApiV1ConnectionsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/uploads\n  method: get\n  operationId: getApiV1Uploads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/uploads\n  method: post\n  operationId: postApiV1Uploads\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/uploads/{id}\n  method: get\n  operationId: getApiV1UploadsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/uploads/{id}\n  method: put\n  operationId: putApiV1UploadsById\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/uploads/{id}\n  method: delete\n  operationId: deleteApiV1UploadsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pipelines\n  method: get\n  operationId: getApiV1Pipelines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pipelines\n  method: post\n  operationId: postApiV1Pipelines\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pipelines/{id}\n  method: get\n  operationId: getApiV1PipelinesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/pipelines/{id}\n  method: put\n  operationId: putApiV1PipelinesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pipelines/{id}\n  method: delete\n  operationId: deleteApiV1PipelinesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transformations\n  method: get\n  operationId: getApiV1Transformations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transformations\n  method: post\n  operationId: postApiV1Transformations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transformations/{id}\n  method: get\n  operationId: getApiV1TransformationsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transformations/{id}\n\
  \  method: put\n  operationId: putApiV1TransformationsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transformations/{id}\n  method: delete\n  operationId: deleteApiV1TransformationsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/schedules\n  method: get\n  operationId: getApiV1Schedules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/schedules\n  method: post\n  operationId: postApiV1Schedules\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/schedules/{id}\n  method: get\n  operationId: getApiV1SchedulesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/schedules/{id}\n  method: put\n  operationId: putApiV1SchedulesById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/schedules/{id}\n  method: delete\n  operationId: deleteApiV1SchedulesById\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/connections/{id}/test\n  method: post\n  operationId: postApiV1ConnectionsByIdTest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/uploads/{id}/run\n  method: post\n  operationId: postApiV1UploadsByIdRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/pipelines/{id}/run\n\
  \  method: post\n  operationId: postApiV1PipelinesByIdRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transformations/{id}/run\n  method: post\n  operationId: postApiV1TransformationsByIdRun\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transformations/{id}/compile\n  method: post\n  operationId: postApiV1TransformationsByIdCompile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/transformations/{id}/preview\n  method: post\n  operationId: postApiV1TransformationsByIdPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/runs\n  method: get\n  operationId: getApiV1Runs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/runs/{id}\n  method: get\n  operationId: getApiV1RunsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/runs/{id}/logs\n  method: get\n  operationId: getApiV1RunsByIdLogs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /api/v1/runs/{id}/cancel\n  method: post\n  operationId: postApiV1RunsByIdCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/notifications/channels\n  method: get\n  operationId: getApiV1NotificationsChannels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/notifications/channels\n  method: post\n  operationId: postApiV1NotificationsChannels\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/notifications/channels/{id}\n  method: get\n  operationId: getApiV1NotificationsChannelsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/notifications/channels/{id}\n  method: put\n  operationId: putApiV1NotificationsChannelsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/notifications/channels/{id}\n  method: delete\n  operationId: deleteApiV1NotificationsChannelsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/import\n  method: post\n  operationId: postApiV1Import\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/catalog\n  method: get\n  operationId: getApiV1Catalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/catalog/{id}\n  method: get\n  operationId: getApiV1CatalogById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/datanika-io/agentic-access/datanika-io-agentic-access.yml
summary_line: 43 operations · 25 acting
tags:
- Company
- Data Pipeline
- ELT
- dbt
- Data Integration
- Open Source
- MCP
- AI Agents
---
