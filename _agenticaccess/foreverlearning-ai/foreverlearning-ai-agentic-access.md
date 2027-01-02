---
acting_count: 59
action_class_counts:
  acting: 59
  connected: 54
api_specs:
- filename: foreverlearning-ai-api-key-runtime-api-openapi.yml
  format: yaml
  label: ForeverLearning AI API-key runtime API
  slug: foreverlearning-ai-api-key-runtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreverlearning-ai/openapi/foreverlearning-ai-api-key-runtime-api-openapi.yml
- filename: foreverlearning-ai-attention-api-openapi.yml
  format: yaml
  label: ForeverLearning AI Attention API
  slug: foreverlearning-ai-attention-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreverlearning-ai/openapi/foreverlearning-ai-attention-api-openapi.yml
- filename: foreverlearning-ai-chat-api-openapi.yml
  format: yaml
  label: ForeverLearning AI Chat API
  slug: foreverlearning-ai-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreverlearning-ai/openapi/foreverlearning-ai-chat-api-openapi.yml
- filename: foreverlearning-ai-console-runtime-api-openapi.yml
  format: yaml
  label: ForeverLearning AI Console runtime API
  slug: foreverlearning-ai-console-runtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreverlearning-ai/openapi/foreverlearning-ai-console-runtime-api-openapi.yml
- filename: foreverlearning-ai-conversation-api-openapi.yml
  format: yaml
  label: ForeverLearning AI Conversation API
  slug: foreverlearning-ai-conversation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreverlearning-ai/openapi/foreverlearning-ai-conversation-api-openapi.yml
- filename: foreverlearning-ai-memory-api-openapi.yml
  format: yaml
  label: ForeverLearning AI Memory API
  slug: foreverlearning-ai-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreverlearning-ai/openapi/foreverlearning-ai-memory-api-openapi.yml
- filename: foreverlearning-ai-quest-api-openapi.yml
  format: yaml
  label: ForeverLearning AI Quest API
  slug: foreverlearning-ai-quest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreverlearning-ai/openapi/foreverlearning-ai-quest-api-openapi.yml
- filename: foreverlearning-ai-safety-api-openapi.yml
  format: yaml
  label: ForeverLearning AI Safety API
  slug: foreverlearning-ai-safety-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreverlearning-ai/openapi/foreverlearning-ai-safety-api-openapi.yml
- filename: foreverlearning-ai-sessions-api-openapi.yml
  format: yaml
  label: ForeverLearning AI Sessions API
  slug: foreverlearning-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreverlearning-ai/openapi/foreverlearning-ai-sessions-api-openapi.yml
- filename: foreverlearning-ai-data-api-openapi.yml
  format: yaml
  label: ForeverLearning AI Data API
  slug: foreverlearning-ai-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/foreverlearning-ai/openapi/foreverlearning-ai-data-api-openapi.yml
consequence_counts:
  physical: 3
  read: 54
  safety-critical: 14
  write: 42
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 14
kind: agentic-access
layout: agentic-access
method: generated
name: ForeverLearning AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/data/erase
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/developer/orgs/{orgId}/core/assignments/{assignmentId}/safety-context/clear
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/developer/orgs/{orgId}/core/assignments/{assignmentId}/store-turns
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/developer/orgs/{orgId}/core/webhook-filter
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/developer/orgs/{orgId}/reporting/safety/events/{charge_id}/review
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: PUT
  path: /v1/developer/orgs/{orgId}/safety-webhook
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/developer/orgs/{orgId}/safety/misuse/clear
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/safety/check
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/safety/readings/{reading_id}/outcome
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/safety/sequences/read
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/safety/sessions/{session_ref}/close
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/safety/users/read
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/sessions/{session_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/sessions/{session_id}/discard
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/attention/events
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/conversation/audio/{audio_id}/continue
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/quest/sessions
operation_count: 113
overview: 'ForeverLearning AI exposes 113 API operations that an AI agent could call, of which 59 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 54 read, 42 write, 3 physical, and 14 safety-critical.


  14 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ForeverLearning AI
provider_slug: foreverlearning-ai
slug: foreverlearning-ai-agentic-access
source_filename: foreverlearning-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/foreverlearning-ai-conversations-openapi.yml, openapi/foreverlearning-ai-developer-runtime-openapi.yml,\n  openapi/foreverlearning-ai-learn-openapi.yml, openapi/foreverlearning-ai-memory-openapi.yml,\n  openapi/foreverlearning-ai-safety-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 113\n  by_action_class:\n    connected: 54\n    acting: 59\n  by_consequence:\n    read: 54\n    write: 42\n    physical: 3\n    safety-critical: 14\n  human_in_the_loop_required: 14\noperations:\n- path: /v1/conversation/catalog\n  method: get\n  operationId: conversationCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /v1/conversation/sessions\n  method: post\n  operationId: conversationCreateSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/conversation/sessions\n  method: get\n  operationId: conversationList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conversation/sessions/{session_id}\n  method: get\n  operationId: conversationSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conversation/sessions/{session_id}/consent\n  method: post\n  operationId: conversationConsent\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/conversation/sessions/{session_id}/consent\n  method: get\n  operationId: conversationConsentStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conversation/data/export\n  method: post\n  operationId: conversationExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat\n  method: post\n  operationId: conversationChat\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/conversation/sessions/{session_id}/playback\n  method: get\n  operationId: conversationPlayback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conversation/sessions/{session_id}/debrief\n  method: get\n  operationId: conversationDebrief\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conversation/insights\n  method: get\n  operationId: conversationInsights\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conversation/voice\n\
  \  method: post\n  operationId: conversationVoice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/conversation/sessions/{session_id}/audio\n  method: get\n  operationId: conversationAudioList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conversation/audio/{audio_id}\n  method: get\n  operationId: conversationAudio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conversation/audio/{audio_id}/continue\n  method: post\n  operationId: conversationAudioContinue\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/conversation/audio/{audio_id}/segments/{segment_id}\n  method: get\n  operationId: conversationAudioSegment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions/{session_id}/discard\n  method: post\n  operationId: conversationDiscard\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/sessions/{session_id}\n  method: delete\n  operationId:\
  \ conversationDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/data/erase\n  method: post\n  operationId: conversationErase\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/chat\n  method: post\n  operationId: developerChat\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/requests/{request_id}\n  method: get\n  operationId: developerReplay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions\n  method: get\n  operationId: developerSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/session/status\n  method: get\n  operationId: developerSessionStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions/{session_id}/history\n  method: get\n  operationId: developerHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sessions/{session_id}/end\n\
  \  method: post\n  operationId: developerEnd\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sessions/{session_id}/discard\n  method: post\n  operationId: developerDiscard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/sessions/{session_id}\n  method: delete\n  operationId: developerDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /v1/data/export\n  method: post\n  operationId: developerExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/data/erase\n  method: post\n  operationId: developerErase\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/developer/orgs/{orgId}/sandbox/turns\n  method: post\n  operationId: consoleSandboxTurn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/developer/orgs/{orgId}/sandbox/requests/{request_id}\n  method: get\n  operationId: consoleSandboxReplay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/developer/orgs/{orgId}/sandbox/sessions/{session_id}/history\n  method: get\n  operationId: consoleSandboxHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/developer/orgs/{orgId}/sandbox/sessions/{session_id}/end\n  method: post\n  operationId: consoleSandboxEnd\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/developer/orgs/{orgId}/sandbox/sessions/{session_id}/discard\n  method: post\n  operationId: consoleSandboxDiscard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/developer/orgs/{orgId}/data/export\n  method: post\n  operationId: consoleDataExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/developer/orgs/{orgId}/data/erase\n  method: post\n  operationId: consoleDataErase\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/developer/orgs/{orgId}/sandbox/enroll\n  method: post\n  operationId: consoleSandboxEnroll\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/developer/orgs/{orgId}/safety-webhook\n  method: get\n  operationId: consoleSafetyWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/developer/orgs/{orgId}/safety-webhook\n  method: put\n  operationId: consoleSafetyWebhookConfigure\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/attention\n  method: post\n  operationId: developerAttention\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/developer/orgs/{orgId}/reporting\n  method: get\n  operationId: getDeveloperReporting\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/developer/orgs/{orgId}/core/assignments/{assignmentId}/settings\n  method: get\n  operationId: consoleCoreSettings\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/developer/orgs/{orgId}/core/assignments/{assignmentId}/settings\n  method: patch\n  operationId: consoleCoreSettingsUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/developer/orgs/{orgId}/core/assignments/{assignmentId}/store-turns\n  method: put\n  operationId: consoleCoreStoreTurns\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/developer/orgs/{orgId}/core/assignments/{assignmentId}/clocks/{class}\n\
  \  method: put\n  operationId: consoleCoreClock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/developer/orgs/{orgId}/core/assignments/{assignmentId}/telemetry-schema\n  method: put\n  operationId: consoleCoreTelemetrySchema\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/developer/orgs/{orgId}/core/assignments/{assignmentId}/safety-context/clear\n  method: post\n  operationId: consoleCoreSafetyContextClear\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/developer/orgs/{orgId}/core/assignments/{assignmentId}/holds\n  method: get\n  operationId: consoleCoreHolds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/developer/orgs/{orgId}/core/assignments/{assignmentId}/holds\n  method: post\n  operationId: consoleCoreHoldPlace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/developer/orgs/{orgId}/core/assignments/{assignmentId}/holds/release\n  method: post\n  operationId: consoleCoreHoldRelease\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/developer/orgs/{orgId}/core/webhook-filter\n  method: get\n  operationId: consoleCoreWebhookFilter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/developer/orgs/{orgId}/core/webhook-filter\n  method: put\n  operationId: consoleCoreWebhookFilterSet\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/developer/orgs/{orgId}/core/webhook-deliveries\n\
  \  method: get\n  operationId: consoleCoreWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/developer/orgs/{orgId}/safety/outcomes\n  method: get\n  operationId: consoleSafetyOutcomes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/developer/orgs/{orgId}/safety/sandbox/user\n  method: get\n  operationId: consoleSafetySandboxUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/developer/orgs/{orgId}/safety/sandbox/sessions/{session_ref}/timeline\n  method: get\n  operationId: consoleSafetySandboxTimeline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/developer/orgs/{orgId}/memory/sandbox/records\n  method: get\n  operationId: consoleMemorySandboxRecords\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/developer/orgs/{orgId}/memory/sandbox/records/{record_id}/delete-preview\n  method: get\n  operationId: consoleMemorySandboxDeletePreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/developer/orgs/{orgId}/memory/sandbox/records/{record_id}/delete\n  method: post\n  operationId: consoleMemorySandboxDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/developer/orgs/{orgId}/memory/sandbox/context\n\
  \  method: get\n  operationId: consoleMemorySandboxContext\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/developer/orgs/{orgId}/core/sandbox/credential\n  method: post\n  operationId: consoleCoreSandboxCredential\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/developer/orgs/{orgId}/core/sandbox/credential/{key_id}/close\n  method: post\n  operationId: consoleCoreSandboxCredentialClose\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/developer/orgs/{orgId}/reporting/overview\n  method: get\n  operationId: getDeveloperReportingOverview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/developer/orgs/{orgId}/reporting/usage\n  method: get\n  operationId: getDeveloperReportingUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/developer/orgs/{orgId}/reporting/health\n  method: get\n  operationId: getDeveloperReportingHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/developer/orgs/{orgId}/reporting/safety\n  method: get\n  operationId: getDeveloperReportingSafety\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/developer/orgs/{orgId}/reporting/behavior\n  method: get\n  operationId: getDeveloperReportingBehavior\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/developer/orgs/{orgId}/reporting/learning\n  method: get\n  operationId: getDeveloperReportingLearning\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/developer/orgs/{orgId}/reporting/releases\n  method: get\n  operationId: getDeveloperReportingReleases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/developer/orgs/{orgId}/reporting/safety/events\n  method: get\n  operationId: listDeveloperReportingSafetyEvents\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/developer/orgs/{orgId}/reporting/safety/events/{charge_id}/review\n  method: post\n  operationId: reviewDeveloperSafetyEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/developer/orgs/{orgId}/reporting/sessions\n  method: get\n  operationId: listDeveloperReportingSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/developer/orgs/{orgId}/reporting/sessions/{session_id}\n  method: get\n  operationId: getDeveloperReportingSession\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/developer/orgs/{orgId}/safety/misuse/clear\n  method: post\n  operationId: clearDeveloperEndUserMisuse\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/quest/catalog\n  method: get\n  operationId: questCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quest/sessions\n  method: post\n  operationId: questSetup\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quest/sessions\n  method: get\n  operationId: questList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quest/sessions/{session_id}\n  method: get\n  operationId: questSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quest/sessions/{session_id}/state\n  method: get\n  operationId: questState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quest/sessions/{session_id}/summary\n  method: get\n  operationId: questSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quest/sessions/{session_id}/assessment\n  method: get\n  operationId: questAssessment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quest/learners/{user_id}/profile\n  method: get\n  operationId: questProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quest/data/export\n  method: post\n  operationId: questExport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quest/data/export/attachments/{attachment_id}\n  method: post\n  operationId: questAttachmentExport\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quest/attachments\n  method: post\n  operationId: questUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/quest/attachments/{attachment_id}\n  method: get\n  operationId: questAttachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quest/attachments/{attachment_id}\n  method: delete\n  operationId: questAttachmentDelete\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memory/context\n  method: post\n  operationId: memoryContext\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memory/sessions/{session_ref}/turns\n  method: post\n  operationId: memoryTurns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memory/sessions/{session_ref}/refresh\n\
  \  method: post\n  operationId: memoryRefresh\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memory/sessions/{session_ref}/close\n  method: post\n  operationId: memoryClose\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memory/sessions/{session_ref}\n  method: get\n  operationId: memorySession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memory/users/{user_id}\n  method: get\n  operationId: memoryUser\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memory/users/{user_id}/profile\n  method: patch\n  operationId: memoryProfileWrite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memory/users/{user_id}/events\n  method: get\n  operationId: memoryEventList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memory/users/{user_id}/events\n  method: post\n  operationId: memoryEventWrite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memory/users/{user_id}/events/{event_id}\n  method: delete\n  operationId: memoryEventDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memory/webhook/deliveries\n  method: get\n  operationId: memoryWebhookDeliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/memory/users/{user_id}/search\n  method: post\n  operationId: memorySearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/attention/events\n  method: post\n  operationId: attentionEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/data/hold\n  method: post\n  operationId: holdPlace\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/data/hold\n  method: delete\n  operationId: holdRelease\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/safety/check\n  method: post\n  operationId: safetyCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n\n\n# --- truncated at 32 KB (34 KB total) ---\n# Full source: https://artifacts.apis.io/foreverlearning-ai/agentic-access/foreverlearning-ai-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/foreverlearning-ai/agentic-access/foreverlearning-ai-agentic-access.yml
summary_line: 113 operations · 59 acting · 14 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Education
- Tutoring
- Conversational AI
- AI Safety
- Memory
- MCP
- Learning
---
