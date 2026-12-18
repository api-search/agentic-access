---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 12
api_specs:
- filename: detectionsai-authentication-api-openapi.yml
  format: yaml
  label: Detections.ai Authentication API
  slug: detectionsai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectionsai/openapi/detectionsai-authentication-api-openapi.yml
- filename: detectionsai-community-webhooks-api-openapi.yml
  format: yaml
  label: Detections.ai Community webhooks API
  slug: detectionsai-community-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectionsai/openapi/detectionsai-community-webhooks-api-openapi.yml
- filename: detectionsai-nightwatch-webhooks-api-openapi.yml
  format: yaml
  label: Detections.ai Nightwatch webhooks API
  slug: detectionsai-nightwatch-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectionsai/openapi/detectionsai-nightwatch-webhooks-api-openapi.yml
- filename: detectionsai-projects-api-openapi.yml
  format: yaml
  label: Detections.ai Projects API
  slug: detectionsai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectionsai/openapi/detectionsai-projects-api-openapi.yml
- filename: detectionsai-saved-filter-webhooks-api-openapi.yml
  format: yaml
  label: Detections.ai Saved filter webhooks API
  slug: detectionsai-saved-filter-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectionsai/openapi/detectionsai-saved-filter-webhooks-api-openapi.yml
- filename: detectionsai-tasks-api-openapi.yml
  format: yaml
  label: Detections.ai Tasks API
  slug: detectionsai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectionsai/openapi/detectionsai-tasks-api-openapi.yml
- filename: detectionsai-nightwatch-api-openapi.yml
  format: yaml
  label: Detections.ai Nightwatch API
  slug: detectionsai-nightwatch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectionsai/openapi/detectionsai-nightwatch-api-openapi.yml
- filename: detectionsai-webhooks-api-openapi.yml
  format: yaml
  label: Detections.ai Webhooks API
  slug: detectionsai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/detectionsai/openapi/detectionsai-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 12
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Detections.ai Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1-beta/webhooks/test
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1-beta/webhooks/{webhook_id}/test
operation_count: 28
overview: 'Detections.ai exposes 28 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 14 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Detections.ai
provider_slug: detectionsai
slug: detectionsai-agentic-access
source_filename: detectionsai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/detectionsai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 28\n  by_action_class:\n    connected: 12\n    acting: 16\n  by_consequence:\n    read: 12\n    write: 14\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1-beta/projects/{project_id}\n  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1-beta/projects/{project_id}\n  method: patch\n  operationId: updateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1-beta/projects\n  method: post\n  operationId: createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1-beta/projects/{project_id}/generate\n  method: post\n  operationId: generateProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1-beta/whoami\n  method: get\n  operationId: whoami\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1-beta/projects/{project_id}/intel\n  method: get\n  operationId: listProjectIntel\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1-beta/projects/{project_id}/intel\n  method: post\n  operationId: addProjectIntel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1-beta/projects/{project_id}/intel/uploads\n  method: post\n  operationId: prepareProjectIntelFileUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1-beta/projects/{project_id}/intel/uploads/{upload_id}\n  method: post\n  operationId: startProjectIntelFileUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1-beta/projects/{project_id}/detections\n  method: get\n  operationId: listProjectDetections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1-beta/projects/{project_id}/detections/{artifact_id}\n  method: get\n  operationId: getProjectDetection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1-beta/projects/{project_id}/coverage-report\n  method: get\n  operationId: getProjectCoverageReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1-beta/nightwatch/findings/{finding_id}\n  method: get\n  operationId: getNightwatchFinding\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1-beta/nightwatch/findings/{finding_id}/mark\n  method: post\n  operationId: markNightwatchFinding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1-beta/nightwatch/findings/{finding_id}/mark\n\
  \  method: delete\n  operationId: unmarkNightwatchFinding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1-beta/nightwatch/findings/{finding_id}/siem-links\n  method: post\n  operationId: linkNightwatchFindingToSiemAlert\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1-beta/tasks/{task_id}\n  method: get\n  operationId: getTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1-beta/webhooks\n \
  \ method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1-beta/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1-beta/webhooks/{webhook_id}\n  method: get\n  operationId: getWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1-beta/webhooks/{webhook_id}\n  method: patch\n  operationId: updateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1-beta/webhooks/{webhook_id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1-beta/webhooks/unsubscribe\n  method: post\n  operationId: unsubscribeWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1-beta/webhooks/{webhook_id}/test\n  method: post\n  operationId: testWebhook\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1-beta/webhooks/test\n  method: post\n  operationId: testWebhookUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1-beta/webhooks/event-types\n  method: get\n  operationId: listWebhookEventTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1-beta/webhooks/event-types/{event_type}/sample\n\
  \  method: get\n  operationId: getWebhookEventSample\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1-beta/webhooks/event-types/{event_type}/subscribe\n  method: post\n  operationId: subscribeWebhookEventType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/detectionsai/agentic-access/detectionsai-agentic-access.yml
summary_line: 28 operations · 16 acting
tags:
- Company
- Cybersecurity
- Detection Engineering
- Threat Hunting
- Threat Intelligence
- SIEM
- Security Operations
- MCP
---
