---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 15
api_specs:
- filename: adorsys-admin-api-controller-api-openapi.yml
  format: yaml
  label: adorsys Admin API Controller API
  slug: adorsys-admin-api-controller-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-admin-api-controller-api-openapi.yml
- filename: adorsys-auth-state-consent-authorization-api-openapi.yml
  format: yaml
  label: adorsys Auth State Consent Authorization API
  slug: adorsys-auth-state-consent-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-auth-state-consent-authorization-api-openapi.yml
- filename: adorsys-from-aspsp-consent-authorization-api-openapi.yml
  format: yaml
  label: adorsys From ASPSP Consent Authorization API
  slug: adorsys-from-aspsp-consent-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-from-aspsp-consent-authorization-api-openapi.yml
- filename: adorsys-psu-authentication-and-consent-approval-api-openapi.yml
  format: yaml
  label: adorsys Psu Authentication and consent approval API
  slug: adorsys-psu-authentication-and-consent-approval-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-psu-authentication-and-consent-approval-api-openapi.yml
- filename: adorsys-psu-authentication-api-openapi.yml
  format: yaml
  label: adorsys Psu Authentication API
  slug: adorsys-psu-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-psu-authentication-api-openapi.yml
- filename: adorsys-tpp-banking-api-account-information-service-ais-api-openapi.yml
  format: yaml
  label: adorsys TPP Banking API Account information service (AIS) API
  slug: adorsys-tpp-banking-api-account-information-service-ais-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-tpp-banking-api-account-information-service-ais-api-openapi.yml
- filename: adorsys-tpp-banking-api-payment-status-pis-api-openapi.yml
  format: yaml
  label: adorsys TPP Banking API Payment Status (PIS) API
  slug: adorsys-tpp-banking-api-payment-status-pis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-tpp-banking-api-payment-status-pis-api-openapi.yml
- filename: adorsys-tpp-banking-api-single-payment-pis-api-openapi.yml
  format: yaml
  label: adorsys TPP Banking API Single Payment (PIS) API
  slug: adorsys-tpp-banking-api-single-payment-pis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-tpp-banking-api-single-payment-pis-api-openapi.yml
- filename: adorsys-tppbanksearch-api-openapi.yml
  format: yaml
  label: adorsys Tpp Bank Search API
  slug: adorsys-tppbanksearch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-tppbanksearch-api-openapi.yml
- filename: adorsys-update-consent-authorization-api-openapi.yml
  format: yaml
  label: adorsys Update Consent Authorization API
  slug: adorsys-update-consent-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/adorsys/openapi/adorsys-update-consent-authorization-api-openapi.yml
consequence_counts:
  physical: 2
  read: 15
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: adorsys Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/banking/pis/payments/{payment-product}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/psu/{authorization-id}/for-approval/anonymous
operation_count: 27
overview: 'adorsys exposes 27 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 15 read, 10 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: adorsys
provider_slug: adorsys
slug: adorsys-agentic-access
source_filename: adorsys-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/adorsys-admin-openapi.yml, openapi/adorsys-auth-openapi.yml, openapi/adorsys-bank-search-openapi.yml,\n  openapi/adorsys-banking-ais-openapi.yml, openapi/adorsys-banking-pis-openapi.yml, openapi/adorsys-consent-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    connected: 15\n    acting: 12\n  by_consequence:\n    read: 15\n    write: 10\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /admin/v1/banks\n  method: get\n  operationId: getBanksData\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/v1/banks/{bankId}\n\
  \  method: get\n  operationId: getBankDataById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /admin/v1/banks/{bankId}\n  method: put\n  operationId: createNewBankDataEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/v1/banks/{bankId}\n  method: delete\n  operationId: deleteBankDataEntry\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /admin/v1/banks/{bankId}\n  method: patch\n  operationId: updateBankDataEntry\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/psu/login\n  method: post\n  operationId: login\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/psu/{authorization-id}/for-approval/login\n  method: post\n  operationId: loginForApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v1/psu/{authorization-id}/for-approval/anonymous\n  method: post\n  operationId: loginForAnonymousApproval\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/psu/ais/{authorization-id}/renewal-authorization-session-key\n  method: get\n  operationId: renewalAuthorizationSessionKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/psu/register\n  method: post\n  operationId: registration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/banking/search/bank-search\n  method: get\n  operationId: bankSearchGET\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/banking/search/bank-profile\n  method: get\n  operationId: bankProfileGET\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/banking/ais/accounts\n  method: get\n  operationId: getAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/banking/ais/accounts/{account-id}/transactions\n  method: get\n  operationId: getTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /v1/banking/ais/transactions\n  method: get\n  operationId: getTransactions without account id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/banking/ais/consents/{Service-Session-ID}\n  method: delete\n  operationId: deleteConsent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/banking/ais/{Service-Session-ID}/status\n  method: get\n  operationId: getAisSessionStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/banking/ais/{Service-Session-ID}/update\n  method: post\n  operationId: updateExternalAisSession\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/banking/pis/payments/{payment-product}\n  method: post\n  operationId: initiatePayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/banking/pis/payments/{payment-product}\n  method: get\n  operationId: getPaymentInformation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/banking/pis/payments/{payment-product}/status\n\
  \  method: get\n  operationId: getPaymentStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/banking/pis/{Service-Session-ID}/status\n  method: get\n  operationId: getPisSessionStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/consent/{auth-id}\n  method: get\n  operationId: authUsingGET\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/consent/{auth-id}/embedded\n  method: post\n  operationId: embeddedUsingPOST\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      -\
  \ high-value\n    audit: required\n- path: /v1/consent/{auth-id}/deny\n  method: post\n  operationId: denyUsingPOST\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/consent/{auth-id}/fromAspsp/{redirectState}/ok\n  method: get\n  operationId: fromAspspOkUsingGET\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/consent/{auth-id}/fromAspsp/{redirectState}/nok\n  method: get\n  operationId: fromAspspNokUsingGET\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/adorsys/agentic-access/adorsys-agentic-access.yml
summary_line: 27 operations · 12 acting
tags:
- Company
- Open Banking
- PSD2
- Open Source
- Identity
- Software Engineering
- Fintech
---
