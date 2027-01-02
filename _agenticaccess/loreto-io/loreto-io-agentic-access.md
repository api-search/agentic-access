---
acting_count: 42
action_class_counts:
  acting: 42
  connected: 51
api_specs:
- filename: loreto-io-admin-api-openapi.yml
  format: yaml
  label: Loreto Admin API
  slug: loreto-io-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-admin-api-openapi.yml
- filename: loreto-io-developer-portal-api-openapi.yml
  format: yaml
  label: Loreto Developer Portal API
  slug: loreto-io-developer-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-developer-portal-api-openapi.yml
- filename: loreto-io-discovery-api-openapi.yml
  format: yaml
  label: Loreto Discovery API
  slug: loreto-io-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-discovery-api-openapi.yml
- filename: loreto-io-guide-api-openapi.yml
  format: yaml
  label: Loreto Guide API
  slug: loreto-io-guide-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-guide-api-openapi.yml
- filename: loreto-io-harness-x402-api-openapi.yml
  format: yaml
  label: Loreto Harness X402 API
  slug: loreto-io-harness-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-harness-x402-api-openapi.yml
- filename: loreto-io-magazine-api-openapi.yml
  format: yaml
  label: Loreto Magazine API
  slug: loreto-io-magazine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-magazine-api-openapi.yml
- filename: loreto-io-manifest-api-openapi.yml
  format: yaml
  label: Loreto Manifest API
  slug: loreto-io-manifest-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-manifest-api-openapi.yml
- filename: loreto-io-restaurants-api-openapi.yml
  format: yaml
  label: Loreto Restaurants API
  slug: loreto-io-restaurants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-restaurants-api-openapi.yml
- filename: loreto-io-scripts-api-openapi.yml
  format: yaml
  label: Loreto Scripts API
  slug: loreto-io-scripts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-scripts-api-openapi.yml
- filename: loreto-io-skills-api-openapi.yml
  format: yaml
  label: Loreto Skills API
  slug: loreto-io-skills-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-skills-api-openapi.yml
- filename: loreto-io-tracking-api-openapi.yml
  format: yaml
  label: Loreto Tracking API
  slug: loreto-io-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-tracking-api-openapi.yml
- filename: loreto-io-webhooks-api-openapi.yml
  format: yaml
  label: Loreto Webhooks API
  slug: loreto-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-webhooks-api-openapi.yml
- filename: loreto-io-x402-demo-api-openapi.yml
  format: yaml
  label: Loreto X402 Demo API
  slug: loreto-io-x402-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/loreto-io/openapi/loreto-io-x402-demo-api-openapi.yml
consequence_counts:
  physical: 5
  read: 51
  safety-critical: 7
  write: 30
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 7
kind: agentic-access
layout: agentic-access
method: generated
name: Loreto Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /admin/claude-remote
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/portal-keys/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/scripts/{name}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/users/{email}/reset-usage
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /admin/x402-demo/preflight-mainnet
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /portal/keys/{key_id}/revoke
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /portal/reset-password
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /admin/deploy/api
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /admin/deploy/web
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /admin/x402-demo/run
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /portal/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /track/api/send
operation_count: 93
overview: 'Loreto exposes 93 API operations that an AI agent could call, of which 42 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 51 read, 30 write, 5 physical, and 7 safety-critical.


  7 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Loreto
provider_slug: loreto-io
slug: loreto-io-agentic-access
source_filename: loreto-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/loreto-io-skills-generator-openapi.yml, openapi/loreto-io-trotro-guide-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 93\n  by_action_class:\n    acting: 42\n    connected: 51\n  by_consequence:\n    write: 30\n    read: 51\n    safety-critical: 7\n    physical: 5\n  human_in_the_loop_required: 7\noperations:\n- path: /api/v1/skills/generate\n  method: post\n  operationId: generate_from_url_api_v1_skills_generate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/skills/generate/upload\n  method: post\n  operationId: generate_from_upload_api_v1_skills_generate_upload_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/skills/generate/async\n  method: post\n  operationId: generate_from_url_async_api_v1_skills_generate_async_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/skills/jobs/{job_id}\n  method: get\n  operationId: get_generation_job_api_v1_skills_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/harness/prepare\n  method: post\n  operationId: prepare_api_v1_harness_prepare_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/harness/prepare/{prepare_id}\n  method: get\n  operationId: prepared_api_v1_harness_prepare__prepare_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/harness/x402\n  method: post\n  operationId: harness_x402_api_v1_harness_x402_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/harness/x402/file\n  method: post\n  operationId: harness_file_x402_api_v1_harness_x402_file_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/harness\n  method: get\n  operationId: harness_info_api_v1_harness_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/skills/manifest/{generation_id}\n  method: get\n  operationId: get_manifest_api_v1_skills_manifest__generation_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /portal/plans\n  method: get\n  operationId: list_plans_portal_plans_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portal/x402/info\n  method: get\n  operationId: x402_info_portal_x402_info_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portal/signup\n  method: post\n  operationId: signup_portal_signup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portal/login\n  method: post\n  operationId: login_portal_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n  \
  \  subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portal/oauth-login\n  method: post\n  operationId: oauth_login_portal_oauth_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portal/forgot-password\n  method: post\n  operationId: forgot_password_portal_forgot_password_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portal/reset-password\n  method:\
  \ post\n  operationId: reset_password_portal_reset_password_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /portal/keys\n  method: get\n  operationId: list_keys_portal_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portal/keys\n  method: post\n  operationId: create_key_portal_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /portal/keys/{key_id}/revoke\n\
  \  method: post\n  operationId: revoke_key_portal_keys__key_id__revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /portal/usage\n  method: get\n  operationId: get_usage_portal_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /portal/checkout\n  method: post\n  operationId: create_checkout_session_portal_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /portal/billing-portal\n  method: post\n  operationId: create_billing_portal_session_portal_billing_portal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/stripe\n  method: post\n  operationId: stripe_webhook_webhooks_stripe_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /track/script.js\n  method: get\n  operationId: umami_script_track_script_js_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /track/umami.js\n  method: get\n  operationId: umami_raw_script_track_umami_js_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /track/api/send\n  method: post\n  operationId: umami_collect_track_api_send_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/portal-keys/register\n  method: post\n  operationId: portal_key_register_admin_portal_keys_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/portal-keys/revoke\n  method: post\n  operationId: portal_key_revoke_admin_portal_keys_revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/portal-usage/{email}\n  method: get\n  operationId: portal_usage_admin_portal_usage__email__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/status\n  method: get\n  operationId: service_status_admin_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /admin/restart-cloudflared\n  method: post\n  operationId: restart_cloudflared_admin_restart_cloudflared_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/restart-api\n  method: post\n  operationId: restart_api_admin_restart_api_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/deploy/web\n  method: post\n  operationId: deploy_web_admin_deploy_web_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/deploy/api\n  method: post\n  operationId: deploy_api_admin_deploy_api_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/db/download\n  method: get\n  operationId: download_db_admin_db_download_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/claude-remote\n  method: post\n  operationId: start_claude_remote_admin_claude_remote_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/claude-remote\n  method: get\n  operationId: get_claude_remote_admin_claude_remote_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/claude-remote\n  method: delete\n  operationId: stop_claude_remote_admin_claude_remote_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/remote\n  method: get\n  operationId: remote_page_admin_remote_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/dashboard\n  method: get\n  operationId: get_dashboard_admin_dashboard_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/users/{email}\n  method: delete\n  operationId: delete_user_admin_users__email__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/users/restore\n  method: post\n  operationId: restore_users_admin_users_restore_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/users/backfill-keys\n  method: post\n  operationId: backfill_missing_api_keys_admin_users_backfill_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/users/{email}/reset-usage\n  method: post\n  operationId: reset_user_usage_admin_users__email__reset_usage_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/metrics/cost\n\
  \  method: get\n  operationId: metrics_cost_admin_metrics_cost_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/metrics/overview\n  method: get\n  operationId: metrics_overview_admin_metrics_overview_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/metrics/pageviews\n  method: get\n  operationId: metrics_pageviews_admin_metrics_pageviews_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/metrics/events\n  method: get\n  operationId: metrics_events_admin_metrics_events_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/metrics/referrers\n\
  \  method: get\n  operationId: metrics_referrers_admin_metrics_referrers_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/metrics/series\n  method: get\n  operationId: metrics_series_admin_metrics_series_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/metrics/realtime\n  method: get\n  operationId: metrics_realtime_admin_metrics_realtime_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/metrics/endpoints\n  method: get\n  operationId: metrics_endpoints_admin_metrics_endpoints_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/metrics/funnel\n\
  \  method: get\n  operationId: metrics_funnel_admin_metrics_funnel_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/users\n  method: get\n  operationId: get_all_users_admin_users_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/credits\n  method: get\n  operationId: get_credits_admin_credits_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/credits/{provider}/topup\n  method: post\n  operationId: record_topup_admin_credits__provider__topup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/credits/usage\n  method: post\n  operationId: record_llm_usage_admin_credits_usage_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/credits/refresh\n  method: post\n  operationId: refresh_credits_admin_credits_refresh_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/marketing/draft/{idea_id}\n  method: post\n  operationId: marketing_put_draft_admin_marketing_draft__idea_id__post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/marketing/draft/{idea_id}\n  method: get\n  operationId: marketing_get_draft_admin_marketing_draft__idea_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/marketing/archive\n  method: post\n  operationId: marketing_archive_admin_marketing_archive_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/marketing/queue\n  method: get\n  operationId: marketing_queue_admin_marketing_queue_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/marketing/queue\n  method: post\n  operationId: marketing_enqueue_admin_marketing_queue_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/marketing/queue/{idea_id}\n  method: post\n  operationId: marketing_decide_admin_marketing_queue__idea_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/marketing/queue/{idea_id}\n  method: patch\n  operationId:\
  \ marketing_decide_admin_marketing_queue__idea_id__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/marketing/next\n  method: get\n  operationId: marketing_next_admin_marketing_next_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/automation/marketing\n  method: get\n  operationId: marketing_switch_state_admin_automation_marketing_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/automation/marketing\n  method: post\n  operationId: marketing_switch_set_admin_automation_marketing_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/scripts\n  method: get\n  operationId: list_scripts_admin_scripts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/scripts/{name}/start\n  method: post\n  operationId: start_script_admin_scripts__name__start_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/scripts/{name}/logs\n  method: get\n  operationId: get_script_logs_admin_scripts__name__logs_get\n  x-agentic-access:\n  \
  \  action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/scripts/{name}/status\n  method: get\n  operationId: get_script_status_admin_scripts__name__status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/scripts/{name}/stop\n  method: post\n  operationId: stop_script_admin_scripts__name__stop_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/x402-demo/status\n  method: get\n  operationId: status_admin_x402_demo_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/x402-demo/run\n  method: post\n  operationId: run_demo_admin_x402_demo_run_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/x402-demo/payments\n  method: get\n  operationId: list_payments_admin_x402_demo_payments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/x402-demo/preflight-mainnet\n  method: post\n  operationId: preflight_mainnet_admin_x402_demo_preflight_mainnet_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /admin/x402-demo/reconcile\n  method: get\n  operationId: reconcile_admin_x402_demo_reconcile_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/x402-demo/sweep-status\n  method: get\n  operationId: sweep_status_admin_x402_demo_sweep_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1\n  method: get\n  operationId: index_v1_get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: get\n  operationId: search_v1_search_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/restaurants\n  method: get\n  operationId: list_restaurants_v1_restaurants_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/restaurants/{slug}\n  method: get\n  operationId: restaurant_v1_restaurants__slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/restaurants/{slug}/jsonld\n  method: get\n  operationId: restaurant_jsonld_v1_restaurants__slug__jsonld_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/restaurants/{slug}/history\n  method: get\n  operationId: restaurant_history_v1_restaurants__slug__history_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/guide\n  method: get\n  operationId: guide_v1_guide_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/changes\n  method: get\n  operationId: trust_changes_v1_changes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/countries\n  method: get\n  operationId: countries_v1_countries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/magazine\n  method: get\n  operationId: magazine_v1_magazine_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/magazine/{issue}\n  method: get\n  operationId: magazine_issue_v1_magazine__issue__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/magazine/{issue}/{article}\n  method: get\n  operationId: magazine_article_v1_magazine__issue___article__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/loreto-io/agentic-access/loreto-io-agentic-access.yml
summary_line: 93 operations · 42 acting · 7 human-in-the-loop
tags:
- Agent Skills
- AI Coding Agents
- Claude Code
- MCP
- x402
- Developer Tools
- Restaurant
- Africa
---
