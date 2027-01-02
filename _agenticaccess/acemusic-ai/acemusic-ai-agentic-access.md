---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 7
api_specs:
- filename: acemusic-ai-dl-api-openapi.yml
  format: yaml
  label: ACE Music Dl API
  slug: acemusic-ai-dl-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acemusic-ai/openapi/acemusic-ai-dl-api-openapi.yml
- filename: acemusic-ai-guide-api-openapi.yml
  format: yaml
  label: ACE Music Guide API
  slug: acemusic-ai-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acemusic-ai/openapi/acemusic-ai-guide-api-openapi.yml
- filename: acemusic-ai-tasks-api-openapi.yml
  format: yaml
  label: ACE Music Tasks API
  slug: acemusic-ai-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acemusic-ai/openapi/acemusic-ai-tasks-api-openapi.yml
- filename: acemusic-ai-uploads-api-openapi.yml
  format: yaml
  label: ACE Music Uploads API
  slug: acemusic-ai-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/acemusic-ai/openapi/acemusic-ai-uploads-api-openapi.yml
consequence_counts:
  read: 7
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ACE Music Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'ACE Music exposes 10 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ACE Music
provider_slug: acemusic-ai
slug: acemusic-ai-agentic-access
source_filename: acemusic-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/acemusic-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 7\n    acting: 3\n  by_consequence:\n    read: 7\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/guide\n  method: get\n  operationId: getGuide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks\n  method: get\n  operationId: listTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks\n  method: post\n  operationId: submitTask\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads\n  method: get\n  operationId: listUploads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/uploads\n  method: post\n  operationId: uploadAudio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dl/{token}\n  method: get\n  operationId: downloadResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n   \
  \ token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{task_id}\n  method: get\n  operationId: getTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/uploads/{upload_id}\n  method: get\n  operationId: getUpload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/uploads/{upload_id}\n  method: delete\n  operationId: deleteUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads/{upload_id}/content\n  method: get\n  operationId: downloadUpload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/acemusic-ai/agentic-access/acemusic-ai-agentic-access.yml
summary_line: 10 operations · 3 acting
tags:
- Company
- Music
- Generative AI
- Audio
- Music Generation
- Transcription
- MCP
- AI
---
