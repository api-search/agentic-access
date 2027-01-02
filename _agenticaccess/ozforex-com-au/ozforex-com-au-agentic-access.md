---
acting_count: 23
action_class_counts:
  acting: 23
  connected: 70
api_specs:
- filename: ozforex-com-au-payments-api-openapi.yml
  format: yaml
  label: OFX Payments API
  slug: payments
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-payments-api-openapi.yml
- filename: ozforex-com-au-users-api-openapi.yml
  format: yaml
  label: OFX Users API
  slug: users
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-users-api-openapi.yml
- filename: ozforex-com-au-rates-api-openapi.yml
  format: yaml
  label: OFX Rates API
  slug: rates
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-rates-api-openapi.yml
- filename: ozforex-com-au-account-access-api-openapi.yml
  format: yaml
  label: OFX Account Access API
  slug: ozforex-com-au-account-access-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-account-access-api-openapi.yml
- filename: ozforex-com-au-accounts-api-openapi.yml
  format: yaml
  label: OFX Accounts API
  slug: ozforex-com-au-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-accounts-api-openapi.yml
- filename: ozforex-com-au-balances-api-openapi.yml
  format: yaml
  label: OFX Balances API
  slug: ozforex-com-au-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-balances-api-openapi.yml
- filename: ozforex-com-au-bank-accounts-api-openapi.yml
  format: yaml
  label: OFX Bank Accounts API
  slug: ozforex-com-au-bank-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-bank-accounts-api-openapi.yml
- filename: ozforex-com-au-beneficiaries-api-openapi.yml
  format: yaml
  label: OFX Beneficiaries API
  slug: ozforex-com-au-beneficiaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-beneficiaries-api-openapi.yml
- filename: ozforex-com-au-conversions-api-openapi.yml
  format: yaml
  label: OFX Conversions API
  slug: ozforex-com-au-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-conversions-api-openapi.yml
- filename: ozforex-com-au-deals-api-openapi.yml
  format: yaml
  label: OFX Deals API
  slug: ozforex-com-au-deals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-deals-api-openapi.yml
- filename: ozforex-com-au-events-api-openapi.yml
  format: yaml
  label: OFX Events API
  slug: ozforex-com-au-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-events-api-openapi.yml
- filename: ozforex-com-au-payment-batches-api-openapi.yml
  format: yaml
  label: OFX Payment Batches API
  slug: ozforex-com-au-payment-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-payment-batches-api-openapi.yml
- filename: ozforex-com-au-quotes-api-openapi.yml
  format: yaml
  label: OFX Quotes API
  slug: ozforex-com-au-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-quotes-api-openapi.yml
- filename: ozforex-com-au-reference-api-openapi.yml
  format: yaml
  label: OFX Reference API
  slug: ozforex-com-au-reference-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-reference-api-openapi.yml
- filename: ozforex-com-au-subscriptions-api-openapi.yml
  format: yaml
  label: OFX Subscriptions API
  slug: ozforex-com-au-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-subscriptions-api-openapi.yml
- filename: ozforex-com-au-transactions-api-openapi.yml
  format: yaml
  label: OFX Transactions API
  slug: ozforex-com-au-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-transactions-api-openapi.yml
- filename: ozforex-com-au-virtual-accounts-api-openapi.yml
  format: yaml
  label: OFX Virtual Accounts API
  slug: ozforex-com-au-virtual-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-virtual-accounts-api-openapi.yml
- filename: ozforex-com-au-wallets-api-openapi.yml
  format: yaml
  label: OFX Wallets API
  slug: ozforex-com-au-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ozforex-com-au/openapi/ozforex-com-au-wallets-api-openapi.yml
consequence_counts:
  physical: 14
  read: 70
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OFX Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment-consent
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /paymentbatches
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /paymentbatches/{paymentBatchId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /paymentbatches/{paymentBatchId}/payments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /paymentbatches/{paymentBatchId}/payments/{paymentId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/beneficiaries
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /payments/beneficiaries/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /payments/beneficiaries/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/bulk
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/deals
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/deals/spot
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/quotes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /payments/quotes/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /virtualaccounts/transfers
operation_count: 93
overview: 'OFX exposes 93 API operations that an AI agent could call, of which 23 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 70 read, 9 write, and 14 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OFX
provider_slug: ozforex-com-au
slug: ozforex-com-au-agentic-access
source_filename: ozforex-com-au-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/ozforex-com-au-aisp-account-and-transaction-api-openapi.yml, openapi/ozforex-com-au-batch-payments-api-openapi.yml,\n  openapi/ozforex-com-au-ncp-beneficiaries-api-openapi.yml, openapi/ozforex-com-au-ncp-conversions-api-openapi.yml,\n  openapi/ozforex-com-au-ncp-payments-api-openapi.yml, openapi/ozforex-com-au-ncp-rates-api-openapi.yml,\n  openapi/ozforex-com-au-ncp-users-api-openapi.yml, openapi/ozforex-com-au-ncp-wallets-api-openapi.yml,\n  openapi/ozforex-com-au-ncp-webhooks-api-openapi.yml, openapi/ozforex-com-au-payments-api-openapi.yml,\n  openapi/ozforex-com-au-pisp-payment-initiation-api-openapi.yml, openapi/ozforex-com-au-rates-api-openapi.yml,\n  openapi/ozforex-com-au-users-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment.\
  \ See research/curity/agentic-governance/.\nsummary:\n  operations: 93\n  by_action_class:\n    acting: 23\n    connected: 70\n  by_consequence:\n    write: 9\n    read: 70\n    physical: 14\n  human_in_the_loop_required: 0\noperations:\n- path: /account-access-consents\n  method: post\n  operationId: CreateAccountAccessConsents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - accounts\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account-access-consents/{ConsentId}\n  method: get\n  operationId: GetAccountAccessConsentsConsentId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - accounts\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account-access-consents/{ConsentId}\n  method: delete\n  operationId:\
  \ DeleteAccountAccessConsentsConsentId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - accounts\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts\n  method: get\n  operationId: GetAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - accounts\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{AccountId}\n  method: get\n  operationId: GetAccountsAccountId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - accounts\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{AccountId}/balances\n  method: get\n  operationId: GetAccountsAccountIdBalances\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    scope:\n    - accounts\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{AccountId}/beneficiaries\n  method: get\n  operationId: GetAccountsAccountIdBeneficiaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - accounts\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{AccountId}/transactions\n  method: get\n  operationId: GetAccountsAccountIdTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - accounts\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beneficiaries\n  method: get\n  operationId: GetBeneficiaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - accounts\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paymentbatches\n  method: post\n  operationId: createPaymentBatch\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /paymentbatches\n  method: get\n  operationId: listPaymentBatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paymentbatches/{paymentBatchId}\n  method: get\n  operationId: getPaymentBatch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paymentbatches/{paymentBatchId}\n  method: patch\n  operationId: cancelPaymentBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /paymentbatches/{paymentBatchId}/payments\n  method: post\n  operationId: addPayments\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /paymentbatches/{paymentBatchId}/payments\n  method: get\n  operationId: listPayments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paymentbatches/{paymentBatchId}/payments/{paymentId}\n  method: get\n  operationId: getPayment\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /paymentbatches/{paymentBatchId}/payments/{paymentId}\n  method: patch\n  operationId: cancelPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /beneficiaries/{beneficiaryId}\n  method: get\n  operationId: getBeneficiary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beneficiaries/{beneficiaryId}\n  method: patch\n  operationId: updateBeneficiary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /beneficiaries\n  method: get\n  operationId: List Beneficiaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beneficiaries\n  method: post\n  operationId: Create Beneficiary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /beneficiaries/bank-details\n  method: get\n  operationId: getBankDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beneficiaries/search\n  method: post\n\
  \  operationId: searchBeneficiaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beneficiaries/validate\n  method: post\n  operationId: validateBeneficiary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /beneficiaries/schema\n  method: get\n  operationId: getBeneficiaryRequiredDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversions\n  method: get\n  operationId: listConversions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversions\n  method: post\n  operationId: createConversionV2\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversions/{conversionId}\n  method: get\n  operationId: getConversion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversions/rate\n  method: post\n  operationId: getConversionRate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversions/quote\n  method: post\n  operationId: createConversionQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /conversions/quote/bulk\n  method: post\n  operationId: bulkCreateConversionQuotes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversions/quote/{conversionQuoteId}\n  method: get\n  operationId: getConversionQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments\n  method: get\n  operationId: listPayments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/bulk\n  method: post\n  operationId: bulkCreatePayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/{paymentId}\n  method: get\n  operationId: getPayment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/reference/purpose-codes\n  method: get\n  operationId: getPurposeCodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/dates/{currencyPair}\n  method: get\n  operationId: getInvalidPaymentDates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/paymentTemplates\n  method: get\n  operationId:\
  \ getPaymentTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/search\n  method: post\n  operationId: SearchPayments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/quotes\n  method: post\n  operationId: validateAmount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/fees/{feeId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rates/bulk\n  method: get\n  operationId: bulkGetRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /rates\n  method: get\n  operationId: getCurrencyRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: get\n  operationId: getUsers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{userId}\n  method: get\n  operationId: getUser\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/companies\n  method: get\n  operationId: getAttachedCompanies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/validateEmail\n  method: post\n  operationId: validateEmailAddress\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/current/permissions\n  method: get\n  operationId: getCurrentUserPermissions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wallets\n  method: get\n  operationId: listWallets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /wallets\n  method: post\n  operationId: createWallet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /wallets/{walletId}\n  method: get\n  operationId: getWallet\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/events/{resourceType}\n  method: get\n  operationId: listEventsByResourceType\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscriptions\n  method: get\n  operationId: listSubscriptionsByClientId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscriptions/company\n  method: get\n  operationId: listSubscriptionsByCompanyId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/subscriptions/{resourceType}\n  method: put\n  operationId: createSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/beneficiaries\n  method: post\n  operationId: create beneficiary\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - payments\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/beneficiaries\n  method: get\n  operationId: get beneficiaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - payments\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/beneficiaries/validate\n  method: post\n  operationId: validate beneficiary\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - payments\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/beneficiaries/{id}\n  method: get\n  operationId: Get User Beneficiary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - payments\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/beneficiaries/{id}\n  method: delete\n  operationId: Delete beneficiary\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - payments\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/beneficiaries/{id}\n  method: put\n  operationId: Edit beneficiary\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    scope:\n    - payments\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/deals\n  method: get\n  operationId: Gets a list of deals filtered by dealStatus and dealType and pagination.\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - payments\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/deals\n  method: post\n  operationId: Create a deal\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - payments\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /payments/deals/process/{id}\n  method: get\n  operationId: Gets the Id of the Deal from the process with the given ID\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - payments\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/deals/{id}/beneficiaries\n  method: get\n  operationId: Get deal beneficiaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - payments\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/deals/{id}/beneficiaries/{dealBeneficiaryId}\n  method: get\n  operationId: Get deal beneficiary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - payments\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/deals/spot\n  method: post\n  operationId: create spot deal\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    scope:\n    - payments\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/deals/{id}\n  method: get\n  operationId: Get deal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - payments\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/quotes/{id}/stale\n  method: get\n  operationId: get stale quote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - payments\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/quotes/{id}\n  method: get\n  operationId: get quote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n\
  \    - payments\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/quotes/{id}\n  method: put\n  operationId: update quote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - payments\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments/quotes\n  method: post\n  operationId: create quote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - payments\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bank-accounts/template/{country}/{currency}/{accountType}\n\
  \  method: get\n  operationId: get bank accounts template\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - payments\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bank-accounts/details/{country}/{currency}/{routingType}/{routingCode}\n  method: get\n  operationId: get bank accounts details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - payments\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /virtualaccounts\n  method: get\n  operationId: get a list of virtual accounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - payments\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /virtualaccounts/{virtualAccountId}\n  method: get\n  operationId: get a virtual account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - payments\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /virtualaccounts/{virtualAccountId}/balance\n  method: get\n  operationId: get a virtual account balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - payments\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /virtualaccounts/{virtualAccountId}/reports/{reportType}\n  method: get\n  operationId: get a virtual account report PDF\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - payments\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /virtualaccounts/{virtualAccountId}/transactions\n  method: get\n  operationId: get a list of virtual account transactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - payments\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /virtualaccounts/{virtualAccountId}/transactionsWithStatementBalance\n\
  \  method: get\n  operationId: get a list of virtual account transactions with statement balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - payments\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /virtualaccounts/transfers\n  method: post\n  operationId: Initiate an interwallet transfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - payments\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /virtualaccounts/transfers/{transferId}\n  method: get\n  operationId: get an interwallet transfer state\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - payments\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /payment-reasons/{sellCurrency}\n  method: get\n  operationId: Get Payment Reasons\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - payments\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reference/countries\n  method: get\n  operationId: Get Countries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - reference\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /reference/traded-currencies\n  method: get\n  operationId: Get Currencies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - reference\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment-consent\n  method: post\n  operationId: CreatePaymentConsent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - pisp\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment-flow\n  method: get\n  operationId: GetPaymentFlow\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - pisp\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deal/{DealId}\n  method: get\n  operationId: GetDealDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - pisp\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ofxrates/{fromCurrency}/{toCurrency}/{amount}\n  method: get\n  operationId: Get Rates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ofxrates\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ofxrates\n  method:\
  \ get\n  operationId: Get Rates (using query string)\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ofxrates\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users\n  method: get\n  operationId: Get a list of all users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - users\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/{userId}\n  method: get\n  operationId: Get User for a given User Id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - users\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /users/current\n  method: get\n  operationId: Get User Current\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - users\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ozforex-com-au/agentic-access/ozforex-com-au-agentic-access.yml
summary_line: 93 operations · 23 acting
tags:
- Company
- Payments
- Foreign Exchange
- International Payments
- Money Transfer
- Currency Rates
- Open Banking
- Financial Services
- Fintech
---
