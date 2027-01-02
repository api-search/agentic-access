---
acting_count: 26
action_class_counts:
  acting: 26
  connected: 23
api_specs:
- filename: disvideo-ai-canvas-api-openapi.yml
  format: yaml
  label: DisVideoAI Canvas API
  slug: disvideo-ai-canvas-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disvideo-ai/openapi/disvideo-ai-canvas-api-openapi.yml
- filename: disvideo-ai-capabilities-api-openapi.yml
  format: yaml
  label: DisVideoAI Capabilities API
  slug: disvideo-ai-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disvideo-ai/openapi/disvideo-ai-capabilities-api-openapi.yml
- filename: disvideo-ai-generate-api-openapi.yml
  format: yaml
  label: DisVideoAI Generate API
  slug: disvideo-ai-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disvideo-ai/openapi/disvideo-ai-generate-api-openapi.yml
- filename: disvideo-ai-health-api-openapi.yml
  format: yaml
  label: DisVideoAI Health API
  slug: disvideo-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disvideo-ai/openapi/disvideo-ai-health-api-openapi.yml
- filename: disvideo-ai-me-api-openapi.yml
  format: yaml
  label: DisVideoAI Me API
  slug: disvideo-ai-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disvideo-ai/openapi/disvideo-ai-me-api-openapi.yml
- filename: disvideo-ai-quote-api-openapi.yml
  format: yaml
  label: DisVideoAI Quote API
  slug: disvideo-ai-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disvideo-ai/openapi/disvideo-ai-quote-api-openapi.yml
- filename: disvideo-ai-workflows-api-openapi.yml
  format: yaml
  label: DisVideoAI Workflows API
  slug: disvideo-ai-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/disvideo-ai/openapi/disvideo-ai-workflows-api-openapi.yml
consequence_counts:
  physical: 1
  read: 23
  write: 25
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: DisVideoAI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /canvas/agent/messages
operation_count: 49
overview: 'DisVideoAI exposes 49 API operations that an AI agent could call, of which 26 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read, 25 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: DisVideoAI
provider_slug: disvideo-ai
slug: disvideo-ai-agentic-access
source_filename: disvideo-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/disvideo-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 49\n  by_action_class:\n    connected: 23\n    acting: 26\n  by_consequence:\n    read: 23\n    write: 25\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /me\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /capabilities\n\
  \  method: get\n  operationId: getCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quote\n  method: post\n  operationId: quote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generate\n  method: post\n  operationId: generate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflows/{id}\n  method: get\n  operationId: getWorkflow\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /canvas/boards\n  method: get\n  operationId: listCanvasBoards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /canvas/boards\n  method: post\n  operationId: createCanvasBoard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /canvas/boards/{board_id}\n  method: get\n  operationId: getCanvasBoard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /canvas/node-kinds\n  method: get\n  operationId: listCanvasNodeKinds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /canvas/models\n  method: get\n  operationId: listCanvasModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /canvas/presets\n  method: get\n  operationId: listCanvasPresets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /canvas/starters\n  method: get\n  operationId: listCanvasStarters\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /canvas/boards/{board_id}/runs/{run_id}\n  method: get\n  operationId: getCanvasRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /canvas/usage\n  method: get\n  operationId: getCanvasUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /canvas/context\n  method: get\n  operationId: getCanvasContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /canvas/boards/{board_id}/transactions\n  method: post\n  operationId: editCanvasBoard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - generate\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /canvas/boards/{board_id}/nodes/remove\n  method: post\n  operationId: removeCanvasNodes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /canvas/boards/{board_id}/actions\n  method: post\n  operationId: applyCanvasAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /canvas/boards/{board_id}/storyboards\n\
  \  method: post\n  operationId: buildCanvasStoryboard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /canvas/boards/{board_id}/takes/select\n  method: post\n  operationId: selectCanvasTake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /canvas/boards/{board_id}/cards/{card_id}/quote\n  method: get\n  operationId: quoteCanvasNode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /canvas/boards/{board_id}/cards/{card_id}/generate\n  method: post\n  operationId: generateCanvasNode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /canvas/boards/{board_id}/threads\n  method: get\n  operationId: listCanvasComments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /canvas/boards/{board_id}/threads\n  method: post\n  operationId: createCanvasComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /canvas/boards/{board_id}/threads/{thread_id}\n  method: get\n  operationId: getCanvasThread\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /canvas/boards/{board_id}/threads/{thread_id}/comments\n  method: post\n  operationId: replyCanvasComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /canvas/boards/{board_id}/threads/{thread_id}/resolve\n  method: post\n  operationId: resolveCanvasComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /canvas/boards/{board_id}/threads/{thread_id}/reopen\n  method: post\n  operationId: reopenCanvasComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /canvas/boards/{board_id}/threads/resolve\n  method: post\n  operationId: resolveAllCanvasComments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /canvas/boards/{board_id}/threads/{thread_id}/comments/{comment_id}/delete\n  method: post\n  operationId: deleteCanvasComment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /canvas/boards/{board_id}/tasks\n  method: get\n  operationId: listCanvasTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /canvas/apps\n  method: get\n  operationId: listCanvasApps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /canvas/apps/{app_id}\n  method: get\n  operationId: getCanvasApp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /canvas/apps/{app_id}/quote\n  method: post\n  operationId: quoteCanvasApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - read\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /canvas/apps/{app_id}/runs\n  method: post\n  operationId: runCanvasApp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /canvas/app-runs/{run_id}\n  method: get\n  operationId: getCanvasAppRun\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /canvas/playbooks\n  method: get\n  operationId: listCanvasPlaybooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /canvas/uploads\n  method: post\n  operationId: createCanvasUploads\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /canvas/uploads/commit\n  method: post\n  operationId: commitCanvasUploads\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /canvas/agent/messages\n  method: post\n  operationId: sendCanvasAgentMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /canvas/agent/sessions/{session_id}/messages\n  method: get\n  operationId: getCanvasAgentMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /canvas/agent/sessions/{session_id}/questions/{interrupt_id}\n  method: post\n  operationId: answerCanvasAgentQuestion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /canvas/series/{project_id}/episodes\n  method: post\n  operationId: makeCanvasEpisodes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /canvas/series/{project_id}/new-episode\n  method: post\n  operationId: createCanvasEpisode\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /canvas/webhooks\n  method: get\n  operationId: listCanvasWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /canvas/webhooks\n  method: post\n  operationId: createCanvasWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /canvas/webhooks/{webhook_id}\n  method: delete\n  operationId: deleteCanvasWebhook\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /canvas/webhooks/{webhook_id}/rotate\n  method: post\n  operationId: rotateCanvasWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - generate\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/disvideo-ai/agentic-access/disvideo-ai-agentic-access.yml
summary_line: 49 operations · 26 acting
tags:
- AI Video
- Video Generation
- Image-to-Video
- Generative AI
- MCP
- Company
---
