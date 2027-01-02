---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 29
api_specs:
- filename: infinia-accounts-api-openapi.yml
  format: yaml
  label: Accounts API
  slug: accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-accounts-api-openapi.yml
- filename: infinia-account-owners-api-openapi.yml
  format: yaml
  label: Infinia Account Owners API
  slug: infinia-account-owners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-account-owners-api-openapi.yml
- filename: infinia-audits-api-openapi.yml
  format: yaml
  label: Infinia Audits API
  slug: infinia-audits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-audits-api-openapi.yml
- filename: infinia-bank-account-validation-api-openapi.yml
  format: yaml
  label: Infinia Bank Account Validation API
  slug: infinia-bank-account-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-bank-account-validation-api-openapi.yml
- filename: infinia-cases-api-openapi.yml
  format: yaml
  label: Infinia Cases API
  slug: infinia-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-cases-api-openapi.yml
- filename: infinia-claims-api-openapi.yml
  format: yaml
  label: Infinia Claims API
  slug: infinia-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-claims-api-openapi.yml
- filename: infinia-internal-transfer-fx-api-openapi.yml
  format: yaml
  label: Infinia Internal Transfer & FX API
  slug: infinia-internal-transfer-fx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-internal-transfer-fx-api-openapi.yml
- filename: infinia-onboarding-api-openapi.yml
  format: yaml
  label: Infinia Onboarding API
  slug: infinia-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-onboarding-api-openapi.yml
- filename: infinia-payins-api-openapi.yml
  format: yaml
  label: Infinia Payins API
  slug: infinia-payins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-payins-api-openapi.yml
- filename: infinia-payouts-api-openapi.yml
  format: yaml
  label: Infinia Payouts API
  slug: infinia-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-payouts-api-openapi.yml
- filename: infinia-troubleshooting-api-openapi.yml
  format: yaml
  label: Infinia Troubleshooting API
  slug: infinia-troubleshooting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-troubleshooting-api-openapi.yml
- filename: infinia-webhooks-api-openapi.yml
  format: yaml
  label: Infinia Webhooks API
  slug: infinia-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/infinia/openapi/infinia-webhooks-api-openapi.yml
consequence_counts:
  physical: 7
  read: 29
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Infinia Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /internal-transfer/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /internal-transfer/quote/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /movements/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /movements/refund/
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /refund/
operation_count: 47
overview: 'Infinia exposes 47 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 29 read, 11 write, and 7 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Infinia
provider_slug: infinia
slug: infinia-agentic-access
source_filename: infinia-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-17'\nmethod: generated\nsource: openapi/infinia-accounts-api-openapi.yml, openapi/infinia-audits-api-openapi.yml, openapi/infinia-bank-account-validation-api-openapi.yml,\n  openapi/infinia-cases-api-openapi.yml, openapi/infinia-claims-api-openapi.yml, openapi/infinia-identity-validation-api-openapi.yml,\n  openapi/infinia-onboarding-api-openapi.yml, openapi/infinia-payins-api-openapi.yml, openapi/infinia-payouts-api-openapi.yml,\n  openapi/infinia-troubleshooting-api-openapi.yml, openapi/infinia-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 47\n  by_action_class:\n    acting: 18\n    connected: 29\n  by_consequence:\n    write: 11\n    read: 29\n    physical: 7\n  human_in_the_loop_required: 0\n\
  operations:\n- path: /\n  method: post\n  operationId: v1_0_create_account_\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: v1_1_list_accounts_\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal-transfer/\n  method: get\n  operationId: v1_9_list_internal_transfer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /internal-transfer/\n  method: post\n  operationId: v1_10_create_internal_transfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal-transfer/quote/\n  method: post\n  operationId: v1_7_create_quote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /internal-transfer/{transfer_id}/\n  method: get\n  operationId: v1_11_get_internal_transfer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /movements/\n  method: get\n  operationId: v1_6_get_movements_\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /movements/\n  method: post\n  operationId: v1_7_create_deposit_\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /movements/refund/\n  method: post\n  operationId: v1_8_refund_deposit_\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /movements/refund/\n  method: get\n  operationId: v1_9_list_deposit_refunds_\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /owners/\n  method: post\n  operationId: v1_1_create_account_owner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /owners/\n  method: get\n  operationId: v1_2_list_account_owners\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /owners/documents/\n  method: post\n  operationId: v1_4_initiate_document_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /owners/{uuid}/\n  method: get\n  operationId: v1_3_get_account_owner_by_id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /owners/{uuid}/\n  method: patch\n  operationId: v1_5_update_account_owner\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{account_id}/\n  method: get\n  operationId: v1_2_get_account_\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{account_id}/\n  method: patch\n  operationId: v1_4_update_account__\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{account_id}/\n  method: delete\n  operationId: v1_3_close_account_\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{account_id}/limits/\n  method: get\n  operationId: v1_5_get_account_limits_\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/\n  method: get\n  operationId: v1_1_list_user_audits_\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /\n  method: post\n  operationId: v1_create_account_identity__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: v1_list_account_identity__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{id}/\n  method: get\n  operationId: v1_get_account_identity__id___get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: v1_1_list_cases\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /{case_id}/\n  method: get\n  operationId: v1_2_get_case\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: v1_2_list_claims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{claim_id}/\n  method: get\n  operationId: v1_3_get_claim\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: post\n  operationId: v1_create_identity_validation__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /\n  method: get\n  operationId: v1_list_identity_validations__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{id}/\n  method: get\n  operationId: v1_get_identity_validation__id___get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/\n  method: post\n  operationId: v1_create_company_endpoint_company__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /company/\n  method: get\n  operationId: v1_list_accounts_company__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n   \
  \ subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/{company_id}/\n  method: get\n  operationId: v1_get_company_endpoint_company__company_id___get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company/{company_id}/product/\n  method: post\n  operationId: v1_enable_product_company__company_id__product__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /company/{company_id}/product/\n  method: get\n  operationId: v1_get_products_endpoint_company__company_id__product__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /\n  method: post\n  operationId: v1_create_payment__post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: v1_list_payments__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /refund/\n  method: post\n  operationId: v1_6_refund_payment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n \
  \   audit: required\n- path: /refund/\n  method: get\n  operationId: v1_7_list_payin_refunds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{id}/\n  method: get\n  operationId: v1_get_payment__id___get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: post\n  operationId: v2_create_payout__post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: get\n  operationId: v2_list_payouts__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{payout_id}/\n  method: get\n  operationId: v2_get_payout__payout_id___get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deposits/\n  method: get\n  operationId: v1_0_lookup_deposit_\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deposits/rejected/\n  method: get\n  operationId: v1_1_list_rejected_deposits_\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: v1_list_webhooks__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{webhook_id}/\n  method: patch\n  operationId:\
  \ v1_update_webhook__webhook_id___patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/infinia/agentic-access/infinia-agentic-access.yml
summary_line: 47 operations · 18 acting
tags:
- Payments
- Banking as a Service
- Virtual Accounts
- Cross-Border Payments
- Fintech Infrastructure
- Stablecoins
- Real-Time Payments
---
