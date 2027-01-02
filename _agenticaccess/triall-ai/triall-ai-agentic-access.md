---
acting_count: 31
action_class_counts:
  acting: 31
  connected: 36
api_specs:
- filename: triall-ai-admin-api-openapi.yml
  format: yaml
  label: Triall Admin API
  slug: triall-ai-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-admin-api-openapi.yml
- filename: triall-ai-analyze-task-api-openapi.yml
  format: yaml
  label: Triall Analyze Task API
  slug: triall-ai-analyze-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-analyze-task-api-openapi.yml
- filename: triall-ai-auth-api-openapi.yml
  format: yaml
  label: Triall Auth API
  slug: triall-ai-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-auth-api-openapi.yml
- filename: triall-ai-best-models-api-openapi.yml
  format: yaml
  label: Triall Best Models API
  slug: triall-ai-best-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-best-models-api-openapi.yml
- filename: triall-ai-config-api-openapi.yml
  format: yaml
  label: Triall Config API
  slug: triall-ai-config-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-config-api-openapi.yml
- filename: triall-ai-contact-api-openapi.yml
  format: yaml
  label: Triall Contact API
  slug: triall-ai-contact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-contact-api-openapi.yml
- filename: triall-ai-credits-api-openapi.yml
  format: yaml
  label: Triall Credits API
  slug: triall-ai-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-credits-api-openapi.yml
- filename: triall-ai-example-videos-api-openapi.yml
  format: yaml
  label: Triall Example Videos API
  slug: triall-ai-example-videos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-example-videos-api-openapi.yml
- filename: triall-ai-health-api-openapi.yml
  format: yaml
  label: Triall Health API
  slug: triall-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-health-api-openapi.yml
- filename: triall-ai-keys-api-openapi.yml
  format: yaml
  label: Triall Keys API
  slug: triall-ai-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-keys-api-openapi.yml
- filename: triall-ai-leaderboard-api-openapi.yml
  format: yaml
  label: Triall Leaderboard API
  slug: triall-ai-leaderboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-leaderboard-api-openapi.yml
- filename: triall-ai-mcp-api-openapi.yml
  format: yaml
  label: Triall MCP API
  slug: triall-ai-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-mcp-api-openapi.yml
- filename: triall-ai-models-api-openapi.yml
  format: yaml
  label: Triall Models API
  slug: triall-ai-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-models-api-openapi.yml
- filename: triall-ai-oauth-api-openapi.yml
  format: yaml
  label: Triall OAuth API
  slug: triall-ai-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-oauth-api-openapi.yml
- filename: triall-ai-reasoning-api-openapi.yml
  format: yaml
  label: Triall Reasoning API
  slug: triall-ai-reasoning-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-reasoning-api-openapi.yml
- filename: triall-ai-run-api-openapi.yml
  format: yaml
  label: Triall Run API
  slug: triall-ai-run-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-run-api-openapi.yml
- filename: triall-ai-sessions-api-openapi.yml
  format: yaml
  label: Triall Sessions API
  slug: triall-ai-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-sessions-api-openapi.yml
- filename: triall-ai-stats-api-openapi.yml
  format: yaml
  label: Triall Stats API
  slug: triall-ai-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-stats-api-openapi.yml
- filename: triall-ai-subscription-api-openapi.yml
  format: yaml
  label: Triall Subscription API
  slug: triall-ai-subscription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-subscription-api-openapi.yml
- filename: triall-ai-usage-api-openapi.yml
  format: yaml
  label: Triall Usage API
  slug: triall-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-usage-api-openapi.yml
- filename: triall-ai-webhooks-api-openapi.yml
  format: yaml
  label: Triall Webhooks API
  slug: triall-ai-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/triall-ai/openapi/triall-ai-webhooks-api-openapi.yml
consequence_counts:
  read: 36
  safety-critical: 4
  write: 27
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 4
kind: agentic-access
layout: agentic-access
method: generated
name: Triall Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/admin/reset-anonymous
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/reasoning/{session_id}/stop
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/usage/reset
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/keys/{key_id}
operation_count: 67
overview: 'Triall exposes 67 API operations that an AI agent could call, of which 31 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 36 read, 27 write, and 4 safety-critical.


  4 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Triall
provider_slug: triall-ai
slug: triall-ai-agentic-access
source_filename: triall-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/triall-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 67\n  by_action_class:\n    acting: 31\n    connected: 36\n  by_consequence:\n    write: 27\n    read: 36\n    safety-critical: 4\n  human_in_the_loop_required: 4\noperations:\n- path: /api/webhooks/lemonsqueezy\n  method: post\n  operationId: lemonsqueezy_webhook_api_webhooks_lemonsqueezy_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/run\n  method: post\n  operationId:\
  \ api_start_run_api_v1_run_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/run/{session_id}/progress\n  method: get\n  operationId: api_run_progress_api_v1_run__session_id__progress_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/run/{session_id}/result\n  method: get\n  operationId: api_run_result_api_v1_run__session_id__result_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/run/{session_id}/pdf\n  method: get\n  operationId: api_run_pdf_api_v1_run__session_id__pdf_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keys\n  method: get\n  operationId: list_keys_api_v1_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keys\n  method: post\n  operationId: create_key_api_v1_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/keys/{key_id}\n  method: delete\n  operationId: revoke_key_api_v1_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n\
  \      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/credits\n  method: get\n  operationId: get_credits_api_v1_credits_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-protected-resource\n  method: get\n  operationId: protected_resource_metadata__well_known_oauth_protected_resource_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/oauth-authorization-server\n  method: get\n  operationId: authorization_server_metadata__well_known_oauth_authorization_server_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/register\n  method: post\n  operationId: oauth_register_oauth_register_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/authorize\n  method: get\n  operationId: oauth_authorize_oauth_authorize_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/login\n  method: post\n  operationId: oauth_login_oauth_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /oauth/social/{provider}\n  method: get\n  operationId: oauth_social_start_oauth_social__provider__get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/social/callback\n  method: get\n  operationId: oauth_social_callback_oauth_social_callback_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/token\n  method: post\n  operationId: oauth_token_oauth_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcp_endpoint_mcp_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/health\n  method: get\n  operationId: health_check_api_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/stats/hallucinations-caught\n  method: get\n  operationId: hallucinations_caught_api_stats_hallucinations_caught_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/models\n  method: get\n  operationId: list_models_api_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/config/models\n  method: get\n  operationId: get_model_config_api_config_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/models/test\n  method: post\n  operationId: test_model_connection_api_models_test_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/analyze-task\n  method: post\n  operationId: analyze_task_api_analyze_task_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reasoning/anonymous-status\n  method: get\n  operationId: anonymous_status_api_reasoning_anonymous_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n  \
  \  subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reasoning/start-anonymous\n  method: post\n  operationId: start_anonymous_reasoning_api_reasoning_start_anonymous_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reasoning/start\n  method: post\n  operationId: start_reasoning_api_reasoning_start_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reasoning/{session_id}/repair\n  method: post\n  operationId: repair_reasoning_api_reasoning__session_id__repair_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reasoning/{session_id}\n  method: get\n  operationId: get_session_api_reasoning__session_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reasoning/{session_id}/inject\n  method: post\n  operationId: inject_feedback_api_reasoning__session_id__inject_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reasoning/{session_id}/stop\n  method: post\n  operationId: stop_session_api_reasoning__session_id__stop_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/reasoning/{session_id}/abandon\n  method: post\n  operationId: abandon_session_api_reasoning__session_id__abandon_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reasoning/{session_id}/retry\n  method: post\n  operationId: retry_session_api_reasoning__session_id__retry_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reasoning/{session_id}/claim\n  method: post\n  operationId: claim_anonymous_session_api_reasoning__session_id__claim_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sessions\n  method: get\n  operationId: list_sessions_api_sessions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sessions/{session_id}\n  method: delete\n  operationId: delete_session_api_sessions__session_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/usage\n  method: get\n  operationId: get_usage_api_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/usage/reset\n  method: post\n  operationId: reset_usage_api_usage_reset_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/subscription/status\n  method: get\n  operationId: subscription_status_api_subscription_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/subscription/portal\n  method: get\n  operationId: subscription_portal_api_subscription_portal_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/subscription/cancel\n  method: post\n  operationId: cancel_subscription_api_subscription_cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/best-models\n  method: get\n  operationId: get_best_models_api_best_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/leaderboard/update\n  method: post\n  operationId:\
  \ update_leaderboard_api_leaderboard_update_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/stats\n  method: get\n  operationId: admin_stats_api_admin_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/usage\n  method: get\n  operationId: admin_usage_api_admin_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/check\n  method: get\n  operationId: admin_check_api_admin_check_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /api/admin/users\n  method: get\n  operationId: admin_users_api_admin_users_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/users/{user_id}\n  method: get\n  operationId: admin_user_detail_api_admin_users__user_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/users/{user_id}/adjust-credits\n  method: post\n  operationId: admin_adjust_credits_api_admin_users__user_id__adjust_credits_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/alerts\n  method: get\n\
  \  operationId: admin_alerts_api_admin_alerts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/alerts/{alert_id}/resolve\n  method: post\n  operationId: admin_resolve_alert_api_admin_alerts__alert_id__resolve_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/reset-anonymous\n  method: post\n  operationId: admin_reset_anonymous_api_admin_reset_anonymous_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /api/example-videos\n  method: get\n  operationId: get_example_videos_api_example_videos_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/example-videos\n  method: post\n  operationId: admin_add_example_video_api_admin_example_videos_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/example-videos/{video_id}\n  method: delete\n  operationId: admin_delete_example_video_api_admin_example_videos__video_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/system-info\n  method: get\n  operationId: admin_system_info_api_admin_system_info_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/subscription-stats\n  method: get\n  operationId: admin_subscription_stats_api_admin_subscription_stats_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/billing-diagnostics\n  method: get\n  operationId: admin_billing_diagnostics_api_admin_billing_diagnostics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/subscriptions\n  method: get\n  operationId: admin_subscriptions_api_admin_subscriptions_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/subscriptions/{subscription_id}/credit-logs\n  method: get\n  operationId: admin_subscription_credit_logs_api_admin_subscriptions__subscription_id__credit_logs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/topup-inventory\n  method: get\n  operationId: admin_topup_inventory_api_admin_topup_inventory_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/gift-subscription\n  method: post\n  operationId: admin_gift_subscription_api_admin_gift_subscription_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/activity-feed\n  method: get\n  operationId: admin_activity_feed_api_admin_activity_feed_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/session/{session_id}/files\n  method: get\n  operationId: admin_session_files_api_admin_session__session_id__files_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/signup\n  method: post\n  operationId: signup_api_auth_signup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n   \
  \   - abnormal\n      - high-value\n    audit: required\n- path: /api/contact\n  method: post\n  operationId: submit_contact_api_contact_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/sessions/{session_id}/email-result\n  method: post\n  operationId: email_session_result_api_sessions__session_id__email_result_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/triall-ai/agentic-access/triall-ai-agentic-access.yml
summary_line: 67 operations · 31 acting · 4 human-in-the-loop
tags:
- Artificial Intelligence
- Verification
- Multi-Model
- Developer Tools
- Triall
---
