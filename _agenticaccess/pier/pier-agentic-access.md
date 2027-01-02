---
acting_count: 37
action_class_counts:
  acting: 37
  connected: 23
api_specs:
- filename: pier-applications-api-openapi.yml
  format: yaml
  label: Pier Finance Applications API
  slug: pier-applications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pier/openapi/pier-applications-api-openapi.yml
- filename: pier-auth-api-openapi.yml
  format: yaml
  label: Pier Finance Auth API
  slug: pier-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pier/openapi/pier-auth-api-openapi.yml
- filename: pier-borrowers-api-openapi.yml
  format: yaml
  label: Pier Finance Borrowers API
  slug: pier-borrowers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pier/openapi/pier-borrowers-api-openapi.yml
- filename: pier-configuration-api-openapi.yml
  format: yaml
  label: Pier Finance Configuration API
  slug: pier-configuration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pier/openapi/pier-configuration-api-openapi.yml
- filename: pier-coverage-api-openapi.yml
  format: yaml
  label: Pier Finance Coverage API
  slug: pier-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pier/openapi/pier-coverage-api-openapi.yml
- filename: pier-facilities-api-openapi.yml
  format: yaml
  label: Pier Finance Facilities API
  slug: pier-facilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pier/openapi/pier-facilities-api-openapi.yml
- filename: pier-loanagreements-api-openapi.yml
  format: yaml
  label: Pier Finance Loan Agreements API
  slug: pier-loanagreements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pier/openapi/pier-loanagreements-api-openapi.yml
- filename: pier-payments-api-openapi.yml
  format: yaml
  label: Pier Finance Payments API
  slug: pier-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pier/openapi/pier-payments-api-openapi.yml
- filename: pier-reconciliationreports-api-openapi.yml
  format: yaml
  label: Pier Finance Reconciliation Reports API
  slug: pier-reconciliationreports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pier/openapi/pier-reconciliationreports-api-openapi.yml
consequence_counts:
  physical: 7
  read: 23
  safety-critical: 2
  write: 28
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 2
kind: agentic-access
layout: agentic-access
method: generated
name: Pier Finance Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /configuration/webhook
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /facilities/{facility_id}/disable_autopay
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /facilities/{facility_id}/disbursements/{disbursement_id}/refund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/{payment_id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/{payment_id}/refund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /payments/{payment_id}/test/failed
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /payments/{payment_id}/test/initiate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /payments/{payment_id}/test/success
operation_count: 60
overview: 'Pier Finance exposes 60 API operations that an AI agent could call, of which 37 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 23 read, 28 write, 7 physical, and 2 safety-critical.


  2 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pier Finance
provider_slug: pier
slug: pier-agentic-access
source_filename: pier-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/pier-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 60\n  by_action_class:\n    acting: 37\n    connected: 23\n  by_consequence:\n    write: 28\n    read: 23\n    safety-critical: 2\n    physical: 7\n  human_in_the_loop_required: 2\noperations:\n- path: /applications\n  method: post\n  operationId: applications_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications\n  method: get\n  operationId: applications_getAll\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{application_id}/approve\n  method: post\n  operationId: applications_approve\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{application_id}/reject\n  method: post\n  operationId: applications_reject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /applications/{application_id}\n  method: get\n  operationId: applications_get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /token\n  method: post\n  operationId: auth_getToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /borrowers/business\n  method: post\n  operationId: borrowers_createBusinessBorrower\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /borrowers/business/{borrower_id}\n  method: patch\n  operationId: borrowers_updateBusinessBorrower\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /borrowers/consumer\n  method: post\n  operationId: borrowers_createConsumerBorrower\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /borrowers/consumer/{borrower_id}\n  method: patch\n  operationId: borrowers_updateConsumerBorrower\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /borrowers/{borrower_id}\n \
  \ method: get\n  operationId: borrowers_getBorrower\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /borrowers\n  method: get\n  operationId: borrowers_listAllBorrowers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /configuration/webhook\n  method: post\n  operationId: configuration_set_webhook_urls\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /configuration/webhook\n  method: delete\n  operationId: configuration_delete_webhook_urls\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /configuration/webhook\n  method: get\n  operationId: configuration_get_webhook_urls\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /configuration/webhook-verification\n  method: get\n  operationId: configuration_webhook_verification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /configuration/lending_details\n  method: post\n  operationId: configuration_set_lending_details\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /configuration/lending_details\n  method: delete\n  operationId: configuration_delete_lending_details\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /coverage/commercial\n  method: get\n  operationId: coverage_retrieveCommercialCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coverage/consumer\n  method: get\n  operationId: coverage_retrieveConsumerCoverage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rejection_reasons\n  method: get\n\
  \  operationId: coverage_retrieveRejectionReasons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coverage/check_offers\n  method: post\n  operationId: coverage_checkOffers\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /facilities\n  method: post\n  operationId: facilities_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /facilities\n  method: get\n  operationId: facilities_listAll\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facilities/{facility_id}/disbursements\n  method: post\n  operationId: facilities_disburse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /facilities/{facility_id}/disbursements\n  method: get\n  operationId: facilities_listDisbursementsForFacility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facilities/{facility_id}/disbursements/{disbursement_id}/test/initiate\n  method: patch\n  operationId: facilities_disbursementTestInitiate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /facilities/{facility_id}/disbursements/{disbursement_id}/test/success\n  method: patch\n  operationId: facilities_disbursementTestSuccess\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /facilities/{facility_id}/disbursements/{disbursement_id}/test/failed\n  method: patch\n  operationId: facilities_disbursementTestFailed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /facilities/{facility_id}/create_limit_reduction_notice\n  method: post\n  operationId: facilities_createLimitReductionNotice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /facilities/{facility_id}/update_limit\n  method: patch\n  operationId: facilities_updateCreditLimit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /facilities/{facility_id}/payments\n  method: get\n  operationId: facilities_listPayments\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facilities/{facility_id}/credit\n  method: post\n  operationId: facilities_credit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /facilities/{facility_id}/disbursements/{disbursement_id}/cancel\n  method: post\n  operationId: facilities_cancelDisbursement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /facilities/{facility_id}/disbursements/{disbursement_id}/refund\n  method: post\n  operationId: facilities_refundDisbursement\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /facilities/{facility_id}/close\n  method: post\n  operationId: facilities_close\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /facilities/{facility_id}/create_ach_authorization\n  method: post\n  operationId: facilities_createACHAuthorization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /facilities/{facility_id}/create_autopay_authorization\n  method: post\n  operationId: facilities_createAutopayAuthorization\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /facilities/{facility_id}/enable_autopay\n  method: post\n  operationId: facilities_enable_autopay\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /facilities/{facility_id}/disable_autopay\n  method: post\n  operationId: facilities_disable_autopay\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /facilities/{facility_id}/repayment_bank_details\n  method: post\n  operationId: facilities_addRepaymentBankDetails\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /facilities/{facility_id}\n  method: get\n  operationId: facilities_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facilities/disbursements\n  method: get\n  operationId: facilities_listDisbursements\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facilities/{facility_id}/statements\n  method: get\n  operationId: facilities_listStatementsForFacility\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facilities/{facility_id}/disbursements/{disbursement_id}\n  method: get\n  operationId: facilities_getDisbursementById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /facilities/{facility_id}/payoff_amounts\n  method: get\n  operationId: facilities_getPayoffAmounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /loan_agreements\n  method: post\n  operationId: loanAgreements_create\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /loan_agreements\n  method: get\n  operationId: loanAgreements_getAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /loan_agreements/{loan_agreement_id}/sign\n  method: post\n  operationId: loanAgreements_sign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /loan_agreements/{loan_agreement_id}\n  method: get\n  operationId: loanAgreements_get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments\n  method: post\n  operationId: payments_submitPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments\n  method: get\n  operationId: payments_getAll\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/{payment_id}\n  method: get\n  operationId: payments_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/{payment_id}/refund\n\
  \  method: post\n  operationId: payments_refundPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/{payment_id}/cancel\n  method: post\n  operationId: payments_cancelPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/{payment_id}/test/initiate\n  method: patch\n  operationId: payments_paymentTestInitiate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/{payment_id}/test/success\n  method: patch\n  operationId: payments_paymentTestSuccess\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/{payment_id}/test/failed\n  method: patch\n  operationId: payments_paymentTestFailed\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /reconciliation/balance-report/{date}\n  method: get\n  operationId: reconciliationReports_getBalanceReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reconciliation/transaction-report/{date}\n  method: get\n  operationId: reconciliationReports_getTransactionReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pier/agentic-access/pier-agentic-access.yml
summary_line: 60 operations · 37 acting · 2 human-in-the-loop
tags:
- Company
- Lending
- Lending Infrastructure
- Compliance
- Payments
- Buy Now Pay Later
- Fintech
- Credit
---
