---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 15
api_specs:
- filename: keyflint-dev-billing-api-openapi.yml
  format: yaml
  label: KeyFlint Billing API
  slug: keyflint-dev-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyflint-dev/openapi/keyflint-dev-billing-api-openapi.yml
- filename: keyflint-dev-health-api-openapi.yml
  format: yaml
  label: KeyFlint Health API
  slug: keyflint-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyflint-dev/openapi/keyflint-dev-health-api-openapi.yml
- filename: keyflint-dev-licenses-api-openapi.yml
  format: yaml
  label: KeyFlint Licenses API
  slug: keyflint-dev-licenses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyflint-dev/openapi/keyflint-dev-licenses-api-openapi.yml
- filename: keyflint-dev-quota-api-openapi.yml
  format: yaml
  label: KeyFlint Quota API
  slug: keyflint-dev-quota-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyflint-dev/openapi/keyflint-dev-quota-api-openapi.yml
- filename: keyflint-dev-telemetry-api-openapi.yml
  format: yaml
  label: KeyFlint Telemetry API
  slug: keyflint-dev-telemetry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyflint-dev/openapi/keyflint-dev-telemetry-api-openapi.yml
- filename: keyflint-dev-webhooks-api-openapi.yml
  format: yaml
  label: KeyFlint Webhooks API
  slug: keyflint-dev-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keyflint-dev/openapi/keyflint-dev-webhooks-api-openapi.yml
consequence_counts:
  physical: 3
  read: 15
  safety-critical: 1
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: KeyFlint Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/v1/licenses/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/billing/topup
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/quota/refund
operation_count: 34
overview: 'KeyFlint exposes 34 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 15 write, 3 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: KeyFlint
provider_slug: keyflint-dev
slug: keyflint-dev-agentic-access
source_filename: keyflint-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/keyflint-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    connected: 15\n    acting: 19\n  by_consequence:\n    read: 15\n    write: 15\n    safety-critical: 1\n    physical: 3\n  human_in_the_loop_required: 1\noperations:\n- path: /healthz\n  method: get\n  operationId: healthz_healthz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /readyz\n  method: get\n  operationId: readyz_readyz_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/health\n  method: get\n  operationId: api_health_api_v1_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/licenses/public-key\n  method: get\n  operationId: get_public_key_api_v1_licenses_public_key_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/licenses/issue\n  method: post\n  operationId: issue_license_api_v1_licenses_issue_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/licenses/by-customer\n  method: get\n  operationId: list_customer_licenses_api_v1_licenses_by_customer_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/licenses/verify\n  method: post\n  operationId: verify_license_api_v1_licenses_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/licenses/activate\n  method: post\n  operationId: activate_license_api_v1_licenses_activate_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/licenses/nodes\n  method: post\n  operationId: list_license_nodes_api_v1_licenses_nodes_post\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/licenses/nodes/release\n  method: post\n  operationId: release_license_node_api_v1_licenses_nodes_release_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/licenses/revoke\n  method: post\n  operationId: revoke_license_api_v1_licenses_revoke_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/v1/licenses/admin-pulse\n\
  \  method: get\n  operationId: get_admin_pulse_api_v1_licenses_admin_pulse_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/licenses/admin-daily-digest\n  method: post\n  operationId: trigger_admin_daily_digest_api_v1_licenses_admin_daily_digest_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/quota/deduct\n  method: post\n  operationId: deduct_quota_api_v1_quota_deduct_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/v1/quota/refund\n  method: post\n  operationId: refund_quota_api_v1_quota_refund_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/quota/replenish\n  method: post\n  operationId: replenish_quota_api_v1_quota_replenish_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/quota/balance\n  method: get\n  operationId: get_quota_balance_api_v1_quota_balance_get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/webhooks/stripe\n  method: post\n  operationId: stripe_webhook_api_v1_webhooks_stripe_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/webhooks/lemonsqueezy\n  method: post\n  operationId: lemonsqueezy_webhook_api_v1_webhooks_lemonsqueezy_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/billing/checkout\n  method: post\n  operationId: create_checkout_api_v1_billing_checkout_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/billing/checkout/{session_id}\n  method: get\n  operationId: get_mock_checkout_session_api_v1_billing_checkout__session_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/billing/checkout/{session_id}/license\n  method: get\n  operationId: reveal_checkout_license_api_v1_billing_checkout__session_id__license_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/billing/portal\n  method: post\n  operationId: create_portal_api_v1_billing_portal_post\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/billing/portal/{session_id}\n  method: get\n  operationId: get_mock_portal_session_api_v1_billing_portal__session_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/billing/simulate-webhook\n  method: post\n  operationId: simulate_webhook_api_v1_billing_simulate_webhook_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/billing/status\n\
  \  method: get\n  operationId: get_billing_status_api_v1_billing_status_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/billing/portal/lookup\n  method: post\n  operationId: lookup_customer_portal_api_v1_billing_portal_lookup_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/billing/topup\n  method: post\n  operationId: create_topup_checkout_api_v1_billing_topup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/billing/topup/{session_id}\n  method: get\n\
  \  operationId: get_topup_status_api_v1_billing_topup__session_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/billing/trial\n  method: post\n  operationId: request_trial_license_api_v1_billing_trial_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/billing/portal/redeem\n  method: post\n  operationId: redeem_customer_portal_link_api_v1_billing_portal_redeem_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v1/billing/resend-license-email\n  method: post\n  operationId: resend_license_email_api_v1_billing_resend_license_email_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/billing/retry-failed-license-emails\n  method: post\n  operationId: retry_failed_license_emails_api_v1_billing_retry_failed_license_emails_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/telemetry/events\n  method: get\n  operationId: list_events_api_v1_telemetry_events_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/keyflint-dev/agentic-access/keyflint-dev-agentic-access.yml
summary_line: 34 operations · 19 acting · 1 human-in-the-loop
tags:
- Fintech
- Licensing
- Security
- MCP
- Open Source
---
