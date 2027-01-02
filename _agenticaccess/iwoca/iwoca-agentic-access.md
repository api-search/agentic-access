---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 13
api_specs:
- filename: iwoca-application-api-openapi.yml
  format: yaml
  label: Iwoca Application API
  slug: iwoca-application-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-application-api-openapi.yml
- filename: iwoca-authentication-check-api-openapi.yml
  format: yaml
  label: Iwoca Authentication Check API
  slug: iwoca-authentication-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-authentication-check-api-openapi.yml
- filename: iwoca-customer-api-openapi.yml
  format: yaml
  label: Iwoca Customer API
  slug: iwoca-customer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-customer-api-openapi.yml
- filename: iwoca-developer-portal-api-openapi.yml
  format: yaml
  label: Iwoca Developer Portal API
  slug: iwoca-developer-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-developer-portal-api-openapi.yml
- filename: iwoca-documents-api-openapi.yml
  format: yaml
  label: Iwoca Documents API
  slug: iwoca-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-documents-api-openapi.yml
- filename: iwoca-eligibility-check-api-openapi.yml
  format: yaml
  label: Iwoca Eligibility check API
  slug: iwoca-eligibility-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-eligibility-check-api-openapi.yml
- filename: iwoca-funding-account-details-api-openapi.yml
  format: yaml
  label: Iwoca Funding Account Details API
  slug: iwoca-funding-account-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-funding-account-details-api-openapi.yml
- filename: iwoca-fundings-api-openapi.yml
  format: yaml
  label: Iwoca Fundings API
  slug: iwoca-fundings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-fundings-api-openapi.yml
- filename: iwoca-introducers-api-openapi.yml
  format: yaml
  label: Iwoca Introducers API
  slug: iwoca-introducers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-introducers-api-openapi.yml
- filename: iwoca-login-link-api-openapi.yml
  format: yaml
  label: Iwoca Login Link API
  slug: iwoca-login-link-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-login-link-api-openapi.yml
- filename: iwoca-offers-api-openapi.yml
  format: yaml
  label: Iwoca Offers API
  slug: iwoca-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-offers-api-openapi.yml
- filename: iwoca-prequalification-api-openapi.yml
  format: yaml
  label: Iwoca Prequalification API
  slug: iwoca-prequalification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-prequalification-api-openapi.yml
- filename: iwoca-repayment-schedule-api-openapi.yml
  format: yaml
  label: Iwoca Repayment Schedule API
  slug: iwoca-repayment-schedule-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-repayment-schedule-api-openapi.yml
- filename: iwoca-sandbox-api-openapi.yml
  format: yaml
  label: Iwoca Sandbox API
  slug: iwoca-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-sandbox-api-openapi.yml
- filename: iwoca-select-api-openapi.yml
  format: yaml
  label: Iwoca Select API
  slug: iwoca-select-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-select-api-openapi.yml
- filename: iwoca-webhook-management-api-openapi.yml
  format: yaml
  label: Iwoca Webhook Management API
  slug: iwoca-webhook-management-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-webhook-management-api-openapi.yml
- filename: iwoca-webhooks-api-openapi.yml
  format: yaml
  label: Iwoca Webhooks API
  slug: iwoca-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iwoca/openapi/iwoca-webhooks-api-openapi.yml
consequence_counts:
  read: 13
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Iwoca Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 29
overview: 'Iwoca exposes 29 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read and 16 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Iwoca
provider_slug: iwoca
slug: iwoca-agentic-access
source_filename: iwoca-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: generated\nsource: openapi/iwoca-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 29\n  by_action_class:\n    connected: 13\n    acting: 16\n  by_consequence:\n    read: 13\n    write: 16\n  human_in_the_loop_required: 0\noperations:\n- path: /authentication_check/\n  method: get\n  operationId: checkAuthenticated\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/\n  method: post\n  operationId: createNewCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customer_id}/applications/\n  method: post\n  operationId: createApplicationForCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customer_id}/applications/\n  method: put\n  operationId: createOrUpdateApplicationForCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customer_id}/applications/latest/\n  method: get\n  operationId: getLatestApplicationForCustomer\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /customers/{customer_id}/applications/latest/\n  method: patch\n  operationId: updateLatestApplicationForCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customer_id}/login_link/\n  method: get\n  operationId: getLoginLinkForCustomer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /applications/{application_id}/offers/\n  method: get\n  operationId: generateOffersForApplication\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /offers/{offer_id}/repayment_schedule/\n  method: get\n  operationId: getRepaymentScheduleForOffer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /document_upload/{customer_id}/\n  method: get\n  operationId: getUploadedDocumentMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /document_upload/{customer_id}/\n  method: post\n  operationId: uploadDocumentForCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bank_statements/{customer_id}/\n  method: post\n  operationId: addBankStatementForCustomer\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /offers/{offer_id}/select/\n  method: post\n  operationId: selectOffer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /customers/{customer_id}/fundings/\n  method: get\n  operationId: listFundingsForCustomer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funding_account_details/{customer_id}/\n  method: post\n  operationId: addFundingAccountDetailsForCustomer\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /introducers/\n  method: get\n  operationId: getIntroducers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /introducers/\n  method: post\n  operationId: createIntroducer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /partner_developer_invite/\n  method: post\n  operationId: inviteDeveloper\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /prequalification_data/\n  method: get\n  operationId: listPrequalificationQuotesForPartner\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /prequalification_data/\n  method: post\n  operationId: uploadPrequalificationData\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /eligibility_check/\n  method: post\n  operationId: createEligibilityCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/configuration/\n  method: get\n  operationId: getWebhookConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/configuration/\n  method: put\n  operationId: updateWebhookConfiguration\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/subscriptions/\n  method: delete\n  operationId: unsubscribeFromWebhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/subscriptions/\n  method: get\n  operationId: getWebhookSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/subscriptions/\n  method: post\n  operationId: subscribeToWebhooks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhooks/event_types/\n  method: get\n  operationId: getWebhookEventTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sandbox/customers/{customer_id}/\n\
  \  method: get\n  operationId: getSandboxCustomerState\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sandbox/customers/{customer_id}/\n  method: patch\n  operationId: patchSandboxCustomerState\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/iwoca/agentic-access/iwoca-agentic-access.yml
summary_line: 29 operations · 16 acting
tags:
- Finance
- Small Business
- Loans
- Credit Cards
- United Kingdom
---
