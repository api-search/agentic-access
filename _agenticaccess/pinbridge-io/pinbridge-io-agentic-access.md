---
acting_count: 53
action_class_counts:
  acting: 53
  connected: 44
api_specs:
- filename: pinbridge-io-activity-logs-api-openapi.yml
  format: yaml
  label: PinBridge Activity Logs API
  slug: pinbridge-io-activity-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-activity-logs-api-openapi.yml
- filename: pinbridge-io-analytics-api-openapi.yml
  format: yaml
  label: PinBridge Analytics API
  slug: pinbridge-io-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-analytics-api-openapi.yml
- filename: pinbridge-io-api-keys-api-openapi.yml
  format: yaml
  label: PinBridge API Keys API
  slug: pinbridge-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-api-keys-api-openapi.yml
- filename: pinbridge-io-assets-api-openapi.yml
  format: yaml
  label: PinBridge Assets API
  slug: pinbridge-io-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-assets-api-openapi.yml
- filename: pinbridge-io-auth-api-openapi.yml
  format: yaml
  label: PinBridge Auth API
  slug: pinbridge-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-auth-api-openapi.yml
- filename: pinbridge-io-billing-api-openapi.yml
  format: yaml
  label: PinBridge Billing API
  slug: pinbridge-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-billing-api-openapi.yml
- filename: pinbridge-io-dashboard-api-openapi.yml
  format: yaml
  label: PinBridge Dashboard API
  slug: pinbridge-io-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-dashboard-api-openapi.yml
- filename: pinbridge-io-email-preferences-api-openapi.yml
  format: yaml
  label: PinBridge Email Preferences API
  slug: pinbridge-io-email-preferences-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-email-preferences-api-openapi.yml
- filename: pinbridge-io-jobs-api-openapi.yml
  format: yaml
  label: PinBridge Jobs API
  slug: pinbridge-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-jobs-api-openapi.yml
- filename: pinbridge-io-link-domains-api-openapi.yml
  format: yaml
  label: PinBridge Link domains API
  slug: pinbridge-io-link-domains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-link-domains-api-openapi.yml
- filename: pinbridge-io-mcp-api-openapi.yml
  format: yaml
  label: PinBridge MCP API
  slug: pinbridge-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-mcp-api-openapi.yml
- filename: pinbridge-io-pins-api-openapi.yml
  format: yaml
  label: PinBridge Pins API
  slug: pinbridge-io-pins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-pins-api-openapi.yml
- filename: pinbridge-io-pinterest-api-openapi.yml
  format: yaml
  label: PinBridge Pinterest API
  slug: pinbridge-io-pinterest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-pinterest-api-openapi.yml
- filename: pinbridge-io-projects-api-openapi.yml
  format: yaml
  label: PinBridge Projects API
  slug: pinbridge-io-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-projects-api-openapi.yml
- filename: pinbridge-io-rate-limiting-api-openapi.yml
  format: yaml
  label: PinBridge Rate Limiting API
  slug: pinbridge-io-rate-limiting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-rate-limiting-api-openapi.yml
- filename: pinbridge-io-schedules-api-openapi.yml
  format: yaml
  label: PinBridge Schedules API
  slug: pinbridge-io-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-schedules-api-openapi.yml
- filename: pinbridge-io-team-api-openapi.yml
  format: yaml
  label: PinBridge Team API
  slug: pinbridge-io-team-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-team-api-openapi.yml
- filename: pinbridge-io-webhooks-api-openapi.yml
  format: yaml
  label: PinBridge Webhooks API
  slug: pinbridge-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pinbridge-io/openapi/pinbridge-io-webhooks-api-openapi.yml
consequence_counts:
  read: 44
  safety-critical: 5
  write: 48
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 5
kind: agentic-access
layout: agentic-access
method: generated
name: PinBridge Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/api-keys/{key_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/auth/reset-password
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/pinterest/accounts/{account_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/projects/sandbox/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/team/invitations/{invitation_id}
operation_count: 97
overview: 'PinBridge exposes 97 API operations that an AI agent could call, of which 53 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 44 read, 48 write, and 5 safety-critical.


  5 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PinBridge
provider_slug: pinbridge-io
slug: pinbridge-io-agentic-access
source_filename: pinbridge-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/pinbridge-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 97\n  by_action_class:\n    acting: 53\n    connected: 44\n  by_consequence:\n    write: 48\n    read: 44\n    safety-critical: 5\n  human_in_the_loop_required: 5\noperations:\n- path: /v1/auth/register\n  method: post\n  operationId: register_v1_auth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/login\n  method: post\n  operationId: login_v1_auth_login_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/google/status\n  method: get\n  operationId: google_login_status_v1_auth_google_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/google/login\n  method: get\n  operationId: google_login_v1_auth_google_login_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/google/callback\n  method: get\n  operationId: google_callback_v1_auth_google_callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /v1/auth/google/complete\n  method: post\n  operationId: google_complete_v1_auth_google_complete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/forgot-password\n  method: post\n  operationId: forgot_password_v1_auth_forgot_password_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/reset-password\n  method: post\n  operationId: reset_password_v1_auth_reset_password_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/auth/change-password\n  method: post\n  operationId: change_password_v1_auth_change_password_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/email/verify/request\n  method: post\n  operationId: request_email_verification_v1_auth_email_verify_request_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/auth/email/change/request\n  method: post\n  operationId: request_primary_email_change_v1_auth_email_change_request_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/email/verify\n  method: get\n  operationId: verify_email_v1_auth_email_verify_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/email/change/confirm\n  method: get\n  operationId: confirm_primary_email_change_v1_auth_email_change_confirm_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/me\n  method: get\n  operationId:\
  \ me_v1_auth_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/profile\n  method: get\n  operationId: get_profile_v1_auth_profile_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/profile\n  method: put\n  operationId: update_profile_v1_auth_profile_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/email/unsubscribe\n  method: get\n  operationId: unsubscribe_v1_email_unsubscribe_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/email/preferences\n  method: get\n  operationId: get_preferences_v1_email_preferences_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/email/preferences\n  method: patch\n  operationId: update_preferences_v1_email_preferences_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects\n  method: get\n  operationId: list_projects_v1_projects_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/projects/sandbox\n  method: post\n  operationId: create_sandbox_project_v1_projects_sandbox_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/projects/sandbox/reset\n  method: post\n  operationId: reset_sandbox_project_data_v1_projects_sandbox_reset_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/projects/switch\n  method: post\n  operationId: switch_project_v1_projects_switch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api-keys\n  method: post\n  operationId: create_api_key_v1_api_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api-keys\n  method: get\n  operationId: list_api_keys_v1_api_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-keys/{key_id}\n  method: patch\n  operationId: update_api_key_v1_api_keys__key_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /v1/api-keys/{key_id}\n  method: delete\n  operationId: revoke_api_key_v1_api_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/pinterest/oauth/start\n  method: get\n  operationId: start_oauth_v1_pinterest_oauth_start_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pinterest/oauth/callback\n  method: get\n  operationId: oauth_callback_v1_pinterest_oauth_callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pinterest/accounts\n\
  \  method: get\n  operationId: list_pinterest_accounts_v1_pinterest_accounts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pinterest/accounts/{account_id}\n  method: delete\n  operationId: revoke_pinterest_account_v1_pinterest_accounts__account_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/pinterest/boards\n  method: get\n  operationId: list_boards_v1_pinterest_boards_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pinterest/boards\n  method: post\n  operationId: create_board_v1_pinterest_boards_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pinterest/boards/{board_id}/access\n  method: get\n  operationId: get_board_access_v1_pinterest_boards__board_id__access_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pinterest/accounts/{account_id}/analytics\n  method: get\n  operationId: get_account_analytics_v1_pinterest_accounts__account_id__analytics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pinterest/terms/related\n  method: get\n  operationId: list_related_terms_v1_pinterest_terms_related_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pinterest/boards/{board_id}\n  method: patch\n  operationId: update_board_v1_pinterest_boards__board_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pinterest/boards/{board_id}\n  method: delete\n  operationId: delete_board_v1_pinterest_boards__board_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assets\n  method: get\n  operationId: list_assets_v1_assets_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assets\n  method: delete\n  operationId: bulk_delete_assets_v1_assets_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assets/images\n  method: post\n  operationId: upload_image_asset_v1_assets_images_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assets/videos\n  method: post\n  operationId: upload_video_asset_v1_assets_videos_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assets/{asset_id}\n  method: delete\n  operationId: delete_asset_v1_assets__asset_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assets/{asset_id}\n  method: get\n  operationId: get_asset_v1_assets__asset_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assets/{asset_id}/content\n  method: get\n  operationId: get_asset_content_v1_assets__asset_id__content_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pins\n  method: post\n  operationId: create_pin_v1_pins_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pins\n  method: get\n  operationId: list_pins_v1_pins_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pins/validate\n  method: post\n  operationId: validate_pin_v1_pins_validate_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pins/batch\n  method: post\n  operationId:\
  \ create_pins_batch_v1_pins_batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pins/imports/json\n  method: post\n  operationId: create_json_import_job_v1_pins_imports_json_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pins/imports/csv\n  method: post\n  operationId: create_csv_import_job_v1_pins_imports_csv_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pins/imports/{job_id}\n  method: get\n  operationId: get_import_job_v1_pins_imports__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pins/imports\n  method: get\n  operationId: list_import_jobs_v1_pins_imports_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pins/{pin_id}\n  method: get\n  operationId: get_pin_v1_pins__pin_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pins/{pin_id}\n  method: patch\n  operationId: update_pin_v1_pins__pin_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pins/{pin_id}\n  method: delete\n  operationId: delete_pin_v1_pins__pin_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pins/{pin_id}/analytics\n  method: get\n  operationId: get_pin_analytics_v1_pins__pin_id__analytics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pins/{pin_id}/retry\n  method: post\n  operationId: retry_failed_pin_v1_pins__pin_id__retry_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pins/bulk-delete\n  method: post\n  operationId: bulk_delete_pins_v1_pins_bulk_delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pins/bulk-retry\n  method: post\n  operationId: bulk_retry_pins_v1_pins_bulk_retry_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/link-domains/{domain}\n\
  \  method: get\n  operationId: get_link_domain_status_v1_link_domains__domain__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/link-domains/{domain}/retry-request\n  method: post\n  operationId: request_link_domain_retry_v1_link_domains__domain__retry_request_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/analytics/overview\n  method: get\n  operationId: get_analytics_overview_v1_analytics_overview_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analytics/pins\n  method: get\n  operationId: list_pin_analytics_v1_analytics_pins_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analytics/accounts/{account_id}/collect\n  method: post\n  operationId: collect_account_analytics_v1_analytics_accounts__account_id__collect_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/schedules\n  method: post\n  operationId: create_schedule_v1_schedules_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/schedules\n  method: get\n  operationId:\
  \ list_schedules_v1_schedules_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/schedules/validate\n  method: post\n  operationId: validate_schedule_v1_schedules_validate_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/schedules/{schedule_id}\n  method: get\n  operationId: get_schedule_v1_schedules__schedule_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/schedules/{schedule_id}\n  method: patch\n  operationId: update_schedule_v1_schedules__schedule_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/schedules/{schedule_id}\n  method: delete\n  operationId: delete_schedule_v1_schedules__schedule_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/schedules/{schedule_id}/cancel\n  method: post\n  operationId: cancel_schedule_v1_schedules__schedule_id__cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/schedules/bulk-cancel\n  method: post\n  operationId: bulk_cancel_schedules_v1_schedules_bulk_cancel_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/schedules/{schedule_id}/retry\n  method: post\n  operationId: retry_schedule_v1_schedules__schedule_id__retry_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/schedules/bulk-retry\n  method: post\n  operationId: bulk_retry_schedules_v1_schedules_bulk_retry_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/schedules/bulk-delete\n  method: post\n  operationId: bulk_delete_schedules_v1_schedules_bulk_delete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dashboard/summary\n  method: get\n  operationId: get_dashboard_summary_v1_dashboard_summary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: create_webhook_v1_webhooks_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: get\n  operationId: list_webhooks_v1_webhooks_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{webhook_id}\n  method: get\n  operationId: get_webhook_v1_webhooks__webhook_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{webhook_id}\n  method: patch\n  operationId: update_webhook_v1_webhooks__webhook_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{webhook_id}\n\
  \  method: delete\n  operationId: delete_webhook_v1_webhooks__webhook_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rate-meter\n  method: get\n  operationId: get_rate_meter_v1_rate_meter_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{job_id}\n  method: get\n  operationId: get_job_status_v1_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/status\n  method: get\n  operationId: get_billing_status_v1_billing_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/activity-logs\n  method: get\n  operationId: list_activity_logs_v1_activity_logs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/team/invitations/preview\n  method: get\n  operationId: preview_team_invitation_v1_team_invitations_preview_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/team/members\n  method: get\n  operationId: list_team_members_v1_team_members_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/team/invitations\n  method: get\n  operationId: list_team_invitations_v1_team_invitations_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/team/invitations\n  method: post\n  operationId: create_team_invitation_route_v1_team_invitations_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/team/invitations/{invitation_id}/resend\n  method: post\n  operationId: resend_team_invitation_route_v1_team_invitations__invitation_id__resend_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/team/invitations/{invitation_id}\n  method: delete\n  operationId: revoke_team_invitation_route_v1_team_invitations__invitation_id__delete\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/team/members/{member_id}\n  method: patch\n  operationId: update_team_member_v1_team_members__member_id__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/team/members/{member_id}\n  method: delete\n  operationId: remove_team_member_v1_team_members__member_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/team/invitations/accept\n  method: post\n  operationId: accept_team_invitation_route_v1_team_invitations_accept_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mcp/quota\n  method: get\n  operationId: get_mcp_quota_v1_mcp_quota_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/mcp/track\n  method: post\n  operationId: track_mcp_request_v1_mcp_track_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/pinbridge-io/agentic-access/pinbridge-io-agentic-access.yml
summary_line: 97 operations · 53 acting · 5 human-in-the-loop
tags:
- Pinterest
- Social Media Publishing
- Automation
- AI Assistant
- E-Commerce
- Agency Tools
---
