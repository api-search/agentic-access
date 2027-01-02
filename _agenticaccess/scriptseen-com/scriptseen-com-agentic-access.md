---
acting_count: 31
action_class_counts:
  acting: 31
  connected: 20
api_specs:
- filename: scriptseen-com-account-api-openapi.yml
  format: yaml
  label: ScriptSeen Account API
  slug: scriptseen-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptseen-com/openapi/scriptseen-com-account-api-openapi.yml
- filename: scriptseen-com-agent-api-openapi.yml
  format: yaml
  label: ScriptSeen Agent API
  slug: scriptseen-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptseen-com/openapi/scriptseen-com-agent-api-openapi.yml
- filename: scriptseen-com-audio-api-openapi.yml
  format: yaml
  label: ScriptSeen Audio API
  slug: scriptseen-com-audio-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptseen-com/openapi/scriptseen-com-audio-api-openapi.yml
- filename: scriptseen-com-behavior-api-openapi.yml
  format: yaml
  label: ScriptSeen Behavior API
  slug: scriptseen-com-behavior-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptseen-com/openapi/scriptseen-com-behavior-api-openapi.yml
- filename: scriptseen-com-billing-api-openapi.yml
  format: yaml
  label: ScriptSeen Billing API
  slug: scriptseen-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptseen-com/openapi/scriptseen-com-billing-api-openapi.yml
- filename: scriptseen-com-chat-assets-api-openapi.yml
  format: yaml
  label: ScriptSeen Chat Assets API
  slug: scriptseen-com-chat-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptseen-com/openapi/scriptseen-com-chat-assets-api-openapi.yml
- filename: scriptseen-com-config-api-openapi.yml
  format: yaml
  label: ScriptSeen Config API
  slug: scriptseen-com-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptseen-com/openapi/scriptseen-com-config-api-openapi.yml
- filename: scriptseen-com-health-api-openapi.yml
  format: yaml
  label: ScriptSeen Health API
  slug: scriptseen-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptseen-com/openapi/scriptseen-com-health-api-openapi.yml
- filename: scriptseen-com-healthz-api-openapi.yml
  format: yaml
  label: ScriptSeen Healthz API
  slug: scriptseen-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptseen-com/openapi/scriptseen-com-healthz-api-openapi.yml
- filename: scriptseen-com-library-api-openapi.yml
  format: yaml
  label: ScriptSeen Library API
  slug: scriptseen-com-library-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptseen-com/openapi/scriptseen-com-library-api-openapi.yml
- filename: scriptseen-com-oauth-api-openapi.yml
  format: yaml
  label: ScriptSeen OAuth API
  slug: scriptseen-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptseen-com/openapi/scriptseen-com-oauth-api-openapi.yml
- filename: scriptseen-com-practice-api-openapi.yml
  format: yaml
  label: ScriptSeen Practice API
  slug: scriptseen-com-practice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptseen-com/openapi/scriptseen-com-practice-api-openapi.yml
- filename: scriptseen-com-privacy-api-openapi.yml
  format: yaml
  label: ScriptSeen Privacy API
  slug: scriptseen-com-privacy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptseen-com/openapi/scriptseen-com-privacy-api-openapi.yml
- filename: scriptseen-com-realtime-api-openapi.yml
  format: yaml
  label: ScriptSeen Realtime API
  slug: scriptseen-com-realtime-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptseen-com/openapi/scriptseen-com-realtime-api-openapi.yml
- filename: scriptseen-com-scripts-api-openapi.yml
  format: yaml
  label: ScriptSeen Scripts API
  slug: scriptseen-com-scripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptseen-com/openapi/scriptseen-com-scripts-api-openapi.yml
- filename: scriptseen-com-takes-api-openapi.yml
  format: yaml
  label: ScriptSeen Takes API
  slug: scriptseen-com-takes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptseen-com/openapi/scriptseen-com-takes-api-openapi.yml
- filename: scriptseen-com-trends-api-openapi.yml
  format: yaml
  label: ScriptSeen Trends API
  slug: scriptseen-com-trends-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptseen-com/openapi/scriptseen-com-trends-api-openapi.yml
- filename: scriptseen-com-video-editor-api-openapi.yml
  format: yaml
  label: ScriptSeen Video Editor API
  slug: scriptseen-com-video-editor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptseen-com/openapi/scriptseen-com-video-editor-api-openapi.yml
- filename: scriptseen-com-video-edits-api-openapi.yml
  format: yaml
  label: ScriptSeen Video Edits API
  slug: scriptseen-com-video-edits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptseen-com/openapi/scriptseen-com-video-edits-api-openapi.yml
- filename: scriptseen-com-well-known-api-openapi.yml
  format: yaml
  label: ScriptSeen .well Known API
  slug: scriptseen-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/scriptseen-com/openapi/scriptseen-com-well-known-api-openapi.yml
consequence_counts:
  physical: 1
  read: 20
  safety-critical: 2
  write: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: ScriptSeen Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /oauth/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/agent/keys/{key_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/checkout
operation_count: 51
overview: 'ScriptSeen exposes 51 API operations that an AI agent could call, of which 31 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read, 28 write, 1 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ScriptSeen
provider_slug: scriptseen-com
slug: scriptseen-com-agentic-access
source_filename: scriptseen-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/scriptseen-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 51\n  by_action_class:\n    connected: 20\n    acting: 31\n  by_consequence:\n    read: 20\n    write: 28\n    physical: 1\n    safety-critical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /v1/trends\n  method: get\n  operationId: trends_v1_trends_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/privacy/consent\n  method: get\n  operationId: get_consent_v1_privacy_consent_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/privacy/consent\n  method: post\n  operationId: set_consent_v1_privacy_consent_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/behavior/events\n  method: post\n  operationId: behavior_events_v1_behavior_events_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: healthz_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/config\n  method: get\n  operationId: config_v1_config_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scripts/requests/{request_id}\n  method: get\n  operationId: recover_script_v1_scripts_requests__request_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/scripts/stream\n  method: post\n  operationId: stream_script_v1_scripts_stream_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/scripts\n  method: post\n  operationId: script_v1_scripts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/scripts/hooks\n  method: post\n  operationId: regenerate_script_hooks_v1_scripts_hooks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/scripts/paragraphs\n  method: post\n  operationId: rewrite_script_paragraph_v1_scripts_paragraphs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/scripts/perform\n  method: post\n  operationId: perform_v1_scripts_perform_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/audio/{key}.wav\n  method: head\n  operationId: audio_v1_audio__key__wav_head\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/audio/{key}.wav\n  method: get\n  operationId: audio_v1_audio__key__wav_head\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/realtime/session\n  method: post\n  operationId: realtime_session_v1_realtime_session_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/realtime/phase\n  method: post\n  operationId: realtime_phase_v1_realtime_phase_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/takes/analyze\n  method: post\n  operationId: analyze_v1_takes_analyze_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/library\n  method: get\n  operationId: list_scripts_v1_library_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/library\n  method: post\n  operationId: save_script_v1_library_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/library/remove\n  method: post\n  operationId: remove_script_v1_library_remove_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/delete\n  method: post\n  operationId: delete_account_v1_account_delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/checkout\n  method: post\n  operationId: checkout_v1_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/portal\n  method: post\n  operationId: portal_v1_billing_portal_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/apple/transaction\n  method: post\n  operationId: apple_transaction_v1_billing_apple_transaction_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/apple/notifications\n  method: post\n  operationId: apple_notifications_v1_billing_apple_notifications_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/webhook\n  method: post\n  operationId: webhook_v1_billing_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/oauth-protected-resource/mcp\n  method: get\n  operationId: resource_metadata__well_known_oauth_protected_resource_mcp_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: resource_metadata__well_known_oauth_protected_resource_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: server_metadata__well_known_oauth_authorization_server_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/register\n  method: post\n  operationId: register_oauth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/authorize\n  method: get\n  operationId: authorize_oauth_authorize_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/request/{request_id}\n  method: get\n  operationId: consent_details_oauth_request__request_id__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/consent\n  method: post\n  operationId: consent_oauth_consent_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/token\n  method: post\n  operationId: token_oauth_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/revoke\n  method: post\n  operationId: revoke_token_oauth_revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/agent/connections\n  method: get\n  operationId: connections_v1_agent_connections_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/connections/{connection_id}/permissions\n  method: post\n  operationId: connection_permission_v1_agent_connections__connection_id__permissions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/connections/{connection_id}\n  method: delete\n\
  \  operationId: disconnect_v1_agent_connections__connection_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/keys\n  method: get\n  operationId: list_keys_v1_agent_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/keys\n  method: post\n  operationId: create_key_v1_agent_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/keys/{key_id}\n  method: delete\n  operationId:\
  \ revoke_key_v1_agent_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/agent/capabilities\n  method: get\n  operationId: capabilities_v1_agent_capabilities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/agent/scripts\n  method: post\n  operationId: agent_script_v1_agent_scripts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/audio\n\
  \  method: post\n  operationId: agent_audio_v1_agent_audio_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent/video-projects\n  method: post\n  operationId: agent_video_v1_agent_video_projects_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/practice/takes\n  method: post\n  operationId: practice_take_v1_practice_takes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat-assets/{name}\n  method: get\n  operationId: chat_asset_v1_chat_assets__name__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/video-editor/save\n  method: get\n  operationId: video_save_page_v1_video_editor_save_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/video-edits/{edit_id}\n  method: get\n  operationId: read_video_edit_v1_video_edits__edit_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/video-edits/{edit_id}\n  method: post\n  operationId: change_video_edit_v1_video_edits__edit_id__post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/scriptseen-com/agentic-access/scriptseen-com-agentic-access.yml
summary_line: 51 operations · 31 acting · 2 human-in-the-loop
tags:
- Artificial Intelligence
- Video
- Script
- Creator Tools
- Software-as-a-Service
---
