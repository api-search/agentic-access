---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 31
api_specs:
- filename: unlimit-account-details-apms-api-openapi.yml
  format: yaml
  label: Unlimit Account details (APMs) API
  slug: unlimit-account-details-apms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-account-details-apms-api-openapi.yml
- filename: unlimit-authorization-api-openapi.yml
  format: yaml
  label: Unlimit Authorization API
  slug: unlimit-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-authorization-api-openapi.yml
- filename: unlimit-get-banks-apms-api-openapi.yml
  format: yaml
  label: Unlimit Get banks (APMs) API
  slug: unlimit-get-banks-apms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-get-banks-apms-api-openapi.yml
- filename: unlimit-invoices-api-openapi.yml
  format: yaml
  label: Unlimit Invoices API
  slug: unlimit-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-invoices-api-openapi.yml
- filename: unlimit-limits-api-openapi.yml
  format: yaml
  label: Unlimit Limits API
  slug: unlimit-limits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-limits-api-openapi.yml
- filename: unlimit-payment-authentication-api-openapi.yml
  format: yaml
  label: Unlimit Payment authentication API
  slug: unlimit-payment-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-payment-authentication-api-openapi.yml
- filename: unlimit-payments-act-oft-api-openapi.yml
  format: yaml
  label: Unlimit Payments (ACT/OFT) API
  slug: unlimit-payments-act-oft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-payments-act-oft-api-openapi.yml
- filename: unlimit-payments-cards-api-openapi.yml
  format: yaml
  label: Unlimit Payments (cards) API
  slug: unlimit-payments-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-payments-cards-api-openapi.yml
- filename: unlimit-payouts-cards-api-openapi.yml
  format: yaml
  label: Unlimit Payouts (cards) API
  slug: unlimit-payouts-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-payouts-cards-api-openapi.yml
- filename: unlimit-recurrings-api-openapi.yml
  format: yaml
  label: Unlimit Recurrings API
  slug: unlimit-recurrings-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-recurrings-api-openapi.yml
- filename: unlimit-refunds-api-openapi.yml
  format: yaml
  label: Unlimit Refunds API
  slug: unlimit-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-refunds-api-openapi.yml
- filename: unlimit-reports-api-openapi.yml
  format: yaml
  label: Unlimit Reports API
  slug: unlimit-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unlimit/openapi/unlimit-reports-api-openapi.yml
consequence_counts:
  physical: 13
  read: 31
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Unlimit Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/authentication
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/authentication/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/invoices
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/payments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/payments/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/payouts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/payouts/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/recurring_plans
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/recurrings
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/recurrings/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/refunds
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /api/refunds/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /sandbox-emulator/3ds2/browserCReqS2S
operation_count: 49
overview: 'Unlimit exposes 49 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 31 read, 5 write, and 13 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Unlimit
provider_slug: unlimit
slug: unlimit-agentic-access
source_filename: unlimit-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-06'\nmethod: generated\nsource: openapi/unlimit-payments-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 49\n  by_action_class:\n    acting: 18\n    connected: 31\n  by_consequence:\n    write: 5\n    physical: 13\n    read: 31\n  human_in_the_loop_required: 0\noperations:\n- path: /api/auth/token\n  method: post\n  operationId: postApiAuthToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/payments\n  method: post\n  operationId: postApiPayments\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/payments\n  method: get\n  operationId: getApiPayments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/payments/{id}\n  method: get\n  operationId: getApiPaymentsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/payments/{id}\n  method: patch\n  operationId: patchApiPaymentsById\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n\
  \      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sandbox-emulator/3ds2/browserCReqS2S\n  method: post\n  operationId: postSandboxEmulator3ds2Browsercreqs2s\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/payouts\n  method: post\n  operationId: postApiPayouts\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/payouts\n  method: get\n  operationId: getApiPayouts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/refunds\n  method: post\n  operationId: postApiRefunds\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/refunds\n  method: get\n  operationId: getApiRefunds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/refunds/{id}\n  method: get\n  operationId: getApiRefundsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/refunds/{id}\n  method: patch\n  operationId: patchApiRefundsById\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/payouts/{id}\n  method: get\n  operationId: getApiPayoutsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/payouts/{id}\n  method: patch\n  operationId: patchApiPayoutsById\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/recurrings\n  method: post\n  operationId: postApiRecurrings\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/recurrings\n  method: get\n  operationId: getApiRecurrings\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/recurrings/{id}\n  method: get\n  operationId: getApiRecurringsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/recurrings/{id}\n  method:\
  \ patch\n  operationId: patchApiRecurringsById\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/recurring_plans\n  method: post\n  operationId: postApiRecurringPlans\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/recurring_subscriptions/{id}\n  method: get\n  operationId: getApiRecurringSubscriptionsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/recurring_subscriptions/{id}\n  method: patch\n  operationId: patchApiRecurringSubscriptionsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/recurring_plans/{id}\n  method: patch\n  operationId: patchApiRecurringPlansById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/recurring_plans/{id}\n  method: delete\n  operationId: deleteApiRecurringPlansById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/limits\n  method: get\n  operationId: getApiLimits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reports\n  method: post\n  operationId: postApiReports\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/reports/{id}\n  method: get\n  operationId: getApiReportsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/reports/download/{id}\n\
  \  method: get\n  operationId: getApiReportsDownloadById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/invoices\n  method: post\n  operationId: postApiInvoices\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/invoices/{id}\n  method: get\n  operationId: getApiInvoicesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/authentication\n  method: post\n  operationId: postApiAuthentication\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/authentication/{id}\n  method: patch\n  operationId: patchApiAuthenticationById\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/authentication/{id}\n  method: get\n  operationId: getApiAuthenticationById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account_details/pix\n  method: post\n  operationId: postApiAccountDetailsPix\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account_details/dimo\n  method: post\n  operationId: postApiAccountDetailsDimo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account_details/banktransfersidr\n  method: post\n  operationId: postApiAccountDetailsBanktransfersidr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account_details/danawallet\n  method: post\n  operationId: postApiAccountDetailsDanawallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account_details/ovo\n  method: post\n  operationId: postApiAccountDetailsOvo\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account_details/linkaja\n  method: post\n  operationId: postApiAccountDetailsLinkaja\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account_details/shopeepay\n  method: post\n  operationId: postApiAccountDetailsShopeepay\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/banks/banktransfersidr/idr\n  method: get\n  operationId: getApiBanksBanktransfersidrIdr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/banks/banktransferscop/cop\n  method: get\n  operationId: getApiBanksBanktransferscopCop\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/banks/banktransfersphp/php\n  method: get\n  operationId: getApiBanksBanktransfersphpPhp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/banks/pse/cop\n  method: get\n  operationId: getApiBanksPseCop\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/banks/instaph/php\n  method: get\n  operationId: getApiBanksInstaphPhp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/banks/p24/eur\n  method: get\n  operationId: getApiBanksP24Eur\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /api/banks/openbanking/eur\n  method: get\n  operationId: getApiBanksOpenbankingEur\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/banks/ideal/eur\n  method: get\n  operationId: getApiBanksIdealEur\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/banks/banktransfervnd/VND\n  method: get\n  operationId: getApiBanksBanktransfervndVnd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/banks/banktransfersclp/CLP\n  method: get\n  operationId: getApiBanksBanktransfersclpClp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/unlimit/agentic-access/unlimit-agentic-access.yml
summary_line: 49 operations · 18 acting
tags:
- Fintech
- Payments
- API Platform
- Global
- BaaS
- Payouts
- Card Payments
- Recurring Payments
---
