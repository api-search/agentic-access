---
acting_count: 20
action_class_counts:
  acting: 20
  connected: 17
api_specs:
- filename: truemed-disputes-api-openapi.yml
  format: yaml
  label: Truemed Disputes API
  slug: truemed-disputes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truemed/openapi/truemed-disputes-api-openapi.yml
- filename: truemed-eligibility-api-openapi.yml
  format: yaml
  label: Truemed Eligibility API
  slug: truemed-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truemed/openapi/truemed-eligibility-api-openapi.yml
- filename: truemed-files-api-openapi.yml
  format: yaml
  label: Truemed Files API
  slug: truemed-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truemed/openapi/truemed-files-api-openapi.yml
- filename: truemed-paymentsessions-api-openapi.yml
  format: yaml
  label: Truemed Payment Sessions API
  slug: truemed-paymentsessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truemed/openapi/truemed-paymentsessions-api-openapi.yml
- filename: truemed-paymenttokens-api-openapi.yml
  format: yaml
  label: Truemed Payment Tokens API
  slug: truemed-paymenttokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truemed/openapi/truemed-paymenttokens-api-openapi.yml
- filename: truemed-qualificationsessions-api-openapi.yml
  format: yaml
  label: Truemed Qualification Sessions API
  slug: truemed-qualificationsessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truemed/openapi/truemed-qualificationsessions-api-openapi.yml
- filename: truemed-reconciliations-api-openapi.yml
  format: yaml
  label: Truemed Reconciliations API
  slug: truemed-reconciliations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truemed/openapi/truemed-reconciliations-api-openapi.yml
- filename: truemed-product-catalog-api-openapi.yml
  format: yaml
  label: Truemed Product Catalog API
  slug: truemed-product-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/truemed/openapi/truemed-product-catalog-api-openapi.yml
consequence_counts:
  physical: 10
  read: 17
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Truemed Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/disputes/{business_id}/counters/{counter_id}/withdraw
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/payment_tokens/create
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/payment_tokens/{payment_token}/delete
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/payment_tokens/{payment_token}/update
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/product_catalog/truemed_checkout_method
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/v1/create_payment_session
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/v1/payment_session/{business_id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/v1/payment_session/{business_id}/capture
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/v1/payment_session/{business_id}/void
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/v1/refund
operation_count: 37
overview: 'Truemed exposes 37 API operations that an AI agent could call, of which 20 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 17 read, 10 write, and 10 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Truemed
provider_slug: truemed
slug: truemed-agentic-access
source_filename: truemed-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-15'\nmethod: generated\nsource: openapi/truemed-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    acting: 20\n    connected: 17\n  by_consequence:\n    physical: 10\n    read: 17\n    write: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /payments/v1/create_payment_session\n  method: post\n  operationId: paymentSessions_createPaymentSession\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /payments/v1/payment_session/{business_id}\n  method: get\n  operationId: paymentSessions_retrievePaymentSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/v1/payment_sessions\n  method: get\n  operationId: paymentSessions_listPaymentSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/v1/payment_session/{business_id}/capture\n  method: post\n  operationId: paymentSessions_capturePaymentSession\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/v1/payment_session/{business_id}/cancel\n\
  \  method: post\n  operationId: paymentSessions_cancelPaymentSession\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/v1/payment_session/{business_id}/void\n  method: post\n  operationId: paymentSessions_voidPaymentSession\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/v1/refund\n  method: post\n  operationId: paymentSessions_createRefund\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/payment_tokens/create\n  method: post\n  operationId: paymentTokens_createPaymentToken\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/payment_tokens/{payment_token}\n  method: get\n  operationId: paymentTokens_retrievePaymentToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/payment_tokens\n \
  \ method: get\n  operationId: paymentTokens_listPaymentToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/payment_tokens/{payment_token}/update\n  method: post\n  operationId: paymentTokens_updatePaymentToken\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/payment_tokens/{payment_token}/delete\n  method: post\n  operationId: paymentTokens_deletePaymentToken\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n \
  \     human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/payment_tokens/provision_request/{provision_token_request_id}\n  method: get\n  operationId: paymentTokens_retrievePaymentTokenProvisionRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/disputes/{business_id}\n  method: get\n  operationId: disputes_retrieveDispute\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/disputes\n  method: get\n  operationId: disputes_listDispute\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/disputes/{business_id}/accept\n  method: post\n  operationId: disputes_acceptDispute\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/disputes/{business_id}/counters\n  method: post\n  operationId: disputes_createDisputeCounter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/disputes/{business_id}/counters/{counter_id}\n  method: post\n  operationId: disputes_updateDisputeCounter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/v1/disputes/{business_id}/counters/{counter_id}/submit\n  method: post\n  operationId: disputes_submitDisputeCounter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/disputes/{business_id}/counters/{counter_id}/withdraw\n  method: post\n  operationId: disputes_withdrawDisputeCounter\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/disputes/{business_id}/metadata\n  method: post\n  operationId: disputes_updateDisputeMetadata\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/qualification_session/{qualification_session_id}\n  method: get\n  operationId: qualificationSessions_retrieveQualificationSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/qualification_sessions\n  method: get\n  operationId: qualificationSessions_listQualificationSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/qualification_session/{qualification_session_id}/update\n  method: post\n  operationId: qualificationSessions_updateQualificationSession\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/product_catalog/items/list\n  method: get\n  operationId: productCatalog_listCatalogItems\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/product_catalog/truemed_checkout_method\n  method: post\n  operationId: productCatalog_truemedCheckoutMethod\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/product_catalog/items/create\n\
  \  method: post\n  operationId: productCatalog_createItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/product_catalog/items/update\n  method: post\n  operationId: productCatalog_updateItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/product_catalog/items/detail\n  method: post\n  operationId: productCatalog_getItemDetail\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/eligibility\n  method: get\n  operationId: eligibility_retrieveCatalogEligibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/eligibility/provision_request/{provision_token_request_id}\n  method: get\n  operationId: eligibility_retrieveProvisionRequestEligibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/eligibility/token/{token_id}\n  method: get\n  operationId: eligibility_retrieveTokenEligibility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/files/create\n  method: post\n  operationId: files_createFile\n  x-agentic-access:\n  \
  \  action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/files/{file_id}\n  method: get\n  operationId: files_retrieveFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/files\n  method: get\n  operationId: files_listFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reconciliation/payouts\n  method: get\n  operationId: reconciliations_listPayoutReconciliation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/reconciliation/transactions\n\
  \  method: get\n  operationId: reconciliations_listTransactionReconciliation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/truemed/agentic-access/truemed-agentic-access.yml
summary_line: 37 operations · 20 acting
tags:
- Company
- Health
- Fintech
- HSA
- FSA
- Payments
---
