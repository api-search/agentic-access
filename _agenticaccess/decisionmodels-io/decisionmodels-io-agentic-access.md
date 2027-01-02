---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 22
api_specs:
- filename: decisionmodels-io-account-api-openapi.yml
  format: yaml
  label: Decision Models Account API
  slug: decisionmodels-io-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-account-api-openapi.yml
- filename: decisionmodels-io-api-keys-api-openapi.yml
  format: yaml
  label: Decision Models Api Keys API
  slug: decisionmodels-io-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-api-keys-api-openapi.yml
- filename: decisionmodels-io-auth-api-openapi.yml
  format: yaml
  label: Decision Models Auth API
  slug: decisionmodels-io-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-auth-api-openapi.yml
- filename: decisionmodels-io-balance-api-openapi.yml
  format: yaml
  label: Decision Models Balance API
  slug: decisionmodels-io-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-balance-api-openapi.yml
- filename: decisionmodels-io-billing-api-openapi.yml
  format: yaml
  label: Decision Models Billing API
  slug: decisionmodels-io-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-billing-api-openapi.yml
- filename: decisionmodels-io-dashboard-api-openapi.yml
  format: yaml
  label: Decision Models Dashboard API
  slug: decisionmodels-io-dashboard-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-dashboard-api-openapi.yml
- filename: decisionmodels-io-decisions-api-openapi.yml
  format: yaml
  label: Decision Models Decisions API
  slug: decisionmodels-io-decisions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-decisions-api-openapi.yml
- filename: decisionmodels-io-dpa-api-openapi.yml
  format: yaml
  label: Decision Models Dpa API
  slug: decisionmodels-io-dpa-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-dpa-api-openapi.yml
- filename: decisionmodels-io-hosting-api-openapi.yml
  format: yaml
  label: Decision Models Hosting API
  slug: decisionmodels-io-hosting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-hosting-api-openapi.yml
- filename: decisionmodels-io-legal-api-openapi.yml
  format: yaml
  label: Decision Models Legal API
  slug: decisionmodels-io-legal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-legal-api-openapi.yml
- filename: decisionmodels-io-models-api-openapi.yml
  format: yaml
  label: Decision Models Models API
  slug: decisionmodels-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-models-api-openapi.yml
- filename: decisionmodels-io-multimodal-api-openapi.yml
  format: yaml
  label: Decision Models Multimodal API
  slug: decisionmodels-io-multimodal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-multimodal-api-openapi.yml
- filename: decisionmodels-io-network-api-openapi.yml
  format: yaml
  label: Decision Models Network API
  slug: decisionmodels-io-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-network-api-openapi.yml
- filename: decisionmodels-io-promo-api-openapi.yml
  format: yaml
  label: Decision Models Promo API
  slug: decisionmodels-io-promo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-promo-api-openapi.yml
- filename: decisionmodels-io-session-api-openapi.yml
  format: yaml
  label: Decision Models Session API
  slug: decisionmodels-io-session-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-session-api-openapi.yml
- filename: decisionmodels-io-systemone-api-openapi.yml
  format: yaml
  label: Decision Models Systemone API
  slug: decisionmodels-io-systemone-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-systemone-api-openapi.yml
- filename: decisionmodels-io-usage-api-openapi.yml
  format: yaml
  label: Decision Models Usage API
  slug: decisionmodels-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/decisionmodels-io/openapi/decisionmodels-io-usage-api-openapi.yml
consequence_counts:
  physical: 4
  read: 22
  safety-critical: 1
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Decision Models Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/api-keys/{key_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/auth/arrival-withdraw
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/refunds
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/withdraw
operation_count: 46
overview: 'Decision Models exposes 46 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read, 19 write, 4 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Decision Models
provider_slug: decisionmodels-io
slug: decisionmodels-io-agentic-access
source_filename: decisionmodels-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/decisionmodels-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 46\n  by_action_class:\n    connected: 22\n    acting: 24\n  by_consequence:\n    read: 22\n    write: 19\n    physical: 4\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/network/status\n  method: get\n  operationId: network_status_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/models\n  method: get\n  operationId: list_models_v1\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /models\n  method: get\n  operationId: list_models_legacy_compat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/invite\n  method: post\n  operationId: redeem_account_invite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/arrival-consent\n  method: post\n  operationId: consent_v1_auth_arrival_consent_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/arrival-withdraw\n\
  \  method: post\n  operationId: withdraw_v1_auth_arrival_withdraw_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/{provider}\n  method: get\n  operationId: begin_oauth_sign_in\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/{provider}/callback\n  method: get\n  operationId: complete_oauth_sign_in\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/magic-link\n  method: post\n  operationId: request_magic_link\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/magic-link/consume\n  method: post\n  operationId: consume_magic_link\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/session/handoff/start\n  method: get\n  operationId: start_dashboard_session_handoff\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/session/handoff/consume\n  method: post\n  operationId: consume_dashboard_session_handoff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n \
  \   subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/hosting/sso\n  method: get\n  operationId: hosting_sso_start\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/session\n  method: get\n  operationId: get_dashboard_session\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/session/rebrand-notice/dismiss\n  method: post\n  operationId: dismiss_rebrand_notice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/session/csrf\n  method: get\n  operationId: get_session_csrf_token\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/session/logout\n  method: post\n  operationId: logout_session\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/session/logout-all\n  method: post\n  operationId: logout_all_sessions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/legal/status\n  method: get\n\
  \  operationId: get_legal_acceptance_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/legal/accept\n  method: post\n  operationId: accept_terms_and_dpa\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/dpa/status\n  method: get\n  operationId: get_dpa_acceptance_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/dpa/accept\n  method: post\n  operationId: accept_dpa\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api-keys\n  method: get\n  operationId: list_api_keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/api-keys\n  method: post\n  operationId: create_api_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api-keys/{key_id}/spend-cap\n  method: patch\n  operationId: set_api_key_spend_cap\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/api-keys/{key_id}\n  method: patch\n  operationId: update_api_key_processing\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api-keys/{key_id}\n  method: delete\n  operationId: revoke_api_key\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/account/retention\n  method: get\n  operationId: get_account_retention\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /v1/account/retention\n  method: put\n  operationId: update_account_retention\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/model-fallback\n  method: get\n  operationId: get_account_model_fallback\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/model-fallback\n  method: put\n  operationId: update_account_model_fallback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/balance\n  method: get\n  operationId: get_account_balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: get_account_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/promo/status\n  method: get\n  operationId: get_promo_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/promo\n  method: get\n  operationId: get_account_promo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/systemone\n  method: post\n  operationId: systemone_v1_systemone_post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/playground/systemone\n  method: post\n  operationId: playground_systemone_v1_playground_systemone_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/multimodal\n  method: post\n  operationId: create_multimodal_decision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/decisions\n  method: post\n  operationId: create_decision\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/checkout\n  method: post\n  operationId: create_billing_checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/invoices\n  method: get\n  operationId: list_billing_invoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/invoices/{checkout_id}\n\
  \  method: get\n  operationId: get_billing_invoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/invoices/{checkout_id}/document\n  method: get\n  operationId: get_billing_invoice_document\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/refunds\n  method: post\n  operationId: create_billing_refund\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/tax-id/validate\n  method: post\n  operationId: validate_billing_tax_id\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/withdraw\n  method: post\n  operationId: withdraw_billing_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/decisionmodels-io/agentic-access/decisionmodels-io-agentic-access.yml
summary_line: 46 operations · 24 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Classification
- Content Moderation
- Decision Models
- Machine Learning
- Ticket Routing
- EU-hosted
---
