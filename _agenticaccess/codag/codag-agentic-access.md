---
acting_count: 46
action_class_counts:
  acting: 46
  connected: 41
api_specs:
- filename: codag-activate-api-openapi.yml
  format: yaml
  label: Codag Activate API
  slug: codag-activate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codag/openapi/codag-activate-api-openapi.yml
- filename: codag-admin-api-openapi.yml
  format: yaml
  label: Codag Admin API
  slug: codag-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codag/openapi/codag-admin-api-openapi.yml
- filename: codag-anonymous-api-openapi.yml
  format: yaml
  label: Codag Anonymous API
  slug: codag-anonymous-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codag/openapi/codag-anonymous-api-openapi.yml
- filename: codag-auth-api-openapi.yml
  format: yaml
  label: Codag Auth API
  slug: codag-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codag/openapi/codag-auth-api-openapi.yml
- filename: codag-billing-api-openapi.yml
  format: yaml
  label: Codag Billing API
  slug: codag-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codag/openapi/codag-billing-api-openapi.yml
- filename: codag-capsule-api-openapi.yml
  format: yaml
  label: Codag Capsule API
  slug: codag-capsule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codag/openapi/codag-capsule-api-openapi.yml
- filename: codag-cli-api-openapi.yml
  format: yaml
  label: Codag Cli API
  slug: codag-cli-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codag/openapi/codag-cli-api-openapi.yml
- filename: codag-compact-api-openapi.yml
  format: yaml
  label: Codag Compact API
  slug: codag-compact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codag/openapi/codag-compact-api-openapi.yml
- filename: codag-free-api-openapi.yml
  format: yaml
  label: Codag Free API
  slug: codag-free-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codag/openapi/codag-free-api-openapi.yml
- filename: codag-health-api-openapi.yml
  format: yaml
  label: Codag Health API
  slug: codag-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codag/openapi/codag-health-api-openapi.yml
- filename: codag-incident-memory-api-openapi.yml
  format: yaml
  label: Codag Incident Memory API
  slug: codag-incident-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codag/openapi/codag-incident-memory-api-openapi.yml
- filename: codag-install-sh-api-openapi.yml
  format: yaml
  label: Codag Install.sh API
  slug: codag-install-sh-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codag/openapi/codag-install-sh-api-openapi.yml
- filename: codag-internal-api-openapi.yml
  format: yaml
  label: Codag Internal API
  slug: codag-internal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codag/openapi/codag-internal-api-openapi.yml
- filename: codag-onboard-api-openapi.yml
  format: yaml
  label: Codag Onboard API
  slug: codag-onboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codag/openapi/codag-onboard-api-openapi.yml
- filename: codag-org-api-openapi.yml
  format: yaml
  label: Codag Org API
  slug: codag-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codag/openapi/codag-org-api-openapi.yml
- filename: codag-orgs-api-openapi.yml
  format: yaml
  label: Codag Orgs API
  slug: codag-orgs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codag/openapi/codag-orgs-api-openapi.yml
- filename: codag-parse-api-openapi.yml
  format: yaml
  label: Codag Parse API
  slug: codag-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codag/openapi/codag-parse-api-openapi.yml
- filename: codag-whoami-api-openapi.yml
  format: yaml
  label: Codag Whoami API
  slug: codag-whoami-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codag/openapi/codag-whoami-api-openapi.yml
- filename: codag-oauth-api-openapi.yml
  format: yaml
  label: Codag OAUTH API
  slug: codag-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codag/openapi/codag-oauth-api-openapi.yml
- filename: codag-agent-cost-api-openapi.yml
  format: yaml
  label: Codag Agent Cost API
  slug: codag-agent-cost-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/codag/openapi/codag-agent-cost-api-openapi.yml
consequence_counts:
  physical: 5
  read: 41
  safety-critical: 3
  write: 38
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Codag Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/admin/activation-codes/{code_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/org/keys/{key_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/orgs/{slug}/keys/{key_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/billing/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/billing/credits/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/org/invites
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/orgs/{slug}/invites
operation_count: 87
overview: 'Codag exposes 87 API operations that an AI agent could call, of which 46 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 41 read, 38 write, 5 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Codag
provider_slug: codag
slug: codag-agentic-access
source_filename: codag-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/codag-activate-api-openapi.yml, openapi/codag-admin-api-openapi.yml, openapi/codag-agent-cost-api-openapi.yml,\n  openapi/codag-anonymous-api-openapi.yml, openapi/codag-auth-api-openapi.yml, openapi/codag-billing-api-openapi.yml,\n  openapi/codag-capsule-api-openapi.yml, openapi/codag-cli-api-openapi.yml, openapi/codag-compact-api-openapi.yml,\n  openapi/codag-free-api-openapi.yml, openapi/codag-health-api-openapi.yml, openapi/codag-incident-memory-api-openapi.yml,\n  openapi/codag-install-sh-api-openapi.yml, openapi/codag-internal-api-openapi.yml, openapi/codag-oauth-api-openapi.yml,\n  openapi/codag-onboard-api-openapi.yml, openapi/codag-org-api-openapi.yml, openapi/codag-orgs-api-openapi.yml,\n  openapi/codag-parse-api-openapi.yml, openapi/codag-whoami-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing\
  \ this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 87\n  by_action_class:\n    connected: 41\n    acting: 46\n  by_consequence:\n    read: 41\n    write: 38\n    safety-critical: 3\n    physical: 5\n  human_in_the_loop_required: 3\noperations:\n- path: /api/activate/{code}\n  method: get\n  operationId: preview_activation_code_api_activate__code__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/activate/{code}/redeem\n  method: post\n  operationId: redeem_activation_code_api_activate__code__redeem_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/activation-codes\n\
  \  method: get\n  operationId: list_activation_codes_api_admin_activation_codes_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/admin/activation-codes\n  method: post\n  operationId: create_activation_code_api_admin_activation_codes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/admin/activation-codes/{code_id}\n  method: delete\n  operationId: revoke_activation_code_api_admin_activation_codes__code_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession:\
  \ true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/actions/reduce\n  method: post\n  operationId: reduce_action_v1_actions_reduce_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/metrics/batch\n  method: post\n  operationId: record_metrics_v1_metrics_batch_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage/summary\n  method: get\n  operationId: usage_summary_v1_usage_summary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage/timeseries\n  method: get\n  operationId: usage_timeseries_v1_usage_timeseries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage/breakdown\n  method: get\n  operationId: usage_breakdown_v1_usage_breakdown_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage/reliability\n  method: get\n  operationId: usage_reliability_v1_usage_reliability_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trials/report\n  method: get\n  operationId: trial_report_v1_trials_report_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/model-prices\n  method: get\n  operationId: model_prices_v1_model_prices_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/service/status\n  method: get\n  operationId: service_status_v1_service_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/status\n  method: get\n  operationId: auth_status_v1_auth_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/actions/self-test\n  method: post\n  operationId: action_self_test_v1_actions_self_test_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/workspace/policy\n  method: get\n  operationId: get_workspace_policy_v1_workspace_policy_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/workspace/policy\n  method: put\n  operationId: set_workspace_policy_v1_workspace_policy_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/anonymous/token\n  method: post\n  operationId: anonymous_token_endpoint_v1_anonymous_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/google\n  method: post\n  operationId: google_login_api_auth_google_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/me\n  method: get\n  operationId: get_me_api_auth_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/auth/me\n  method: patch\n  operationId: update_me_api_auth_me_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/logout\n  method: post\n  operationId: logout_api_auth_logout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/auth/console-session\n  method: post\n  operationId: mint_console_session_api_auth_console_session_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/state\n  method: get\n  operationId: get_billing_state_api_billing_state_get\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/billing/checkout\n  method: post\n  operationId: create_checkout_api_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/credits/checkout\n  method: post\n  operationId: create_credit_pack_checkout_api_billing_credits_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /api/billing/portal\n  method: post\n  operationId: create_portal_api_billing_portal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/monthly-switch-portal\n  method: post\n  operationId: create_monthly_switch_portal_api_billing_monthly_switch_portal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/cancel\n  method: post\n  operationId: cancel_with_refund_api_billing_cancel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/webhooks/stripe\n  method: post\n  operationId: stripe_webhook_api_billing_webhooks_stripe_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/capsule\n  method: post\n  operationId: capsule_endpoint_v1_capsule_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/cli/confirm\n  method: post\n  operationId: cli_confirm_api_cli_confirm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/cli/deny\n  method: post\n  operationId: cli_deny_api_cli_deny_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/compact\n  method: post\n  operationId: compact_endpoint_v1_compact_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/compact/jobs\n  method: post\n  operationId: compact_job_create_endpoint_v1_compact_jobs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/compact/jobs/{job_id}\n  method: get\n  operationId: compact_job_get_endpoint_v1_compact_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/free/compact\n  method: post\n  operationId: free_compact_endpoint_v1_free_compact_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/incident-memory/search\n  method: post\n  operationId: incident_memory_search_endpoint_v1_incident_memory_search_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/incident-memory/{incident_id}\n  method: get\n  operationId: incident_memory_detail_endpoint_v1_incident_memory__incident_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/incident-memory/{incident_id}\n  method: delete\n  operationId: incident_memory_delete_endpoint_v1_incident_memory__incident_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/incident-memory/{incident_id}/raw\n  method: get\n  operationId: incident_memory_raw_endpoint_v1_incident_memory__incident_id__raw_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /install.sh\n  method: get\n  operationId: install_script_redirect_install_sh_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal/notifications/run\n  method:\
  \ post\n  operationId: internal_notifications_run_internal_notifications_run_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal/training-pairs/export\n  method: get\n  operationId: export_training_pairs_internal_training_pairs_export_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/device/code\n  method: post\n  operationId: device_code_endpoint_oauth_device_code_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /oauth/token\n  method: post\n  operationId: token_endpoint_oauth_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/onboard/sources\n  method: get\n  operationId: get_onboard_sources_api_onboard_sources_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/onboard/warm\n  method: post\n  operationId: warm_endpoint_v1_onboard_warm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/org\n  method: get\n  operationId: get_current_org_api_org_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/org\n  method: patch\n  operationId: update_current_org_api_org_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/org/keys\n  method: get\n  operationId: list_current_org_keys_api_org_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/org/keys\n  method: post\n  operationId: create_current_org_key_api_org_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/org/keys/{key_id}\n  method: delete\n  operationId: revoke_current_org_key_api_org_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/org/members\n  method: get\n  operationId: list_current_org_members_api_org_members_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/org/members/{user_id}\n  method: delete\n  operationId: remove_current_org_member_api_org_members__user_id__delete\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/org/invites\n  method: get\n  operationId: list_current_org_invites_api_org_invites_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/org/invites\n  method: post\n  operationId: send_current_org_invite_api_org_invites_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/org/invites/{invite_id}\n  method: delete\n  operationId:\
  \ cancel_current_org_invite_api_org_invites__invite_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/org/usage/summary\n  method: get\n  operationId: get_current_org_usage_summary_api_org_usage_summary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/org/usage/timeseries\n  method: get\n  operationId: get_current_org_usage_timeseries_api_org_usage_timeseries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/org/usage/by-dimension\n  method: get\n  operationId: get_current_org_usage_by_dimension_api_org_usage_by_dimension_get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/org/usage/patterns\n  method: get\n  operationId: get_current_org_usage_patterns_api_org_usage_patterns_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/org/incidents/summary\n  method: get\n  operationId: get_current_org_incidents_summary_api_org_incidents_summary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/org/usage/efficiency\n  method: get\n  operationId: get_current_org_usage_efficiency_api_org_usage_efficiency_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/org/usage/new-patterns\n\
  \  method: get\n  operationId: get_current_org_usage_new_patterns_api_org_usage_new_patterns_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orgs\n  method: get\n  operationId: list_my_orgs_api_orgs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orgs\n  method: post\n  operationId: create_org_api_orgs_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orgs/self-serve\n  method: post\n  operationId: self_serve_create_org_api_orgs_self_serve_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orgs/domain-match\n  method: get\n  operationId: get_domain_match_api_orgs_domain_match_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orgs/{slug}\n  method: get\n  operationId: get_org_api_orgs__slug__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orgs/{slug}\n  method: patch\n  operationId: update_org_api_orgs__slug__patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/orgs/{slug}/keys\n  method: get\n  operationId: list_keys_api_orgs__slug__keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orgs/{slug}/keys\n  method: post\n  operationId: create_key_api_orgs__slug__keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orgs/{slug}/keys/{key_id}\n  method: delete\n  operationId: revoke_key_api_orgs__slug__keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required:\
  \ true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/orgs/{slug}/members\n  method: get\n  operationId: list_members_api_orgs__slug__members_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orgs/{slug}/members/{user_id}\n  method: delete\n  operationId: remove_member_api_orgs__slug__members__user_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orgs/{slug}/invites\n  method: get\n  operationId: list_invites_api_orgs__slug__invites_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /api/orgs/{slug}/invites\n  method: post\n  operationId: send_invite_api_orgs__slug__invites_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orgs/{slug}/invites/{invite_id}\n  method: delete\n  operationId: cancel_invite_api_orgs__slug__invites__invite_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orgs/invites/{token}/accept\n  method: post\n  operationId: accept_invite_api_orgs_invites__token__accept_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orgs/{slug}/usage/summary\n  method: get\n  operationId: get_usage_summary_api_orgs__slug__usage_summary_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orgs/{slug}/usage/timeseries\n  method: get\n  operationId: get_usage_timeseries_api_orgs__slug__usage_timeseries_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orgs/by-id/{org_id}\n  method: get\n  operationId: get_org_by_id_route_api_orgs_by_id__org_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/parse\n  method: post\n  operationId: parse_endpoint_v1_parse_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/whoami\n  method: get\n  operationId: whoami_endpoint_v1_whoami_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/codag/agentic-access/codag-agentic-access.yml
summary_line: 87 operations · 46 acting · 3 human-in-the-loop
tags:
- Company
- Developer Tools
- Logging
- Observability
- Log Compression
- AI Agents
- MCP
- LLM Tooling
- Debugging
- Y Combinator
---
