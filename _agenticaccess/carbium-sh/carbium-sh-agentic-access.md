---
acting_count: 30
action_class_counts:
  acting: 30
  connected: 24
api_specs:
- filename: carbium-sh-postman-collection.json
  format: json
  label: Carbium Services JSON-RPC
  slug: carbium-services-json-rpc
  spec_type: Postman
  url: https://artifacts.apis.io/carbium-sh/postman/carbium-sh-postman-collection.json
- filename: carbium-sh-account-api-openapi.yml
  format: yaml
  label: Carbium Account API
  slug: carbium-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-account-api-openapi.yml
- filename: carbium-sh-api-key-api-openapi.yml
  format: yaml
  label: Carbium Api Key API
  slug: carbium-sh-api-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-api-key-api-openapi.yml
- filename: carbium-sh-auth-api-openapi.yml
  format: yaml
  label: Carbium Auth API
  slug: carbium-sh-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-auth-api-openapi.yml
- filename: carbium-sh-balance-api-openapi.yml
  format: yaml
  label: Carbium Balance API
  slug: carbium-sh-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-balance-api-openapi.yml
- filename: carbium-sh-billing-api-openapi.yml
  format: yaml
  label: Carbium Billing API
  slug: carbium-sh-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-billing-api-openapi.yml
- filename: carbium-sh-invoices-api-openapi.yml
  format: yaml
  label: Carbium Invoices API
  slug: carbium-sh-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-invoices-api-openapi.yml
- filename: carbium-sh-keys-api-openapi.yml
  format: yaml
  label: Carbium Keys API
  slug: carbium-sh-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-keys-api-openapi.yml
- filename: carbium-sh-login-api-openapi.yml
  format: yaml
  label: Carbium Login API
  slug: carbium-sh-login-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-login-api-openapi.yml
- filename: carbium-sh-logout-api-openapi.yml
  format: yaml
  label: Carbium Logout API
  slug: carbium-sh-logout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-logout-api-openapi.yml
- filename: carbium-sh-modules-api-openapi.yml
  format: yaml
  label: Carbium Modules API
  slug: carbium-sh-modules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-modules-api-openapi.yml
- filename: carbium-sh-payments-api-openapi.yml
  format: yaml
  label: Carbium Payments API
  slug: carbium-sh-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-payments-api-openapi.yml
- filename: carbium-sh-plans-api-openapi.yml
  format: yaml
  label: Carbium Plans API
  slug: carbium-sh-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-plans-api-openapi.yml
- filename: carbium-sh-signup-api-openapi.yml
  format: yaml
  label: Carbium Signup API
  slug: carbium-sh-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-signup-api-openapi.yml
- filename: carbium-sh-terms-api-openapi.yml
  format: yaml
  label: Carbium Terms API
  slug: carbium-sh-terms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-terms-api-openapi.yml
- filename: carbium-sh-usage-api-openapi.yml
  format: yaml
  label: Carbium Usage API
  slug: carbium-sh-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-usage-api-openapi.yml
- filename: carbium-sh-webhooks-api-openapi.yml
  format: yaml
  label: Carbium Webhooks API
  slug: carbium-sh-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbium-sh/openapi/carbium-sh-webhooks-api-openapi.yml
consequence_counts:
  physical: 2
  read: 24
  safety-critical: 3
  write: 25
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: Carbium Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/account
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/account/api-keys/{id}
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/keys/{id}/revoke
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/crypto-intent
operation_count: 54
overview: 'Carbium exposes 54 API operations that an AI agent could call, of which 30 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read, 25 write, 2 physical, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Carbium
provider_slug: carbium-sh
slug: carbium-sh-agentic-access
source_filename: carbium-sh-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/carbium-sh-account-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 54\n  by_action_class:\n    connected: 24\n    acting: 30\n  by_consequence:\n    read: 24\n    write: 25\n    safety-critical: 3\n    physical: 2\n  human_in_the_loop_required: 3\noperations:\n- path: /v1/keys\n  method: get\n  operationId: get_v1_keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: post\n  operationId: post_v1_keys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/{id}/rotate\n  method: post\n  operationId: post_v1_keys_id_rotate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/{id}/revoke\n  method: post\n  operationId: post_v1_keys_id_revoke\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/keys/{id}\n  method: delete\n  operationId: delete_v1_keys_id\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/{id}/name\n  method: post\n  operationId: post_v1_keys_id_name\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/{id}/scope\n  method: patch\n  operationId: patch_v1_keys_id_scope\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/{id}/caps\n  method: patch\n\
  \  operationId: patch_v1_keys_id_caps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/{id}/allowlist\n  method: patch\n  operationId: patch_v1_keys_id_allowlist\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/{id}/limits\n  method: patch\n  operationId: patch_v1_keys_id_limits\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: get\n  operationId: get_v1_webhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: post_v1_webhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}\n  method: get\n  operationId: get_v1_webhooks_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{id}\n  method: patch\n  operationId: patch_v1_webhooks_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}\n  method: delete\n  operationId: delete_v1_webhooks_id\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}/deliveries\n  method: get\n  operationId: get_v1_webhooks_id_deliveries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{id}/rotate\n  method: post\n  operationId: post_v1_webhooks_id_rotate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n   \
  \ token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}/test\n  method: post\n  operationId: post_v1_webhooks_id_test\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/usage\n  method: get\n  operationId: get_v1_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys/usage\n  method: get\n  operationId: get_v1_keys_usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys/load\n  method: get\n  operationId:\
  \ get_v1_keys_load\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage/hourly\n  method: get\n  operationId: get_v1_usage_hourly\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage/latency\n  method: get\n  operationId: get_v1_usage_latency\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage/quote\n  method: get\n  operationId: get_v1_usage_quote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account\n  method: get\n  operationId: get_v1_account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account\n  method: delete\n  operationId: delete_v1_account\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/balance\n  method: get\n  operationId: get_v1_balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/invoices\n  method: get\n  operationId: get_v1_invoices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payments\n  method: get\n  operationId: get_v1_payments\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/modules\n  method: get\n  operationId: get_v1_modules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/billing/crypto-intent/{id}\n  method: get\n  operationId: get_v1_billing_crypto_intent_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/modules/{module}\n  method: post\n  operationId: post_v1_modules_module\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/modules/{module}\n  method: delete\n  operationId: delete_v1_modules_module\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/crypto-intent\n  method: post\n  operationId: post_v1_billing_crypto_intent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/api-key\n  method: get\n  operationId: get_v1_api_key\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/api-keys/{id}/activity\n  method: get\n  operationId: get_v1_account_api_keys_id_activity\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/api-keys\n  method: post\n  operationId: post_v1_account_api_keys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/api-keys\n  method: get\n  operationId: get_v1_account_api_keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/api-keys/{id}\n  method: delete\n  operationId: delete_v1_account_api_keys_id\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n  \
  \    exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/signup/challenge\n  method: get\n  operationId: get_v1_signup_challenge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/terms\n  method: get\n  operationId: get_v1_terms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/plans\n  method: get\n  operationId: get_v1_plans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/auth/wallet\n  method: post\n  operationId: post_v1_auth_wallet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/login/pin\n  method: post\n  operationId: post_v1_login_pin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/login/pin/verify\n  method: post\n  operationId: post_v1_login_pin_verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/logout\n  method: post\n  operationId: post_v1_logout\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/link-wallet\n  method: post\n  operationId: post_v1_account_link_wallet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys/{id}/secret\n  method: post\n  operationId: post_v1_keys_id_secret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/checkout\n  method: post\n  operationId:\
  \ post_v1_billing_checkout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/portal\n  method: post\n  operationId: post_v1_billing_portal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/renewal\n  method: post\n  operationId: post_v1_billing_renewal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/renewal\n  method: delete\n  operationId: delete_v1_billing_renewal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account/deletion\n  method: get\n  operationId: get_v1_account_deletion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payments/{id}/document\n  method: get\n  operationId: get_v1_payments_id_document\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/carbium-sh/agentic-access/carbium-sh-agentic-access.yml
summary_line: 54 operations · 30 acting · 3 human-in-the-loop
tags:
- Blockchain
- Solana
- JSON-RPC
- Web3
- Cryptocurrency
- WebSocket
- gRPC
- Webhook
- Developer Tools
- Infrastructure
---
