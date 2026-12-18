---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 9
api_specs:
- filename: dotwave-ai-live-api-openapi.yml
  format: yaml
  label: .wave Live API
  slug: dotwave-ai-live-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotwave-ai/openapi/dotwave-ai-live-api-openapi.yml
- filename: dotwave-ai-models-api-openapi.yml
  format: yaml
  label: .wave Models API
  slug: dotwave-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotwave-ai/openapi/dotwave-ai-models-api-openapi.yml
- filename: dotwave-ai-operations-api-openapi.yml
  format: yaml
  label: .wave Operations API
  slug: dotwave-ai-operations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotwave-ai/openapi/dotwave-ai-operations-api-openapi.yml
- filename: dotwave-ai-projects-api-openapi.yml
  format: yaml
  label: .wave Projects API
  slug: dotwave-ai-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotwave-ai/openapi/dotwave-ai-projects-api-openapi.yml
- filename: dotwave-ai-sessions-api-openapi.yml
  format: yaml
  label: .wave Sessions API
  slug: dotwave-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotwave-ai/openapi/dotwave-ai-sessions-api-openapi.yml
- filename: dotwave-ai-transcription-api-openapi.yml
  format: yaml
  label: .wave Transcription API
  slug: dotwave-ai-transcription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotwave-ai/openapi/dotwave-ai-transcription-api-openapi.yml
- filename: dotwave-ai-usage-api-openapi.yml
  format: yaml
  label: .wave Usage API
  slug: dotwave-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotwave-ai/openapi/dotwave-ai-usage-api-openapi.yml
- filename: dotwave-ai-chat-completions-api-openapi.yml
  format: yaml
  label: .wave Chat Completions API
  slug: dotwave-ai-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dotwave-ai/openapi/dotwave-ai-chat-completions-api-openapi.yml
consequence_counts:
  read: 9
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: .wave Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: '.wave exposes 13 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: .wave
provider_slug: dotwave-ai
slug: dotwave-ai-agentic-access
source_filename: dotwave-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/dotwave-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    acting: 4\n    connected: 9\n  by_consequence:\n    write: 4\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/chat/completions\n  method: post\n  operationId: completion_v1_chat_completions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/live/client_secrets\n  method: post\n  operationId: client_secrets_v1_live_client_secrets_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/models\n  method: get\n  operationId: list_models_v1_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/openapi.json\n  method: get\n  operationId: openapi_v1_v1_openapi_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/project\n  method: get\n  operationId: project_v1_project_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/realtime/client_secrets\n  method:\
  \ post\n  operationId: realtime_client_secrets_v1_realtime_client_secrets_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sessions\n  method: get\n  operationId: list_sessions_v1_sessions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions/{session_id}\n  method: delete\n  operationId: delete_session_v1_sessions__session_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sessions/{session_id}\n\
  \  method: get\n  operationId: get_session_v1_sessions__session_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: usage_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage/export\n  method: get\n  operationId: usage_export_v1_usage_export_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage/llm\n  method: get\n  operationId: usage_v1_usage_llm_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage/normalized-meter-events\n  method: get\n  operationId: normalized_meter_events_v1_usage_normalized_meter_events_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/dotwave-ai/agentic-access/dotwave-ai-agentic-access.yml
summary_line: 13 operations · 4 acting
tags:
- Company
- Artificial Intelligence
- Inference
- Speech Recognition
- Speech to Speech
- Transcription
- Voice AI
- Real-Time
- WebSocket
---
