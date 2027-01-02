---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 15
api_specs:
- filename: echowave-io-account-api-openapi.yml
  format: yaml
  label: EchoWave Account API
  slug: echowave-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-account-api-openapi.yml
- filename: echowave-io-clips-api-openapi.yml
  format: yaml
  label: EchoWave Clips API
  slug: echowave-io-clips-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-clips-api-openapi.yml
- filename: echowave-io-media-api-openapi.yml
  format: yaml
  label: EchoWave Media API
  slug: echowave-io-media-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-media-api-openapi.yml
- filename: echowave-io-projects-api-openapi.yml
  format: yaml
  label: EchoWave Projects API
  slug: echowave-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-projects-api-openapi.yml
- filename: echowave-io-renders-api-openapi.yml
  format: yaml
  label: EchoWave Renders API
  slug: echowave-io-renders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-renders-api-openapi.yml
- filename: echowave-io-segments-api-openapi.yml
  format: yaml
  label: EchoWave Segments API
  slug: echowave-io-segments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-segments-api-openapi.yml
- filename: echowave-io-status-api-openapi.yml
  format: yaml
  label: EchoWave Status API
  slug: echowave-io-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-status-api-openapi.yml
- filename: echowave-io-stock-api-openapi.yml
  format: yaml
  label: EchoWave Stock API
  slug: echowave-io-stock-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-stock-api-openapi.yml
- filename: echowave-io-subtitles-api-openapi.yml
  format: yaml
  label: EchoWave Subtitles API
  slug: echowave-io-subtitles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-subtitles-api-openapi.yml
- filename: echowave-io-templates-api-openapi.yml
  format: yaml
  label: EchoWave Templates API
  slug: echowave-io-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-templates-api-openapi.yml
- filename: echowave-io-tools-api-openapi.yml
  format: yaml
  label: EchoWave Tools API
  slug: echowave-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-tools-api-openapi.yml
- filename: echowave-io-voices-api-openapi.yml
  format: yaml
  label: EchoWave Voices API
  slug: echowave-io-voices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/echowave-io/openapi/echowave-io-voices-api-openapi.yml
consequence_counts:
  read: 15
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: EchoWave Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 36
overview: 'EchoWave exposes 36 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read and 21 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: EchoWave
provider_slug: echowave-io
slug: echowave-io-agentic-access
source_filename: echowave-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/echowave-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 36\n  by_action_class:\n    connected: 15\n    acting: 21\n  by_consequence:\n    read: 15\n    write: 21\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n \
  \   - api:read\n- path: /api/v1/projects\n  method: get\n  operationId: listProjects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/projects\n  method: post\n  operationId: createProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/projects/{id}\n  method: get\n  operationId: getProject\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/projects/{id}\n  method: patch\n  operationId: updateProject\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/projects/{id}\n  method: delete\n  operationId: deleteProject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/projects/{id}/segments\n  method: post\n  operationId: addSegment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n    scope:\n    - api:read\n- path: /api/v1/projects/{id}/segments/{segmentId}\n  method: patch\n  operationId: updateSegment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/projects/{id}/segments/{segmentId}\n  method: delete\n  operationId: deleteSegment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/media\n  method: post\n  operationId: importMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/media/upload\n  method: post\n  operationId: uploadMedia\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/voices\n  method: get\n  operationId: listVoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/tts\n  method: post\n  operationId: generateSpeech\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/voices/clones\n  method: post\n  operationId: createVoiceClone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/voices/clones/{id}\n  method: delete\n  operationId: deleteVoiceClone\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/subtitles/transcribe\n\
  \  method: post\n  operationId: transcribeAudio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/subtitles/translate\n  method: post\n  operationId: translateSubtitles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/renders\n  method: get\n  operationId: listRenders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/renders\n\
  \  method: post\n  operationId: queueRender\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/renders/{id}\n  method: get\n  operationId: getRender\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/renders/{id}/download\n  method: post\n  operationId: getRenderDownload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/clips\n  method: get\n  operationId: listClipJobs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/clips\n  method: post\n  operationId: generateClips\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/clips/{id}\n  method: get\n  operationId: getClipJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/clips/{id}\n  method: delete\n  operationId: deleteClipJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n   \
  \   triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/clips/{id}/projects\n  method: post\n  operationId: materializeClips\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/clips/{id}/search\n  method: post\n  operationId: searchClipMoments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/clips/{id}/cancel\n  method: post\n  operationId: cancelClipJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/templates\n  method: get\n  operationId: listTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/templates/{id}/placeholders\n  method: get\n  operationId: getTemplatePlaceholders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/templates/{id}/renders\n  method: post\n  operationId: renderFromTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n    scope:\n    - api:read\n- path: /api/v1/templates/{id}/batches\n  method: post\n  operationId: renderBatchFromTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n- path: /api/v1/batches/{id}\n  method: get\n  operationId: getBatchStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/stock/photos\n  method: get\n  operationId: searchStockPhotos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - api:read\n- path: /api/v1/tools/{tool}\n  method: post\n\
  \  operationId: runTool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - api:read\n"
source_yaml_url: https://artifacts.apis.io/echowave-io/agentic-access/echowave-io-agentic-access.yml
summary_line: 36 operations · 21 acting
tags:
- Company
- Video Editing
- Video Rendering
- Audio
- Subtitles
- Text-to-Speech
- MCP
- AI Video
---
