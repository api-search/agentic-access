---
acting_count: 29
action_class_counts:
  acting: 29
  connected: 32
api_specs:
- filename: algbra-accounts-api-openapi.yml
  format: yaml
  label: Algbra Accounts API
  slug: algbra-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algbra/openapi/algbra-accounts-api-openapi.yml
- filename: algbra-transactions-api-openapi.yml
  format: yaml
  label: Algbra Transactions API
  slug: algbra-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algbra/openapi/algbra-transactions-api-openapi.yml
- filename: algbra-automated-payments-api-openapi.yml
  format: yaml
  label: Algbra Automated Payments API
  slug: algbra-automated-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algbra/openapi/algbra-automated-payments-api-openapi.yml
- filename: algbra-cards-api-openapi.yml
  format: yaml
  label: Algbra Cards API
  slug: algbra-cards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algbra/openapi/algbra-cards-api-openapi.yml
- filename: algbra-compliance-api-openapi.yml
  format: yaml
  label: Algbra Compliance API
  slug: algbra-compliance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algbra/openapi/algbra-compliance-api-openapi.yml
- filename: algbra-customers-api-openapi.yml
  format: yaml
  label: Algbra Customers API
  slug: algbra-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algbra/openapi/algbra-customers-api-openapi.yml
- filename: algbra-investments-api-openapi.yml
  format: yaml
  label: Algbra Investments API
  slug: algbra-investments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algbra/openapi/algbra-investments-api-openapi.yml
- filename: algbra-onboarding-prospects-business-api-openapi.yml
  format: yaml
  label: Algbra Onboarding Prospects - Business API
  slug: algbra-onboarding-prospects-business-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algbra/openapi/algbra-onboarding-prospects-business-api-openapi.yml
- filename: algbra-onboarding-prospects-personal-api-openapi.yml
  format: yaml
  label: Algbra Onboarding Prospects - Personal API
  slug: algbra-onboarding-prospects-personal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algbra/openapi/algbra-onboarding-prospects-personal-api-openapi.yml
- filename: algbra-partner-api-openapi.yml
  format: yaml
  label: Algbra Partner API
  slug: algbra-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algbra/openapi/algbra-partner-api-openapi.yml
- filename: algbra-partners-api-openapi.yml
  format: yaml
  label: Algbra Partners API
  slug: algbra-partners-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algbra/openapi/algbra-partners-api-openapi.yml
- filename: algbra-payment-simulations-api-openapi.yml
  format: yaml
  label: Algbra Payment Simulations API
  slug: algbra-payment-simulations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algbra/openapi/algbra-payment-simulations-api-openapi.yml
- filename: algbra-payments-api-openapi.yml
  format: yaml
  label: Algbra Payments API
  slug: algbra-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/algbra/openapi/algbra-payments-api-openapi.yml
consequence_counts:
  physical: 12
  read: 32
  safety-critical: 1
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Algbra Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/partner/automated-payments/customers/{customerId}/{automatedPaymentId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/partner/payment-simulation/account/simulate-inbound-payment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/partner/payment-simulation/customers/{customerId}/simulate-direct-credit-payment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/partner/payment-simulation/customers/{customerId}/simulate-direct-debit-mandate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/partner/payment-simulation/customers/{customerId}/simulate-direct-debit-payment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/partner/payment-simulation/customers/{customerId}/simulate-inbound-payment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/partner/payments/account
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/partner/payments/account/simulate-inbound-payment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/partner/payments/customers/{customerId}/payments/external
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/partner/payments/customers/{customerId}/payments/internal
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/partner/payments/customers/{customerId}/payments/return
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/partner/payments/customers/{customerId}/simulate-inbound-payment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/partner/payments/funding/customers/{customerId}/initiate
operation_count: 61
overview: 'Algbra exposes 61 API operations that an AI agent could call, of which 29 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 32 read, 16 write, 12 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Algbra
provider_slug: algbra
slug: algbra-agentic-access
source_filename: algbra-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/algbra-accounts-api-openapi.yml, openapi/algbra-automated-payments-api-openapi.yml,\n  openapi/algbra-cards-api-openapi.yml, openapi/algbra-compliance-api-openapi.yml, openapi/algbra-customers-api-openapi.yml,\n  openapi/algbra-investments-api-openapi.yml, openapi/algbra-onboarding-prospects-business-api-openapi.yml,\n  openapi/algbra-onboarding-prospects-personal-api-openapi.yml, openapi/algbra-partner-api-openapi.yml,\n  openapi/algbra-partners-api-openapi.yml, openapi/algbra-payment-simulations-api-openapi.yml,\n  openapi/algbra-payments-api-openapi.yml, openapi/algbra-transactions-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 61\n  by_action_class:\n    acting:\
  \ 29\n    connected: 32\n  by_consequence:\n    write: 16\n    read: 32\n    safety-critical: 1\n    physical: 12\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/partner/accounts/primary\n  method: post\n  operationId: AccountController_createPrimaryAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/accounts/virtual\n  method: post\n  operationId: AccountController_createVirtualAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/accounts\n  method: get\n  operationId: AccountController_getAllAccounts\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/accounts/{accountId}\n  method: get\n  operationId: AccountController_getAccountById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/accounts/{accountId}/balance\n  method: get\n  operationId: AccountController_getAccountBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/accounts/virtual/{accountId}\n  method: delete\n  operationId: AccountController_closeVirtualAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/automated-payments/customers/{customerId}\n  method: get\n  operationId: AutomatedPaymentController_getCustomerAutomatedPayments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/automated-payments/customers/{customerId}/{automatedPaymentId}\n  method: get\n  operationId: AutomatedPaymentController_getCustomerAutomatedPaymentById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/automated-payments/customers/{customerId}/{automatedPaymentId}\n  method: delete\n  operationId: AutomatedPaymentController_revokeCustomerAutomatedPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/partner/automated-payments/customers/{customerId}/{automatedPaymentId}/states\n  method: get\n  operationId: AutomatedPaymentController_getCustomerAutomatedPaymentStates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/automated-payments/accounts/{accountId}\n  method: get\n  operationId: AutomatedPaymentController_getAccountAutomatedPayments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/cards/external/funding/customers/{customerId}\n  method: post\n  operationId: CardFundingController_initiateCardFunding\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/compliance/due-diligence/questionnaire\n  method: get\n  operationId: DueDiligenceController_getQuestionnaire\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/compliance/due-diligence/questionnaire\n  method: post\n  operationId: DueDiligenceController_submitQuestionnaire\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/compliance/due-diligence/{prospectId}/upload-evidence/{externalEvidenceId}\n  method:\
  \ post\n  operationId: DueDiligenceController_uploadEvidence\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/compliance/due-diligence/{prospectId}/onboarding-checks\n  method: get\n  operationId: DueDiligenceController_getOnboardingChecks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/compliance/due-diligence/{prospectId}/start-onboarding-checks\n  method: post\n  operationId: DueDiligenceController_startComplianceChecks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/customers/{customerId}/accounts\n  method: get\n  operationId: CustomerController_getCustomerAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/customers/{customerId}/accounts/{accountId}\n  method: get\n  operationId: CustomerController_getCustomerAccountById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/customers/{customerId}/accounts/{accountId}/balance\n  method: get\n  operationId: CustomerController_getCustomerAccountBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/customers/{customerId}/transactions\n  method: get\n  operationId:\
  \ CustomerController_getCustomerTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/investments/product-variants\n  method: get\n  operationId: InvestmentController_getProductVariants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/investments/product-variants/{productVariantId}\n  method: get\n  operationId: InvestmentController_getProductVariant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/investments/subscriptions\n  method: get\n  operationId: InvestmentController_getSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/partner/investments/subscriptions\n  method: post\n  operationId: InvestmentController_subscribeToProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/investments/subscriptions/{subscriptionId}\n  method: get\n  operationId: InvestmentController_getSubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/investments/product-variants/{productVariantId}/returns\n  method: get\n  operationId: InvestmentController_getProductVariantReturns\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/prospects/business\n\
  \  method: get\n  operationId: BusinessProspectController_getBusinessProspects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/prospects/business\n  method: post\n  operationId: BusinessProspectController_createBusinessProspect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/prospects/business/externalReference/{externalReference}\n  method: get\n  operationId: BusinessProspectController_getBusinessProspectByExternalId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/prospects/business/{prospectId}\n  method:\
  \ patch\n  operationId: BusinessProspectController_updateBusinessProspect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/prospects/business/{prospectId}\n  method: get\n  operationId: BusinessProspectController_getBusinessProspectById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/prospects/personal\n  method: get\n  operationId: PersonalProspectController_getPersonalProspects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/prospects/personal\n  method: post\n  operationId: PersonalProspectController_createPersonalProspect\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/prospects/personal/externalReference/{externalReference}\n  method: get\n  operationId: PersonalProspectController_getPersonalProspectByExternalId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/prospects/personal/{prospectId}\n  method: patch\n  operationId: PersonalProspectController_updatePersonalProspect\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/partner/prospects/personal/{prospectId}\n  method: get\n  operationId: PersonalProspectController_getPersonalProspectById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/prospects/personal/questionnaire\n  method: get\n  operationId: PersonalProspectControllerDeprecated_getQuestionnaire\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/prospects/personal/questionnaire\n  method: post\n  operationId: PersonalProspectControllerDeprecated_submitQuestionnaire\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/prospects/personal/compliance/{prospectId}/start-checks\n\
  \  method: post\n  operationId: PersonalProspectControllerDeprecated_startComplianceChecks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/test\n  method: post\n  operationId: PartnerController_postTest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/webhook-test\n  method: post\n  operationId: PartnerController_webhookTest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/payment-simulation/customers/{customerId}/simulate-inbound-payment\n  method: post\n  operationId: PaymentSimulationController_simulateInboundPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/payment-simulation/account/simulate-inbound-payment\n  method: post\n  operationId: PaymentSimulationController_simulateInboundPaymentForAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/payment-simulation/customers/{customerId}/simulate-direct-debit-mandate\n  method: post\n  operationId: PaymentSimulationController_simulateDirectDebitMandate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/payment-simulation/customers/{customerId}/simulate-direct-debit-payment\n  method: post\n  operationId: PaymentSimulationController_simulateDirectDebitPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/payment-simulation/customers/{customerId}/simulate-direct-credit-payment\n  method: post\n  operationId: PaymentSimulationController_simulateDirectCreditPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/payments/customers/{customerId}/payments/internal\n  method: post\n  operationId: PaymentController_createInternalPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/payments/customers/{customerId}/payments/external\n  method: post\n  operationId: PaymentController_createOutboundPaymentForCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/payments/account\n  method: post\n  operationId: PaymentController_createOutboundPaymentByAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v1/partner/payments/{paymentId}\n  method: get\n  operationId: PaymentController_getPayment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/payments/external-reference/{externalReference}\n  method: get\n  operationId: PaymentController_getPaymentByExternalReference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/payments/customers/{customerId}/validate-external-counterparty\n  method: post\n  operationId: PaymentController_validateExternalCounterparty\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/partner/payments/customers/{customerId}/validate-external-counterparty\n  method: post\n  operationId: PaymentController_validateExternalCounterpartyV2\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/payments/customers/{customerId}/simulate-inbound-payment\n  method: post\n  operationId: PaymentController_simulateInboundPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/payments/account/simulate-inbound-payment\n  method: post\n  operationId: PaymentController_simulateInboundPaymentForAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/payments/customers/{customerId}/payments/return\n  method: post\n  operationId: PaymentController_createReturnTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/payments/funding/sources\n  method: get\n  operationId: PaymentFundingController_getFundingSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/payments/funding/customers/{customerId}/initiate\n  method: post\n  operationId: PaymentFundingController_initiateFunding\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/partner/transactions\n  method: get\n  operationId: TransactionController_getTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/partner/transactions/{transactionId}\n  method: get\n  operationId: TransactionController_getTransaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/algbra/agentic-access/algbra-agentic-access.yml
summary_line: 61 operations · 29 acting · 1 human-in-the-loop
tags:
- Financial Services
- Banking
- Open Banking
- PSD2
- OBIE
- United Kingdom
- Payments
- Account Information
- Fintech
- Ethical Finance
- Banking as a Service
---
