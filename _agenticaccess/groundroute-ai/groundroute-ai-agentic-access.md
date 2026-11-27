---
acting_count: 31
action_class_counts:
  acting: 31
  connected: 39
api_specs:
- filename: groundroute-ai-admin-api-openapi.yml
  format: yaml
  label: GroundRoute AI Admin API
  slug: groundroute-ai-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundroute-ai/openapi/groundroute-ai-admin-api-openapi.yml
- filename: groundroute-ai-analytics-api-openapi.yml
  format: yaml
  label: GroundRoute AI Analytics API
  slug: groundroute-ai-analytics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundroute-ai/openapi/groundroute-ai-analytics-api-openapi.yml
- filename: groundroute-ai-billing-api-openapi.yml
  format: yaml
  label: GroundRoute AI Billing API
  slug: groundroute-ai-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundroute-ai/openapi/groundroute-ai-billing-api-openapi.yml
- filename: groundroute-ai-cards-api-openapi.yml
  format: yaml
  label: GroundRoute AI Cards API
  slug: groundroute-ai-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundroute-ai/openapi/groundroute-ai-cards-api-openapi.yml
- filename: groundroute-ai-console-api-openapi.yml
  format: yaml
  label: GroundRoute AI Console API
  slug: groundroute-ai-console-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundroute-ai/openapi/groundroute-ai-console-api-openapi.yml
- filename: groundroute-ai-console-auth-api-openapi.yml
  format: yaml
  label: GroundRoute AI Console Auth API
  slug: groundroute-ai-console-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundroute-ai/openapi/groundroute-ai-console-auth-api-openapi.yml
- filename: groundroute-ai-console-billing-api-openapi.yml
  format: yaml
  label: GroundRoute AI Console Billing API
  slug: groundroute-ai-console-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundroute-ai/openapi/groundroute-ai-console-billing-api-openapi.yml
- filename: groundroute-ai-console-byok-api-openapi.yml
  format: yaml
  label: GroundRoute AI Console Byok API
  slug: groundroute-ai-console-byok-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundroute-ai/openapi/groundroute-ai-console-byok-api-openapi.yml
- filename: groundroute-ai-console-keys-api-openapi.yml
  format: yaml
  label: GroundRoute AI Console Keys API
  slug: groundroute-ai-console-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundroute-ai/openapi/groundroute-ai-console-keys-api-openapi.yml
- filename: groundroute-ai-funnel-api-openapi.yml
  format: yaml
  label: GroundRoute AI Funnel API
  slug: groundroute-ai-funnel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundroute-ai/openapi/groundroute-ai-funnel-api-openapi.yml
- filename: groundroute-ai-healthz-api-openapi.yml
  format: yaml
  label: GroundRoute AI Healthz API
  slug: groundroute-ai-healthz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundroute-ai/openapi/groundroute-ai-healthz-api-openapi.yml
- filename: groundroute-ai-metrics-api-openapi.yml
  format: yaml
  label: GroundRoute AI Metrics API
  slug: groundroute-ai-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundroute-ai/openapi/groundroute-ai-metrics-api-openapi.yml
- filename: groundroute-ai-playground-api-openapi.yml
  format: yaml
  label: GroundRoute AI Playground API
  slug: groundroute-ai-playground-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundroute-ai/openapi/groundroute-ai-playground-api-openapi.yml
- filename: groundroute-ai-readyz-api-openapi.yml
  format: yaml
  label: GroundRoute AI Readyz API
  slug: groundroute-ai-readyz-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundroute-ai/openapi/groundroute-ai-readyz-api-openapi.yml
- filename: groundroute-ai-referral-api-openapi.yml
  format: yaml
  label: GroundRoute AI Referral API
  slug: groundroute-ai-referral-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundroute-ai/openapi/groundroute-ai-referral-api-openapi.yml
- filename: groundroute-ai-search-api-openapi.yml
  format: yaml
  label: GroundRoute AI Search API
  slug: groundroute-ai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundroute-ai/openapi/groundroute-ai-search-api-openapi.yml
- filename: groundroute-ai-signup-offer-api-openapi.yml
  format: yaml
  label: GroundRoute AI Signup Offer API
  slug: groundroute-ai-signup-offer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundroute-ai/openapi/groundroute-ai-signup-offer-api-openapi.yml
- filename: groundroute-ai-usage-api-openapi.yml
  format: yaml
  label: GroundRoute AI Usage API
  slug: groundroute-ai-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundroute-ai/openapi/groundroute-ai-usage-api-openapi.yml
- filename: groundroute-ai-well-known-api-openapi.yml
  format: yaml
  label: GroundRoute AI .well Known API
  slug: groundroute-ai-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/groundroute-ai/openapi/groundroute-ai-well-known-api-openapi.yml
consequence_counts:
  physical: 3
  read: 39
  safety-critical: 3
  write: 25
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: GroundRoute AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /console/keys/{key_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /console/password-reset/confirm
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /console/password-reset/request
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /console/billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /console/billing/checkout/confirm
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /console/billing/refresh
operation_count: 70
overview: 'GroundRoute AI exposes 70 API operations that an AI agent could call, of which 31 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 39 read, 25 write, 3 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: GroundRoute AI
provider_slug: groundroute-ai
slug: groundroute-ai-agentic-access
source_filename: groundroute-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/groundroute-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 70\n  by_action_class:\n    connected: 39\n    acting: 31\n  by_consequence:\n    read: 39\n    write: 25\n    safety-critical: 3\n    physical: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /.well-known/mcp/server-card.json\n  method: get\n  operationId: mcp_server_card__well_known_mcp_server_card_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /metrics\n  method: get\n  operationId: metrics_metrics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: post\n  operationId: search_v1_search_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: usage_stub_v1_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/playground/run\n  method: post\n  operationId: playground_run_v1_playground_run_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search/compat\n  method: post\n  operationId: search_compat_v1_search_compat_post\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/overview\n  method: get\n  operationId: overview_v1_console_overview_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/metrics\n  method: get\n  operationId: metrics_v1_console_metrics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/spend\n  method: get\n  operationId: spend_v1_console_spend_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/audit\n  method: get\n  operationId: audit_v1_console_audit_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/cache\n  method: get\n  operationId: cache_v1_console_cache_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/routing\n  method: get\n  operationId: routing_v1_console_routing_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/settings\n  method: get\n  operationId: get_settings_endpoint_v1_console_settings_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/settings\n  method: put\n  operationId: put_settings_endpoint_v1_console_settings_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/console/preferences\n  method: get\n  operationId: get_preferences_endpoint_v1_console_preferences_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/preferences\n  method: put\n  operationId: put_preferences_endpoint_v1_console_preferences_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/console/plan\n  method: get\n  operationId: get_plan_endpoint_v1_console_plan_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/plan/request-change\n  method: post\n  operationId: request_plan_change_v1_console_plan_request_change_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/console/profile\n  method: get\n  operationId: get_profile_endpoint_v1_console_profile_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/profile\n  method: put\n  operationId: put_profile_endpoint_v1_console_profile_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/console/onboarding-complete\n  method: post\n  operationId: onboarding_complete_v1_console_onboarding_complete_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/analytics/usage\n  method: get\n  operationId: usage_summary_v1_analytics_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analytics/usage/daily\n  method: get\n  operationId: usage_daily_v1_analytics_usage_daily_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/analytics/metering\n\
  \  method: get\n  operationId: metering_snapshot_v1_analytics_metering_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /console/signup\n  method: post\n  operationId: signup_route_console_signup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /console/login\n  method: post\n  operationId: login_route_console_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /console/logout\n  method: post\n  operationId:\
  \ logout_route_console_logout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /console/me\n  method: get\n  operationId: me_route_console_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /console/verify-email\n  method: post\n  operationId: verify_email_route_console_verify_email_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /console/verify-email/resend\n  method: post\n  operationId: verify_email_resend_route_console_verify_email_resend_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /console/password-reset/request\n  method: post\n  operationId: password_reset_request_route_console_password_reset_request_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /console/password-reset/confirm\n  method: post\n  operationId: password_reset_confirm_route_console_password_reset_confirm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/signup-offer\n  method: get\n  operationId: signup_offer_route_v1_signup_offer_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /console/keys\n  method: get\n  operationId: list_keys_console_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /console/keys\n  method: post\n  operationId: create_key_console_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /console/keys/{key_id}/rotate\n  method: post\n  operationId: rotate_key_console_keys__key_id__rotate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /console/keys/{key_id}\n  method: delete\n  operationId: revoke_key_console_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /console/provider-keys\n  method: get\n  operationId: list_keys_console_provider_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /console/provider-keys\n  method: post\n  operationId: add_key_console_provider_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /console/provider-keys/catalog\n  method: get\n  operationId: provider_catalog_console_provider_keys_catalog_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /console/provider-keys/{key_id}\n  method: delete\n  operationId: delete_key_console_provider_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /billing/webhook\n  method: post\n  operationId: stripe_webhook_billing_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /console/billing/checkout\n  method: post\n  operationId: buy_credits_console_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /console/billing/topup\n  method: post\n  operationId: topup_saved_card_console_billing_topup_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /console/billing/auto-top-up\n  method: put\n  operationId: set_auto_topup_console_billing_auto_top_up_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /console/billing/auto-topup\n  method: put\n  operationId: set_auto_topup_console_billing_auto_topup_put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /console/billing/status\n  method: get\n  operationId: billing_status_console_billing_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /console/billing/setup-intent\n  method: post\n  operationId: create_setup_intent_console_billing_setup_intent_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /console/billing/refresh\n  method: post\n  operationId: refresh_payment_method_console_billing_refresh_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n\
  \      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /console/billing/checkout/confirm\n  method: post\n  operationId: confirm_checkout_console_billing_checkout_confirm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/console/referral\n  method: get\n  operationId: get_referral_v1_console_referral_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/console/card\n  method: post\n  operationId: create_card_v1_console_card_post\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/console/card/{token}\n  method: get\n  operationId: get_public_card_v1_console_card__token__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/funnel\n  method: post\n  operationId: ingest_funnel_v1_funnel_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/login\n  method: post\n  operationId: login_admin_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/logout\n  method: post\n  operationId: logout_admin_logout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/me\n  method: get\n  operationId: me_admin_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/fleet\n  method: get\n  operationId: fleet_admin_fleet_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/economics\n\
  \  method: get\n  operationId: economics_view_admin_economics_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/tenants\n  method: get\n  operationId: tenants_admin_tenants_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/tenants/{tenant_id}\n  method: get\n  operationId: tenant_drilldown_admin_tenants__tenant_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/searches/daily\n  method: get\n  operationId: searches_daily_view_admin_searches_daily_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/funnel\n  method: get\n  operationId:\
  \ funnel_view_admin_funnel_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/tenants/{tenant_id}/delete-account\n  method: post\n  operationId: delete_account_admin_tenants__tenant_id__delete_account_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/engines\n  method: get\n  operationId: engines_view_admin_engines_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/cache\n  method: get\n  operationId: cache_view_admin_cache_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/health\n  method: get\n  operationId: health_view_admin_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/audit\n  method: get\n  operationId: audit_log_view_admin_audit_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /readyz\n  method: get\n  operationId: readyz_readyz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/groundroute-ai/agentic-access/groundroute-ai-agentic-access.yml
summary_line: 70 operations · 31 acting · 3 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Search
- Routing
- Cost-Saving
- Analytics
---
