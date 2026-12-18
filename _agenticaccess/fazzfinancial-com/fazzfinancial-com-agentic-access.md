---
acting_count: 15
action_class_counts:
  acting: 15
  connected: 19
api_specs:
- filename: fazzfinancial-com-banks-api-openapi.yml
  format: yaml
  label: Fazz Banks API
  slug: fazzfinancial-com-banks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fazzfinancial-com/openapi/fazzfinancial-com-banks-api-openapi.yml
- filename: fazzfinancial-com-customer-profiles-api-openapi.yml
  format: yaml
  label: Fazz Customer Profiles API
  slug: fazzfinancial-com-customer-profiles-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fazzfinancial-com/openapi/fazzfinancial-com-customer-profiles-api-openapi.yml
- filename: fazzfinancial-com-disbursements-api-openapi.yml
  format: yaml
  label: Fazz Disbursements API
  slug: fazzfinancial-com-disbursements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fazzfinancial-com/openapi/fazzfinancial-com-disbursements-api-openapi.yml
- filename: fazzfinancial-com-kyc-api-openapi.yml
  format: yaml
  label: Fazz Kyc API
  slug: fazzfinancial-com-kyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fazzfinancial-com/openapi/fazzfinancial-com-kyc-api-openapi.yml
- filename: fazzfinancial-com-overviews-api-openapi.yml
  format: yaml
  label: Fazz Overviews API
  slug: fazzfinancial-com-overviews-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fazzfinancial-com/openapi/fazzfinancial-com-overviews-api-openapi.yml
- filename: fazzfinancial-com-payment-links-api-openapi.yml
  format: yaml
  label: Fazz Payment Links API
  slug: fazzfinancial-com-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fazzfinancial-com/openapi/fazzfinancial-com-payment-links-api-openapi.yml
- filename: fazzfinancial-com-payment-methods-api-openapi.yml
  format: yaml
  label: Fazz Payment Methods API
  slug: fazzfinancial-com-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fazzfinancial-com/openapi/fazzfinancial-com-payment-methods-api-openapi.yml
- filename: fazzfinancial-com-payments-api-openapi.yml
  format: yaml
  label: Fazz Payments API
  slug: fazzfinancial-com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fazzfinancial-com/openapi/fazzfinancial-com-payments-api-openapi.yml
- filename: fazzfinancial-com-validation-services-api-openapi.yml
  format: yaml
  label: Fazz Validation Services API
  slug: fazzfinancial-com-validation-services-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fazzfinancial-com/openapi/fazzfinancial-com-validation-services-api-openapi.yml
consequence_counts:
  physical: 10
  read: 19
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fazz Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment_links
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment_links/{paymentLinkId}/tasks
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment_methods/virtual_bank_accounts/{PaymentMethodId}/tasks
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment_methods/{type}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment_methods/{type}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment_methods/{type}/{PaymentMethodId}/tasks
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/{paymentId}/tasks
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/{paymentId}/tasks
operation_count: 34
overview: 'Fazz exposes 34 API operations that an AI agent could call, of which 15 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 5 write, and 10 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fazz
provider_slug: fazzfinancial-com
slug: fazzfinancial-com-agentic-access
source_filename: fazzfinancial-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/fazzfinancial-com-id-sandbox-url-api-openapi.yml, openapi/fazzfinancial-com-sg-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 34\n  by_action_class:\n    connected: 19\n    acting: 15\n  by_consequence:\n    read: 19\n    write: 5\n    physical: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /banks\n  method: get\n  operationId: get-banks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /disbursements\n  method: post\n  operationId: create-disbursement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /disbursements\n  method: get\n  operationId: get-disbursements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /disbursements/{disbursementId}\n  method: get\n  operationId: get-disbursement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /disbursements/{disbursementId}/tasks\n  method: post\n  operationId: update-disbursement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /overviews/balance_overview\n  method: get\n  operationId: get-account-balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment_links\n  method: post\n  operationId: create-payment-link\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment_links/{paymentLinkId}\n  method: get\n  operationId: get-payment-link\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment_links/{paymentLinkId}/tasks\n  method: post\n  operationId: update-payment-link\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment_methods/virtual_bank_accounts/{PaymentMethodId}/tasks\n  method: post\n  operationId: create-mock-payment-for-payment-method\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment_methods/virtual_bank_accounts/{paymentMethodId}/payments\n  method: get\n  operationId: get-payment-method-payments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment_methods/{type}\n  method: post\n  operationId: create-a-payment-method\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment_methods/{type}/{paymentMethodId}\n  method: get\n  operationId: get-payment-method\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments\n  method: post\n  operationId: create-payment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments\n  method: get\n  operationId: get-payments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/{paymentId}\n  method: get\n  operationId: get-a-payment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/{paymentId}/tasks\n  method: post\n  operationId: update-payment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /validation_services/bank_account_validation\n\
  \  method: post\n  operationId: validate-bank-account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /banks\n  method: get\n  operationId: get-banks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customer_profiles/{customerProfileId}\n  method: get\n  operationId: get-customer-profile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /disbursements\n  method: post\n  operationId: create-disbursement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /disbursements\n  method: get\n  operationId: get-disbursements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /disbursements/{disbursementId}\n  method: get\n  operationId: get-disbursement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /disbursements/{disbursementId}/tasks\n  method: post\n  operationId: update-disbursement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /kyc/customer_profiles\n  method: post\n  operationId: create-customer-profile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /overviews/balance_overview\n  method: get\n  operationId: get-account-balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment_methods/{type}\n  method: post\n  operationId: create-a-payment-method\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment_methods/{type}/{PaymentMethodId}/tasks\n  method: post\n  operationId: create-mock-payment-for-payment-method\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment_methods/{type}/{paymentMethodId}\n  method: get\n  operationId: get-payment-method\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment_methods/{type}/{paymentMethodId}/payments\n  method: get\n  operationId: get-payment-method-payments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments\n  method: post\n  operationId: create-payment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments\n  method: get\n  operationId: get-payments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/{paymentId}\n  method: get\n  operationId: get-a-payment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/{paymentId}/tasks\n  method: post\n  operationId: update-payment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/fazzfinancial-com/agentic-access/fazzfinancial-com-agentic-access.yml
summary_line: 34 operations · 15 acting
tags:
- Company
- Fintech
- Payments
- Disbursements
- Virtual Accounts
- Payment Links
- Southeast Asia
- Indonesia
- Singapore
---
