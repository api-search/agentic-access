---
acting_count: 50
action_class_counts:
  acting: 50
  connected: 23
api_specs:
- filename: paper-star-artifacts-api-openapi.yml
  format: yaml
  label: Paper Star Artifacts API
  slug: paper-star-artifacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-artifacts-api-openapi.yml
- filename: paper-star-ashby-api-openapi.yml
  format: yaml
  label: Paper Star Ashby API
  slug: paper-star-ashby-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-ashby-api-openapi.yml
- filename: paper-star-calendar-api-openapi.yml
  format: yaml
  label: Paper Star Calendar API
  slug: paper-star-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-calendar-api-openapi.yml
- filename: paper-star-desktop-integrations-api-openapi.yml
  format: yaml
  label: Paper Star Desktop Integrations API
  slug: paper-star-desktop-integrations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-desktop-integrations-api-openapi.yml
- filename: paper-star-desktop-release-control-api-openapi.yml
  format: yaml
  label: Paper Star Desktop Release Control API
  slug: paper-star-desktop-release-control-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-desktop-release-control-api-openapi.yml
- filename: paper-star-feedback-api-openapi.yml
  format: yaml
  label: Paper Star Feedback API
  slug: paper-star-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-feedback-api-openapi.yml
- filename: paper-star-flags-api-openapi.yml
  format: yaml
  label: Paper Star Flags API
  slug: paper-star-flags-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-flags-api-openapi.yml
- filename: paper-star-ghost-api-openapi.yml
  format: yaml
  label: Paper Star Ghost API
  slug: paper-star-ghost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-ghost-api-openapi.yml
- filename: paper-star-granola-api-openapi.yml
  format: yaml
  label: Paper Star Granola API
  slug: paper-star-granola-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-granola-api-openapi.yml
- filename: paper-star-llm-api-openapi.yml
  format: yaml
  label: Paper Star Llm API
  slug: paper-star-llm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-llm-api-openapi.yml
- filename: paper-star-mobile-api-openapi.yml
  format: yaml
  label: Paper Star Mobile API
  slug: paper-star-mobile-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-mobile-api-openapi.yml
- filename: paper-star-public-api-api-openapi.yml
  format: yaml
  label: Paper Star Public API
  slug: paper-star-public-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-public-api-api-openapi.yml
- filename: paper-star-realtime-api-openapi.yml
  format: yaml
  label: Paper Star Realtime API
  slug: paper-star-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-realtime-api-openapi.yml
- filename: paper-star-screen-recordings-api-openapi.yml
  format: yaml
  label: Paper Star Screen Recordings API
  slug: paper-star-screen-recordings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-screen-recordings-api-openapi.yml
- filename: paper-star-stt-api-openapi.yml
  format: yaml
  label: Paper Star Stt API
  slug: paper-star-stt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-stt-api-openapi.yml
- filename: paper-star-subscription-api-openapi.yml
  format: yaml
  label: Paper Star Subscription API
  slug: paper-star-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-subscription-api-openapi.yml
- filename: paper-star-sync-api-openapi.yml
  format: yaml
  label: Paper Star Sync API
  slug: paper-star-sync-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-sync-api-openapi.yml
- filename: paper-star-tts-api-openapi.yml
  format: yaml
  label: Paper Star Tts API
  slug: paper-star-tts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-tts-api-openapi.yml
- filename: paper-star-workflows-api-openapi.yml
  format: yaml
  label: Paper Star Workflows API
  slug: paper-star-workflows-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/paper-star/openapi/paper-star-workflows-api-openapi.yml
consequence_counts:
  read: 23
  write: 50
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Paper Star Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 73
overview: 'Paper Star exposes 73 API operations that an AI agent could call, of which 50 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read and 50 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Paper Star
provider_slug: paper-star
slug: paper-star-agentic-access
source_filename: paper-star-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/paper-star-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 73\n  by_action_class:\n    acting: 50\n    connected: 23\n  by_consequence:\n    write: 50\n    read: 23\n  human_in_the_loop_required: 0\noperations:\n- path: /ashby/brief\n  method: post\n  operationId: resolve_brief\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ashby/connection\n  method: get\n  operationId: connection_status\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ashby/connection\n  method: delete\n  operationId: disconnect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ashby/connection/complete\n  method: post\n  operationId: complete_setup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ashby/connection/setup\n  method: post\n  operationId: connect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ashby/feedback/context\n  method: post\n  operationId: feedback_context\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ashby/feedback/style-context\n  method: post\n  operationId: feedback_style_context\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ashby/feedback/submit\n  method: post\n  operationId: submit_ashby_feedback\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ashby/resume\n  method: post\n  operationId: resolve_resume\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calendar/connection/complete\n  method: post\n  operationId: calendar_broker_complete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calendar/connection/setup\n  method:\
  \ post\n  operationId: calendar_broker_begin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calendar/connections\n  method: get\n  operationId: list_connections\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /calendar/connections\n  method: put\n  operationId: upsert_connection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calendar/connections\n  method: delete\n  operationId: disconnect_connection\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /calendar/read\n  method: post\n  operationId: hosted_read\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /desktop-integrations/{provider}/{workspace}\n  method: get\n  operationId: desktop_integration_current\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /desktop-integrations/{provider}/{workspace}/complete/{setup}\n  method: post\n  operationId: desktop_integration_complete\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /desktop-integrations/{provider}/{workspace}/grant/{grant}\n  method: delete\n  operationId: desktop_integration_disconnect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /desktop-integrations/{provider}/{workspace}/setup\n  method: post\n  operationId: desktop_integration_begin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /desktop/releases/policy\n  method: get\n  operationId: release_policy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /desktop/releases/revoked\n  method: get\n  operationId: revoked_releases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /feedback\n  method: post\n  operationId: submit_feedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /feedback/config\n  method: get\n  operationId: feedback_limits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /flags\n  method: get\n  operationId: read_flags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /flags/{key}\n  method: put\n  operationId: set_flag\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ghost/realtime\n  method: get\n  operationId: ghost_realtime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /granola/oauth/register\n  method: post\n  operationId: register\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /granola/oauth/token\n  method: post\n  operationId: token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /llm/chat/completions\n  method: post\n  operationId: llm_chat_completions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /llm/models\n  method: get\n  operationId: llm_models\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llm/responses\n  method: post\n  operationId: llm_responses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /meetings/{session_id}/artifacts\n  method: get\n  operationId: list_meeting_artifacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /meetings/{session_id}/artifacts/advance\n  method: post\n  operationId: advance_meeting_artifacts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mobile/feature-flags\n  method: get\n  operationId: feature_flags\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recordings/screen/complete\n  method: post\n  operationId: complete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recordings/screen/delete\n  method: post\n  operationId: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /recordings/screen/download\n  method: post\n  operationId: download\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recordings/screen/list\n  method: post\n  operationId: list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /recordings/screen/part\n  method: post\n  operationId: part\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recordings/screen/reserve\n  method: post\n  operationId: reserve\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recordings/screen/status\n  method: post\n  operationId: status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ritual-sessions\n  method: post\n  operationId: create_ritual_session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ritual-sessions/{session_id}/end\n\
  \  method: post\n  operationId: end_ritual_session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ritual-sessions/{session_id}/events\n  method: post\n  operationId: mirror_events\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ritual-sessions/{session_id}/live\n  method: post\n  operationId: poll\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n  \
  \    - abnormal\n      - high-value\n    audit: required\n- path: /ritual-tasks/{task_id}\n  method: delete\n  operationId: delete_ritual_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ritual-tasks/{task_id}\n  method: patch\n  operationId: edit_ritual_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stt/listen\n  method: get\n  operationId: stt_listen_stream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /stt/listen\n  method: post\n  operationId: stt_listen_batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscription/can-start-trial\n  method: get\n  operationId: can_start_trial\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscription/delete-account\n  method: delete\n  operationId: delete_account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sync/imessage/attachments/{attachment_id}\n  method: put\n\
  \  operationId: upload_imessage_attachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sync/personal-attachments/download\n  method: post\n  operationId: download_personal_attachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sync/personal-attachments/finalize\n  method: post\n  operationId: finalize_personal_attachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sync/personal-attachments/reserve\n  method: post\n  operationId: reserve_personal_attachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sync/whatsapp/attachments/{attachment_id}\n  method: put\n  operationId: upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tts\n  method: post\n  operationId: synthesize_speech\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agents/{agent_id}/files\n  method: get\n  operationId: list_agent_files\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agents/{agent_id}/files/batch\n  method: post\n  operationId: read_agent_files\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/meetings/import\n  method: post\n  operationId: import_meeting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/meetings/{meeting_id}/recordings\n  method: get\n  operationId: list_meeting_recordings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meetings/{meeting_id}/recordings/{recording_id}\n  method: get\n  operationId: get_meeting_recording\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meetings/{session_id}/audio\n  method: get\n  operationId: import_audio_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meetings/{session_id}/audio\n  method: put\n  operationId: upload_import_audio\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/meetings/{session_id}/audio/download\n  method: get\n  operationId: download_import_audio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/meetings/{session_id}/transcript\n  method: get\n  operationId: read_transcript\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows/connections/slack\n  method: get\n  operationId: connection_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows/connections/slack\n  method:\
  \ put\n  operationId: connect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflows/connections/slack\n  method: delete\n  operationId: disconnect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflows/connections/slack-bot\n  method: get\n  operationId: bot_connection_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /workflows/connections/slack-bot\n  method: delete\n  operationId: bot_disconnect\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflows/connections/slack-bot/oauth/start\n  method: post\n  operationId: bot_oauth_start\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /workflows/connections/slack/channels\n  method: get\n  operationId: channel_names\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/paper-star/agentic-access/paper-star-agentic-access.yml
summary_line: 73 operations · 50 acting
tags:
- Company
- Meetings
- Transcription
- Speech-to-Text
- AI Agents
- MCP
- Note Taking
- Voice AI
---
