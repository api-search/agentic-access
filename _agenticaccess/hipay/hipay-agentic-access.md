---
acting_count: 21
action_class_counts:
  acting: 21
  connected: 30
api_specs:
- filename: hipay-balance-api-openapi.yml
  format: yaml
  label: HiPay Balance API
  slug: hipay-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-balance-api-openapi.yml
- filename: hipay-bank-info-api-openapi.yml
  format: yaml
  label: HiPay Bank Info API
  slug: hipay-bank-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-bank-info-api-openapi.yml
- filename: hipay-captcha-generation-api-openapi.yml
  format: yaml
  label: HiPay Captcha Generation API
  slug: hipay-captcha-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-captcha-generation-api-openapi.yml
- filename: hipay-connector-api-openapi.yml
  format: yaml
  label: HiPay Connector API
  slug: hipay-connector-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-connector-api-openapi.yml
- filename: hipay-constants-api-openapi.yml
  format: yaml
  label: HiPay Constants API
  slug: hipay-constants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-constants-api-openapi.yml
- filename: hipay-identification-api-openapi.yml
  format: yaml
  label: HiPay Identification API
  slug: hipay-identification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-identification-api-openapi.yml
- filename: hipay-invoice-api-openapi.yml
  format: yaml
  label: HiPay Invoice API
  slug: hipay-invoice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-invoice-api-openapi.yml
- filename: hipay-maintenance-api-openapi.yml
  format: yaml
  label: HiPay Maintenance API
  slug: hipay-maintenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-maintenance-api-openapi.yml
- filename: hipay-merchant-group-api-openapi.yml
  format: yaml
  label: HiPay Merchant Group API
  slug: hipay-merchant-group-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-merchant-group-api-openapi.yml
- filename: hipay-order-api-openapi.yml
  format: yaml
  label: HiPay Order API
  slug: hipay-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-order-api-openapi.yml
- filename: hipay-payments-api-openapi.yml
  format: yaml
  label: HiPay Payments API
  slug: hipay-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-payments-api-openapi.yml
- filename: hipay-routing-api-openapi.yml
  format: yaml
  label: HiPay Routing API
  slug: hipay-routing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-routing-api-openapi.yml
- filename: hipay-sessions-api-openapi.yml
  format: yaml
  label: HiPay Sessions API
  slug: hipay-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-sessions-api-openapi.yml
- filename: hipay-settlement-api-openapi.yml
  format: yaml
  label: HiPay Settlement API
  slug: hipay-settlement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-settlement-api-openapi.yml
- filename: hipay-tokenization-api-openapi.yml
  format: yaml
  label: HiPay Tokenization API
  slug: hipay-tokenization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-tokenization-api-openapi.yml
- filename: hipay-transaction-api-openapi.yml
  format: yaml
  label: HiPay Transaction API
  slug: hipay-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-transaction-api-openapi.yml
- filename: hipay-transfer-api-openapi.yml
  format: yaml
  label: HiPay Transfer API
  slug: hipay-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-transfer-api-openapi.yml
- filename: hipay-ubo-api-openapi.yml
  format: yaml
  label: HiPay Ubo API
  slug: hipay-ubo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-ubo-api-openapi.yml
- filename: hipay-user-account-api-openapi.yml
  format: yaml
  label: HiPay User Account API
  slug: hipay-user-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-user-account-api-openapi.yml
- filename: hipay-withdrawal-api-openapi.yml
  format: yaml
  label: HiPay Withdrawal API
  slug: hipay-withdrawal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hipay/openapi/hipay-withdrawal-api-openapi.yml
consequence_counts:
  physical: 5
  read: 30
  write: 16
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: HiPay Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /transfer.{_format}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/applepay/paymentSession
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/connector/order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/hpayment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/order
operation_count: 51
overview: 'HiPay exposes 51 API operations that an AI agent could call, of which 21 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 30 read, 16 write, and 5 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: HiPay
provider_slug: hipay
slug: hipay-agentic-access
source_filename: hipay-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/hipay-balance-api-openapi.yml, openapi/hipay-bank-info-api-openapi.yml, openapi/hipay-captcha-generation-api-openapi.yml,\n  openapi/hipay-connector-api-openapi.yml, openapi/hipay-constants-api-openapi.yml, openapi/hipay-identification-api-openapi.yml,\n  openapi/hipay-invoice-api-openapi.yml, openapi/hipay-maintenance-api-openapi.yml, openapi/hipay-merchant-group-api-openapi.yml,\n  openapi/hipay-order-api-openapi.yml, openapi/hipay-payments-api-openapi.yml, openapi/hipay-routing-api-openapi.yml,\n  openapi/hipay-sessions-api-openapi.yml, openapi/hipay-settlement-api-openapi.yml, openapi/hipay-tokenization-api-openapi.yml,\n  openapi/hipay-transaction-api-openapi.yml, openapi/hipay-transfer-api-openapi.yml, openapi/hipay-ubo-api-openapi.yml,\n  openapi/hipay-user-account-api-openapi.yml, openapi/hipay-withdrawal-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically\
  \ from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 51\n  by_action_class:\n    connected: 30\n    acting: 21\n  by_consequence:\n    read: 30\n    write: 16\n    physical: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /user-account/balance.{_format}\n  method: get\n  operationId: get_user-account_balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user-account/bank-info.{_format}\n  method: post\n  operationId: post_user-account_bank-info\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user-account/bank-info/{locale}.{_format}\n\
  \  method: get\n  operationId: get_user-account_bank-info_locale\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/captcha.{_format}\n  method: get\n  operationId: get_Captcha-generation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connector/healthcheck\n  method: get\n  operationId: healthcheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/bank-info-fields/{country}/{locale}.{_format}\n  method: get\n  operationId: getToolsBankInfoFieldsByCountryByLocale}{Format\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/business-lines/{locale}.{_format}\n\
  \  method: get\n  operationId: getToolsBusinessLinesByLocale}{Format\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/locale/codes.{_format}\n  method: get\n  operationId: getToolsLocaleCodes{Format}\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/locale/countries/{locale}.{_format}\n  method: get\n  operationId: getToolsLocaleCountriesByLocale}{Format\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/locale/currencies/{locale}.{_format}\n  method: get\n  operationId: getToolsLocaleCurrenciesByLocale}{Format\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /tools/locale/timezones.{_format}\n  method: get\n  operationId: getToolsLocaleTimezones{Format}\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/website-topics/{business_line_id}/{locale}.{_format}\n  method: get\n  operationId: getToolsWebsiteTopicsByBusinessLineIdByLocale}{Format\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /identification.{_format}\n  method: get\n  operationId: get_Identification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /identification.{_format}\n  method: post\n  operationId: post_Identification\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n   \
  \   max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /marketplace/invoice.{_format}\n  method: get\n  operationId: getMarketplaceInvoice{Format}\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /marketplace/invoice/{reference}.{_format}\n  method: get\n  operationId: getMarketplaceInvoiceByReference}{Format\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/maintenance/transaction/{transaction_reference}\n  method: post\n  operationId: performMaintenanceOperation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /merchant-group/{merchant_group_code}.{_format}\n  method: get\n  operationId: getMerchantGroupByMerchantGroupCode}{Format\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /merchant-group/{merchant_group_code}/count.{_format}\n  method: get\n  operationId: getMerchantGroupByMerchantGroupCodeCount{Format}\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/order/{orderid}\n  method: get\n  operationId: get_api_order_consultation_public\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/connector/order\n  method: post\n  operationId: postOrder\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/order\n  method: post\n  operationId: requestNewOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/hpayment\n  method: post\n  operationId: generatePage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v3/routes/available-payment-products\n  method: get\n  operationId: get_api_routing_available_payment_products_public\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/applepay/paymentSession\n  method: post\n  operationId: createPaymentSession\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /settlement\n  method: get\n  operationId: getSettlements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /settlement/{id}\n  method:\
  \ get\n  operationId: getSettlementItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /settlement/{id}/raw{ext}\n  method: get\n  operationId: getSettlementRaw\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /create\n  method: post\n  operationId: createToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{token}\n  method: get\n  operationId: lookupToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: delete\n  operationId:\
  \ deleteToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /update\n  method: post\n  operationId: updateToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/transaction/{transaction_reference}\n  method: get\n  operationId: get_api_transaction_consultation_public\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/transactions/{type}/{value}\n  method: get\n  operationId: get_api_transaction_consultations_by_type_public\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transaction/{transaction_reference}\n  method: get\n  operationId: getTransactionByReference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transaction\n  method: get\n  operationId: getTransactionsByReference\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transaction.{_format}\n  method: get\n  operationId: getTransaction{Format}\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transaction/{id}.{_format}\n  method: get\n  operationId: getTransactionById}{Format\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transfer.{_format}\n  method: post\n  operationId: post_transfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ubo.{_format}\n  method: post\n  operationId: post_Ubo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ubo/{id}.{_format}\n  method: delete\n  operationId: delete_ubo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ubo/legal-representative.{_format}\n  method: post\n  operationId: post_Ubo-legal-representative\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ubo/ubo-statement.{_format}\n  method: delete\n  operationId: delete_ubo-statement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ubo/ubo-statement.{_format}\n  method: get\n\
  \  operationId: get_ubo-statement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ubo/ubo-statement.{_format}\n  method: post\n  operationId: post_ubo-statement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user-account.{_format}\n  method: get\n  operationId: get_user-account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /user-account.{_format}\n  method: patch\n  operationId: patch_User-account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user-account.{_format}\n  method: post\n  operationId: post_user-account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user-account/sub-account.{_format}\n  method: post\n  operationId: post_user-account_sub-account\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /user-account/is-available.{_format}\n  method: post\n  operationId: post_user-account_is-available\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /withdrawal.{_format}\n  method: post\n  operationId: post_withdrawal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/hipay/agentic-access/hipay-agentic-access.yml
summary_line: 51 operations · 21 acting
tags:
- Payments
- Fintech
- Europe
- Omnichannel
- Point-of-Sale
- Fraud Prevention
- Tokenization
- Marketplace
---
