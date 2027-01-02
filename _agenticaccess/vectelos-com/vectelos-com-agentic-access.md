---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 8
api_specs:
- filename: vectelos-com-account-api-openapi.yml
  format: yaml
  label: Vectelos Account API
  slug: vectelos-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectelos-com/openapi/vectelos-com-account-api-openapi.yml
- filename: vectelos-com-accuracy-feedback-api-openapi.yml
  format: yaml
  label: Vectelos Accuracy Feedback API
  slug: vectelos-com-accuracy-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectelos-com/openapi/vectelos-com-accuracy-feedback-api-openapi.yml
- filename: vectelos-com-async-job-status-results-api-openapi.yml
  format: yaml
  label: Vectelos Async Job Status & Results API
  slug: vectelos-com-async-job-status-results-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectelos-com/openapi/vectelos-com-async-job-status-results-api-openapi.yml
- filename: vectelos-com-authentication-api-keys-api-openapi.yml
  format: yaml
  label: Vectelos Authentication & API Keys API
  slug: vectelos-com-authentication-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectelos-com/openapi/vectelos-com-authentication-api-keys-api-openapi.yml
- filename: vectelos-com-billing-subscriptions-api-openapi.yml
  format: yaml
  label: Vectelos Billing & Subscriptions API
  slug: vectelos-com-billing-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectelos-com/openapi/vectelos-com-billing-subscriptions-api-openapi.yml
- filename: vectelos-com-document-tariff-analysis-auditing-api-openapi.yml
  format: yaml
  label: Vectelos Document Tariff Analysis & Auditing API
  slug: vectelos-com-document-tariff-analysis-auditing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectelos-com/openapi/vectelos-com-document-tariff-analysis-auditing-api-openapi.yml
- filename: vectelos-com-health-api-openapi.yml
  format: yaml
  label: Vectelos Health API
  slug: vectelos-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectelos-com/openapi/vectelos-com-health-api-openapi.yml
- filename: vectelos-com-root-api-openapi.yml
  format: yaml
  label: Vectelos Root API
  slug: vectelos-com-root-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vectelos-com/openapi/vectelos-com-root-api-openapi.yml
consequence_counts:
  physical: 2
  read: 8
  safety-critical: 2
  write: 15
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Vectelos Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/auth/keys/{key_id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/auth/password/reset
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/documents/audit
operation_count: 27
overview: 'Vectelos exposes 27 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 15 write, 2 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vectelos
provider_slug: vectelos-com
slug: vectelos-com-agentic-access
source_filename: vectelos-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/vectelos-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    acting: 19\n    connected: 8\n  by_consequence:\n    write: 15\n    safety-critical: 2\n    read: 8\n    physical: 2\n  human_in_the_loop_required: 2\noperations:\n- path: /v1/auth/register\n  method: post\n  operationId: register_user_v1_auth_register_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/login\n  method: post\n  operationId:\
  \ login_user_v1_auth_login_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/verify/request\n  method: post\n  operationId: request_email_verification_v1_auth_verify_request_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/verify/confirm\n  method: post\n  operationId: confirm_email_verification_v1_auth_verify_confirm_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/password/forgot\n  method: post\n  operationId: forgot_password_v1_auth_password_forgot_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/password/reset\n  method: post\n  operationId: reset_password_v1_auth_password_reset_post\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/auth/keys\n  method: post\n  operationId: generate_new_api_key_v1_auth_keys_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/keys\n  method: get\n  operationId: list_api_keys_v1_auth_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/me\n  method: get\n  operationId: get_current_profile_v1_auth_me_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/keys/{key_id}\n  method: delete\n  operationId: revoke_key_v1_auth_keys__key_id__delete\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n\
  \      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/auth/logout\n  method: post\n  operationId: sign_out_v1_auth_logout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/webhook-secret\n  method: post\n  operationId: rotate_tenant_webhook_secret_v1_auth_webhook_secret_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/upgrade\n  method: post\n  operationId: change_plan_v1_auth_upgrade_post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/documents/analyze\n  method: post\n  operationId: analyze_document_v1_documents_analyze_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/documents/audit\n  method: post\n  operationId: audit_quote_vs_invoice_v1_documents_audit_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{job_id}\n  method: get\n  operationId: get_job_status_v1_jobs__job_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{job_id}/pdf\n  method: get\n  operationId: download_job_compliance_pdf_v1_jobs__job_id__pdf_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{job_id}/corrections\n  method: post\n  operationId: correct_a_line_v1_jobs__job_id__corrections_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/plans\n\
  \  method: get\n  operationId: list_plans_v1_billing_plans_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/checkout\n  method: post\n  operationId: start_checkout_v1_billing_checkout_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/portal\n  method: post\n  operationId: open_billing_portal_v1_billing_portal_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/billing/subscription\n  method: get\n  operationId: subscription_status_v1_billing_subscription_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/waitlist\n  method: post\n  operationId: join_waitlist_v1_billing_waitlist_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/feedback\n  method: post\n  operationId: submit_line_feedback_v1_feedback_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/account/sku-memory\n  method: delete\n  operationId: forget_my_skus_v1_account_sku_memory_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health_check_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: root__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/vectelos-com/agentic-access/vectelos-com-agentic-access.yml
summary_line: 27 operations · 19 acting · 2 human-in-the-loop
tags:
- Customs
- Tariffs
- Trade Compliance
- Import
---
