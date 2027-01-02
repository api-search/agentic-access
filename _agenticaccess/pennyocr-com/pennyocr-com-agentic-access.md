---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 16
api_specs:
- filename: pennyocr-com-admin-api-openapi.yml
  format: yaml
  label: PennyOCR Admin API
  slug: pennyocr-com-admin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-admin-api-openapi.yml
- filename: pennyocr-com-auth-api-openapi.yml
  format: yaml
  label: PennyOCR Auth API
  slug: pennyocr-com-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-auth-api-openapi.yml
- filename: pennyocr-com-balance-api-openapi.yml
  format: yaml
  label: PennyOCR Balance API
  slug: pennyocr-com-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-balance-api-openapi.yml
- filename: pennyocr-com-billing-api-openapi.yml
  format: yaml
  label: PennyOCR Billing API
  slug: pennyocr-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-billing-api-openapi.yml
- filename: pennyocr-com-dashboard-api-openapi.yml
  format: yaml
  label: PennyOCR Dashboard API
  slug: pennyocr-com-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-dashboard-api-openapi.yml
- filename: pennyocr-com-demo-api-openapi.yml
  format: yaml
  label: PennyOCR Demo API
  slug: pennyocr-com-demo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-demo-api-openapi.yml
- filename: pennyocr-com-estimate-api-openapi.yml
  format: yaml
  label: PennyOCR Estimate API
  slug: pennyocr-com-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-estimate-api-openapi.yml
- filename: pennyocr-com-health-api-openapi.yml
  format: yaml
  label: PennyOCR Health API
  slug: pennyocr-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-health-api-openapi.yml
- filename: pennyocr-com-models-api-openapi.yml
  format: yaml
  label: PennyOCR Models API
  slug: pennyocr-com-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-models-api-openapi.yml
- filename: pennyocr-com-ocr-api-openapi.yml
  format: yaml
  label: PennyOCR Ocr API
  slug: pennyocr-com-ocr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-ocr-api-openapi.yml
- filename: pennyocr-com-webhooks-api-openapi.yml
  format: yaml
  label: PennyOCR Webhooks API
  slug: pennyocr-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-webhooks-api-openapi.yml
- filename: pennyocr-com-chat-completions-api-openapi.yml
  format: yaml
  label: PennyOCR Chat Completions API
  slug: pennyocr-com-chat-completions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-chat-completions-api-openapi.yml
- filename: pennyocr-com-open-router-api-openapi.yml
  format: yaml
  label: PennyOCR Open Router API
  slug: pennyocr-com-open-router-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pennyocr-com/openapi/pennyocr-com-open-router-api-openapi.yml
consequence_counts:
  physical: 3
  read: 16
  safety-critical: 1
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: PennyOCR Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /dashboard/keys/{key_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /dashboard/billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /dashboard/billing/confirm
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/checkout
operation_count: 35
overview: 'PennyOCR exposes 35 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 16 read, 15 write, 3 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PennyOCR
provider_slug: pennyocr-com
slug: pennyocr-com-agentic-access
source_filename: pennyocr-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-20'\nmethod: generated\nsource: openapi/pennyocr-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    acting: 19\n    connected: 16\n  by_consequence:\n    write: 15\n    read: 16\n    safety-critical: 1\n    physical: 3\n  human_in_the_loop_required: 1\noperations:\n- path: /auth/request-code\n  method: post\n  operationId: request_code_auth_request_code_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/verify\n  method: post\n  operationId:\
  \ verify_auth_verify_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/me\n  method: get\n  operationId: me_dashboard_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/keys\n  method: get\n  operationId: list_keys_dashboard_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/keys\n  method: post\n  operationId: create_key_dashboard_keys_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/keys/{key_id}\n  method: delete\n  operationId: revoke_key_dashboard_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /dashboard/ocr\n  method: post\n  operationId: playground_ocr_dashboard_ocr_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/jobs\n  method: get\n  operationId: list_jobs_dashboard_jobs_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/jobs/{job_id}\n  method: get\n  operationId: get_job_dashboard_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/jobs/{job_id}\n  method: delete\n  operationId: delete_job_dashboard_jobs__job_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/jobs/{job_id}/rating\n  method: post\n  operationId: rate_job_dashboard_jobs__job_id__rating_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/settings\n  method: post\n  operationId: update_settings_dashboard_settings_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/usage\n  method: get\n  operationId: usage_dashboard_usage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/usage/daily\n  method: get\n  operationId: usage_daily_dashboard_usage_daily_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/balance\n  method: get\n  operationId: balance_v1_balance_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/overview\n  method: get\n  operationId: overview_admin_overview_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/accounts\n  method: get\n  operationId: accounts_admin_accounts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/daily\n  method: get\n  operationId: daily_admin_daily_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /demo/ocr\n  method: post\n  operationId: demo_ocr_demo_ocr_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health/deep\n  method: get\n  operationId: deep_health_health_deep_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openrouter/v1/models\n  method: get\n  operationId: models_openrouter_v1_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openrouter/v1/chat/completions\n  method: post\n  operationId: chat_completions_openrouter_v1_chat_completions_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/billing/checkout\n  method: post\n  operationId: create_checkout_dashboard_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/checkout\n  method: post\n  operationId: create_checkout_by_key_v1_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /dashboard/billing/setup-card\n  method: post\n  operationId: setup_card_dashboard_billing_setup_card_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/billing/packs\n  method: get\n  operationId: list_packs_dashboard_billing_packs_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /dashboard/billing/auto-reload\n  method: post\n  operationId: set_auto_reload_dashboard_billing_auto_reload_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /dashboard/billing/confirm\n  method: post\n  operationId: confirm_checkout_dashboard_billing_confirm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/stripe\n  method: post\n  operationId: stripe_webhook_webhooks_stripe_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chat/completions\n  method: post\n  operationId: chat_completions_v1_chat_completions_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/models\n  method: get\n  operationId: list_models_v1_models_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/estimate\n  method: post\n  operationId: estimate_v1_estimate_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ocr/url\n  method: post\n  operationId: ocr_url_v1_ocr_url_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ocr\n  method: post\n  operationId: ocr_v1_ocr_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/pennyocr-com/agentic-access/pennyocr-com-agentic-access.yml
summary_line: 35 operations · 19 acting · 1 human-in-the-loop
tags:
- OCR
- Software-as-a-Service
- Document Processing
- Artificial Intelligence
---
