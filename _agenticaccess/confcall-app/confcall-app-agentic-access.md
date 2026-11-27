---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 9
api_specs:
- filename: confcall-app-artifacts-api-openapi.yml
  format: yaml
  label: confcall Artifacts API
  slug: confcall-app-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confcall-app/openapi/confcall-app-artifacts-api-openapi.yml
- filename: confcall-app-embed-api-openapi.yml
  format: yaml
  label: confcall Embed API
  slug: confcall-app-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confcall-app/openapi/confcall-app-embed-api-openapi.yml
- filename: confcall-app-recordings-api-openapi.yml
  format: yaml
  label: confcall Recordings API
  slug: confcall-app-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confcall-app/openapi/confcall-app-recordings-api-openapi.yml
- filename: confcall-app-rooms-api-openapi.yml
  format: yaml
  label: confcall Rooms API
  slug: confcall-app-rooms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/confcall-app/openapi/confcall-app-rooms-api-openapi.yml
consequence_counts:
  read: 9
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: confcall Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'confcall exposes 14 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: confcall
provider_slug: confcall-app
slug: confcall-app-agentic-access
source_filename: confcall-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/confcall-app-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    acting: 5\n    connected: 9\n  by_consequence:\n    write: 5\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /api/embed/rooms\n  method: post\n  operationId: createEmbedRoom\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - confcall:history\n    - confcall:rooms\n- path: /api/embed/sessions\n  method: post\n  operationId:\
  \ createEmbedSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - confcall:history\n    - confcall:rooms\n- path: /api/rooms/{roomId}\n  method: get\n  operationId: getRoom\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - confcall:history\n    - confcall:rooms\n- path: /api/rooms/{roomId}\n  method: delete\n  operationId: deleteRoom\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - confcall:history\n\
  \    - confcall:rooms\n- path: /api/rooms/{roomId}/ai-agent/invite\n  method: post\n  operationId: inviteAiAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - confcall:history\n    - confcall:rooms\n- path: /api/rooms/{roomId}/ai-agent/remove\n  method: post\n  operationId: removeAiAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - confcall:history\n    - confcall:rooms\n- path: /api/rooms/{roomId}/ai-agent/status\n  method: get\n  operationId: getAiAgentStatus\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - confcall:history\n    - confcall:rooms\n- path: /api/rooms/{roomId}/artifacts\n  method: get\n  operationId: listRoomArtifacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - confcall:history\n    - confcall:rooms\n- path: /api/artifacts/{sessionId}\n  method: get\n  operationId: getArtifact\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - confcall:history\n    - confcall:rooms\n- path: /api/recordings\n  method: get\n  operationId: listRecordings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - confcall:history\n    -\
  \ confcall:rooms\n- path: /api/recordings/{id}\n  method: get\n  operationId: getRecording\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - confcall:history\n    - confcall:rooms\n- path: /api/recordings/{id}/stream\n  method: get\n  operationId: streamRecording\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - confcall:history\n    - confcall:rooms\n- path: /api/recordings/{id}/download\n  method: get\n  operationId: getRecordingDownload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - confcall:history\n    - confcall:rooms\n- path: /api/recordings/{id}/file\n  method: get\n  operationId: getRecordingFile\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - confcall:history\n    - confcall:rooms\n"
source_yaml_url: https://artifacts.apis.io/confcall-app/agentic-access/confcall-app-agentic-access.yml
summary_line: 14 operations · 5 acting
tags:
- Company
- Video Conferencing
- AI Agents
- Embeddable Widgets
- Telephony
- Transcription
- MCP
- Communications
---
