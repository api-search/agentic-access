---
acting_count: 33
action_class_counts:
  acting: 33
  connected: 21
api_specs:
- filename: tandem-cc-com-admin-api-openapi.yml
  format: yaml
  label: Tandem Admin API
  slug: tandem-cc-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tandem-cc-com/openapi/tandem-cc-com-admin-api-openapi.yml
- filename: tandem-cc-com-attachments-api-openapi.yml
  format: yaml
  label: Tandem Attachments API
  slug: tandem-cc-com-attachments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tandem-cc-com/openapi/tandem-cc-com-attachments-api-openapi.yml
- filename: tandem-cc-com-conventions-api-openapi.yml
  format: yaml
  label: Tandem Conventions API
  slug: tandem-cc-com-conventions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tandem-cc-com/openapi/tandem-cc-com-conventions-api-openapi.yml
- filename: tandem-cc-com-drafts-api-openapi.yml
  format: yaml
  label: Tandem Drafts API
  slug: tandem-cc-com-drafts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tandem-cc-com/openapi/tandem-cc-com-drafts-api-openapi.yml
- filename: tandem-cc-com-healthz-api-openapi.yml
  format: yaml
  label: Tandem Healthz API
  slug: tandem-cc-com-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tandem-cc-com/openapi/tandem-cc-com-healthz-api-openapi.yml
- filename: tandem-cc-com-inbound-api-openapi.yml
  format: yaml
  label: Tandem Inbound API
  slug: tandem-cc-com-inbound-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tandem-cc-com/openapi/tandem-cc-com-inbound-api-openapi.yml
- filename: tandem-cc-com-messages-api-openapi.yml
  format: yaml
  label: Tandem Messages API
  slug: tandem-cc-com-messages-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tandem-cc-com/openapi/tandem-cc-com-messages-api-openapi.yml
- filename: tandem-cc-com-oauth-api-openapi.yml
  format: yaml
  label: Tandem OAuth API
  slug: tandem-cc-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tandem-cc-com/openapi/tandem-cc-com-oauth-api-openapi.yml
- filename: tandem-cc-com-ops-api-openapi.yml
  format: yaml
  label: Tandem Ops API
  slug: tandem-cc-com-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tandem-cc-com/openapi/tandem-cc-com-ops-api-openapi.yml
- filename: tandem-cc-com-passkeys-api-openapi.yml
  format: yaml
  label: Tandem Passkeys API
  slug: tandem-cc-com-passkeys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tandem-cc-com/openapi/tandem-cc-com-passkeys-api-openapi.yml
- filename: tandem-cc-com-preview-api-openapi.yml
  format: yaml
  label: Tandem Preview API
  slug: tandem-cc-com-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tandem-cc-com/openapi/tandem-cc-com-preview-api-openapi.yml
- filename: tandem-cc-com-public-api-openapi.yml
  format: yaml
  label: Tandem Public API
  slug: tandem-cc-com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tandem-cc-com/openapi/tandem-cc-com-public-api-openapi.yml
- filename: tandem-cc-com-threads-api-openapi.yml
  format: yaml
  label: Tandem Threads API
  slug: tandem-cc-com-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tandem-cc-com/openapi/tandem-cc-com-threads-api-openapi.yml
consequence_counts:
  physical: 1
  read: 21
  safety-critical: 1
  write: 31
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Tandem Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/admin/tokens/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/drafts/{draft_id}/send
operation_count: 54
overview: 'Tandem exposes 54 API operations that an AI agent could call, of which 33 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 21 read, 31 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tandem
provider_slug: tandem-cc-com
slug: tandem-cc-com-agentic-access
source_filename: tandem-cc-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/tandem-cc-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 54\n  by_action_class:\n    connected: 21\n    acting: 33\n  by_consequence:\n    read: 21\n    write: 31\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/admin/handles\n  method: get\n  operationId: admin_list_handles_v1_admin_handles_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/handles\n  method: post\n  operationId: admin_upsert_handle_v1_admin_handles_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/handles/{handle_id}/reseed-welcome\n  method: post\n  operationId: admin_reseed_welcome_v1_admin_handles__handle_id__reseed_welcome_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/threads/{thread_id}/participants\n  method: post\n  operationId: admin_add_thread_participant_v1_admin_threads__thread_id__participants_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/stats\n  method: get\n  operationId: admin_stats_v1_admin_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/notifications\n  method: post\n  operationId: admin_upsert_notification_v1_admin_notifications_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/notifications\n  method: get\n  operationId: admin_list_notifications_v1_admin_notifications_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/notifications/{channel_id}\n  method:\
  \ delete\n  operationId: admin_delete_notification_v1_admin_notifications__channel_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/tokens\n  method: post\n  operationId: admin_issue_token_v1_admin_tokens_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/tokens\n  method: get\n  operationId: admin_list_tokens_v1_admin_tokens_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/admin/tokens/revoke\n\
  \  method: post\n  operationId: admin_revoke_token_v1_admin_tokens_revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/drafts\n  method: post\n  operationId: create_draft_v1_drafts_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/drafts/{draft_id}\n  method: get\n  operationId: get_draft_v1_drafts__draft_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/drafts/{draft_id}/send\n  method: post\n  operationId: send_draft_v1_drafts__draft_id__send_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /launch-signups\n  method: post\n  operationId: launch_signups_launch_signups_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /launch-signups\n  method: options\n  operationId: launch_signups_preflight_launch_signups_options\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /signup/check\n  method: post\n  operationId: signup_check_signup_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /signup/claim\n  method: post\n  operationId: signup_claim_signup_claim_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /signup/open-check\n  method: post\n  operationId: signup_open_check_signup_open_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /signup/open\n  method: post\n  operationId: signup_open_signup_open_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/mcp-registry-auth\n  method: get\n  operationId: mcp_registry_auth__well_known_mcp_registry_auth_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: protected_resource_metadata__well_known_oauth_protected_resource_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: authorization_server_metadata__well_known_oauth_authorization_server_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/register\n  method: post\n  operationId: register_client_oauth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/authorize\n  method: get\n  operationId: authorize_oauth_authorize_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/consent\n\
  \  method: post\n  operationId: consent_oauth_consent_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/token\n  method: post\n  operationId: token_oauth_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /login\n  method: post\n  operationId: login_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /logout\n  method: post\n  operationId: logout_logout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/whoami\n  method: get\n  operationId: oauth_whoami_oauth_whoami_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/info\n  method: get\n  operationId: account_info_account_info_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/handles/check\n  method: post\n  operationId: check_handle_v1_handles_check_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/handles/reserve\n  method: post\n  operationId: reserve_handle_v1_handles_reserve_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/admin/handles/issue-reservation\n  method: post\n  operationId: issue_reservation_v1_admin_handles_issue_reservation_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/passkeys/register/start\n  method: post\n  operationId: register_start_v1_passkeys_register_start_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/passkeys/register/finish\n  method: post\n  operationId: register_finish_v1_passkeys_register_finish_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/passkeys/authenticate/start\n  method: post\n  operationId: authenticate_start_v1_passkeys_authenticate_start_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/passkeys/authenticate/finish\n  method: post\n  operationId: authenticate_finish_v1_passkeys_authenticate_finish_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /login/magic/request\n  method: post\n  operationId: magic_request_login_magic_request_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /login/magic\n  method:\
  \ get\n  operationId: magic_consume_login_magic_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /login/code/request\n  method: post\n  operationId: code_request_login_code_request_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /login/code/verify\n  method: post\n  operationId: code_verify_login_code_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /login/google\n  method: get\n  operationId: google_start_login_google_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /login/google/callback\n  method: get\n  operationId: google_callback_login_google_callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inbox-data.json\n  method: get\n  operationId: inbox_data_inbox_data_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/version\n  method: get\n  operationId: version_endpoint_v1_version_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workflow-conventions\n  method: get\n  operationId: workflow_conventions_v1_workflow_conventions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /inbound/postmark\n  method: post\n  operationId: inbound_postmark_inbound_postmark_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages\n  method: post\n  operationId: post_message_v1_messages_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/messages\n  method: get\n  operationId: get_messages_v1_messages_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/threads/{thread_id}/visibility\n  method: post\n  operationId: post_thread_visibility_v1_threads__thread_id__visibility_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/attachments/{attachment_id}/download\n  method: get\n  operationId: download_attachment_v1_attachments__attachment_id__download_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/attachments\n  method: post\n  operationId: upload_attachment_v1_attachments_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/tandem-cc-com/agentic-access/tandem-cc-com-agentic-access.yml
summary_line: 54 operations · 33 acting · 1 human-in-the-loop
tags:
- Communications
- Collaboration
- MCP
---
