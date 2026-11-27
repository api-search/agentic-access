---
acting_count: 13
action_class_counts:
  acting: 13
  connected: 106
api_specs:
- filename: swift-payment-pre-validation-api-openapi.yml
  format: yaml
  label: Payment Pre-validation API
  slug: payment-pre-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swift/openapi/swift-payment-pre-validation-api-openapi.yml
- filename: swift-account-numbers-api-openapi.yml
  format: yaml
  label: SWIFT Account Numbers API
  slug: swift-account-numbers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swift/openapi/swift-account-numbers-api-openapi.yml
- filename: swift-bbans-api-openapi.yml
  format: yaml
  label: SWIFT BBANs API
  slug: swift-bbans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swift/openapi/swift-bbans-api-openapi.yml
- filename: swift-bics-api-openapi.yml
  format: yaml
  label: SWIFT BICs API
  slug: swift-bics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swift/openapi/swift-bics-api-openapi.yml
- filename: swift-country-codes-api-openapi.yml
  format: yaml
  label: SWIFT Country Codes API
  slug: swift-country-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swift/openapi/swift-country-codes-api-openapi.yml
- filename: swift-currency-codes-api-openapi.yml
  format: yaml
  label: SWIFT Currency Codes API
  slug: swift-currency-codes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swift/openapi/swift-currency-codes-api-openapi.yml
- filename: swift-leis-api-openapi.yml
  format: yaml
  label: SWIFT LEIs API
  slug: swift-leis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swift/openapi/swift-leis-api-openapi.yml
- filename: swift-national-ids-api-openapi.yml
  format: yaml
  label: SWIFT National IDs API
  slug: swift-national-ids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swift/openapi/swift-national-ids-api-openapi.yml
- filename: swift-ibans-api-openapi.yml
  format: yaml
  label: SWIFT IBANs API
  slug: swift-ibans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swift/openapi/swift-ibans-api-openapi.yml
- filename: swift-account-information-api-openapi.yml
  format: yaml
  label: SWIFT Account Information API
  slug: swift-account-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swift/openapi/swift-account-information-api-openapi.yml
- filename: swift-distributions-api-openapi.yml
  format: yaml
  label: SWIFT Distributions API
  slug: swift-distributions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swift/openapi/swift-distributions-api-openapi.yml
- filename: swift-fileact-api-openapi.yml
  format: yaml
  label: SWIFT Fileact API
  slug: swift-fileact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swift/openapi/swift-fileact-api-openapi.yml
- filename: swift-fin-api-openapi.yml
  format: yaml
  label: SWIFT Fin API
  slug: swift-fin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swift/openapi/swift-fin-api-openapi.yml
- filename: swift-get-changed-payment-transactions-api-openapi.yml
  format: yaml
  label: SWIFT Get Changed Payment Transactions API
  slug: swift-get-changed-payment-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swift/openapi/swift-get-changed-payment-transactions-api-openapi.yml
- filename: swift-get-payment-transaction-details-api-openapi.yml
  format: yaml
  label: SWIFT Get Payment Transaction Details API
  slug: swift-get-payment-transaction-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swift/openapi/swift-get-payment-transaction-details-api-openapi.yml
- filename: swift-iban-national-ids-api-openapi.yml
  format: yaml
  label: SWIFT Iban National IDs API
  slug: swift-iban-national-ids-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swift/openapi/swift-iban-national-ids-api-openapi.yml
- filename: swift-interact-api-openapi.yml
  format: yaml
  label: SWIFT Interact API
  slug: swift-interact-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swift/openapi/swift-interact-api-openapi.yml
- filename: swift-pmis-api-openapi.yml
  format: yaml
  label: SWIFT Pmis API
  slug: swift-pmis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swift/openapi/swift-pmis-api-openapi.yml
- filename: swift-reporting-api-openapi.yml
  format: yaml
  label: SWIFT Reporting API
  slug: swift-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swift/openapi/swift-reporting-api-openapi.yml
- filename: swift-status-confirmations-api-openapi.yml
  format: yaml
  label: SWIFT Status Confirmations API
  slug: swift-status-confirmations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/swift/openapi/swift-status-confirmations-api-openapi.yml
consequence_counts:
  physical: 8
  read: 106
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SWIFT Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /accounts/verification
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /fileact/transfers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /fileact/transfers/{transfer-id}/acks
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /fin/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /fin/messages/batch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /interact/messages
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /interact/messages/batch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /payments/{uetr}/status
operation_count: 119
overview: 'SWIFT exposes 119 API operations that an AI agent could call, of which 13 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 106 read, 5 write, and 8 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SWIFT
provider_slug: swift
slug: swift-agentic-access
source_filename: swift-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/swift-account-information-api-openapi.yml, openapi/swift-account-numbers-api-openapi.yml,\n  openapi/swift-bbans-api-openapi.yml, openapi/swift-bics-api-openapi.yml, openapi/swift-country-codes-api-openapi.yml,\n  openapi/swift-currency-codes-api-openapi.yml, openapi/swift-distributions-api-openapi.yml,\n  openapi/swift-fileact-api-openapi.yml, openapi/swift-fin-api-openapi.yml, openapi/swift-get-changed-payment-transactions-api-openapi.yml,\n  openapi/swift-get-payment-transaction-details-api-openapi.yml, openapi/swift-iban-national-ids-api-openapi.yml,\n  openapi/swift-ibans-api-openapi.yml, openapi/swift-interact-api-openapi.yml, openapi/swift-leis-api-openapi.yml,\n  openapi/swift-national-ids-api-openapi.yml, openapi/swift-payment-pre-validation-api-openapi.yml,\n  openapi/swift-pmis-api-openapi.yml, openapi/swift-reporting-api-openapi.yml, openapi/swift-status-confirmations-api-openapi.yml\ndescription: Recommended\
  \ x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 119\n  by_action_class:\n    connected: 106\n    acting: 13\n  by_consequence:\n    read: 106\n    write: 5\n    physical: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /accounts\n  method: get\n  operationId: getAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts\n  method: options\n  operationId: getAccountsFeatures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account-identification}\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n  \
  \  consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account-identification}\n  method: options\n  operationId: getAccountFeatures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account-identification}/transaction-summary\n  method: get\n  operationId: getTransactionSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account-identification}/transaction-summary\n  method: options\n  operationId: getTransactionSummaryFeatures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/account_numbers/{account_number}/validity\n  method: get\n  operationId: validateAccountNumber\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account_numbers/{account_number}/validity\n  method: get\n  operationId: getAccountNumberValidity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/bbans/{bban}/iban\n  method: get\n  operationId: getIbanForBban\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bbans/{bban}/iban\n  method: get\n  operationId: getIbanFromBban\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bbans/elements\n  method: get\n  operationId: getBbanElements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v2/bics/{bic}\n  method: get\n  operationId: getBic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/bics/{bic}/validity\n  method: get\n  operationId: validateBic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/bics/{bic}/lei\n  method: get\n  operationId: getBicLei\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/bics/{bic}/national_ids\n  method: get\n  operationId: getBicNationalIds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/bics/{bic}/reachability\n  method: get\n  operationId: getBicSepaReachability\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/bics/{bic}/ssis\n  method: get\n  operationId: getBicSsis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bics/{bic}\n  method: get\n  operationId: getBicDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bics/{bic}/validity\n  method: get\n  operationId: getBicValidity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bics/{bic}/lei\n  method: get\n  operationId: getLeiFromBic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /bics/{bic}/national_ids\n  method: get\n  operationId: getNationalIdsFromBic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bics/{bic}/reachability\n  method: get\n  operationId: getSepaReachabilityFromBic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bics/{bic}/ssis\n  method: get\n  operationId: getSsisFromBic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /bics/{bic}/connected_bic\n  method: get\n  operationId: getConnectedBic\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/country_codes/{country_code}\n  method: get\n  operationId:\
  \ getCountryCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/country_codes/{country_code}/validity\n  method: get\n  operationId: validateCountryCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /country_codes/{country_code}/validity\n  method: get\n  operationId: getCountryCodeValidity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /country_codes/{country_code}\n  method: get\n  operationId: getCountryCodeDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/currency_codes/{currency_code}\n  method: get\n  operationId: getCurrencyCode\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/currency_codes/{currency_code}/validity\n  method: get\n  operationId: validateCurrencyCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /currency_codes/{currency_code}/validity\n  method: get\n  operationId: getCurrencyCodeValidity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /currency_codes/{currency_code}\n  method: get\n  operationId: getCurrencyCodeDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /currency_codes/{currency_code}/amount_validity\n  method: get\n  operationId: getCurrencyAmountValidity\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /distributions\n  method: get\n  operationId: listDistributions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /distributions\n  method: patch\n  operationId: updateDistributions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /distributions/{id}\n  method: get\n  operationId: getDistribution\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /distributions/{id}/acks\n  method: post\n  operationId: ackDistribution\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /distributions/{id}/naks\n  method: post\n  operationId: nakDistribution\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fileact/transfers\n  method: post\n  operationId: sendFileActMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /fileact/transfers/{transfer-id}/acks\n  method: post\n  operationId: completeFileActMessageUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fileact/messages/{distribution-id}\n  method: post\n  operationId: downloadFileActMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fileact/transmission-reports\n  method: get\n  operationId: downloadFileActTransmissionReports\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fileact/transmission-reports/{distribution-id}\n  method: get\n  operationId: downloadFileActTransmissionReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fileact/delivery-reports\n  method: get\n  operationId: downloadFileActDeliveryReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fileact/delivery-reports/{distribution-id}\n  method: get\n  operationId: downloadFileActDeliveryReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fileact/archives/{distribution-id}\n  method: post\n  operationId: downloadFileActArchive\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fileact/exports\n  method: get\n  operationId: downloadFileActExports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fileact/exports/{distribution-id}\n  method: get\n  operationId: downloadFileActExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fin/messages/batch\n  method: post\n  operationId: sendBatchFinMessages\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fin/messages\n  method: post\n  operationId: sendFinMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /fin/messages\n  method: get\n  operationId: downloadFinMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fin/messages/{distribution-id}\n  method: get\n  operationId: downloadFinMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /fin/transmission-reports\n  method: get\n  operationId: downloadFinTransmissionReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fin/transmission-reports/{distribution-id}\n  method: get\n  operationId: downloadFinTransmissionReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fin/delivery-reports\n  method: get\n  operationId: downloadFinDeliveryReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fin/delivery-reports/{distribution-id}\n  method: get\n  operationId: downloadFinDeliveryReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fin/delivery-notifications\n\
  \  method: get\n  operationId: downloadFinDeliveryNotifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fin/delivery-notifications/{distribution-id}\n  method: get\n  operationId: downloadFinDeliveryNotification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fin/archives\n  method: get\n  operationId: downloadFinArchives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fin/archives/{distribution-id}\n  method: get\n  operationId: downloadFinArchive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fin/exports\n  method: get\n  operationId: downloadFinExports\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fin/exports/{distribution-id}\n  method: get\n  operationId: downloadFinExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/changed/transactions\n  method: get\n  operationId: getChangedPaymentTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/{uetr}/transactions\n  method: get\n  operationId: getPaymentTransactionDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /iban_national_ids/{iban_national_id}/bic\n  method: get\n  operationId: getBicFromIbanNationalId\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/ibans/{iban}\n  method: get\n  operationId: getIban\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/ibans/{iban}/validity\n  method: get\n  operationId: validateIban\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/ibans/{iban}/bic\n  method: get\n  operationId: getBicForIban\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/iban_national_ids/{iban_national_id}/bic\n  method: get\n  operationId: getBicForIbanNationalId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /ibans/{iban}/validity\n  method: get\n  operationId: getIbanValidity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ibans/{iban}/bic\n  method: get\n  operationId: getBicFromIban\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ibans/{iban}\n  method: get\n  operationId: getIbanDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ibans\n  method: get\n  operationId: ibanConstructor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interact/messages/batch\n  method: post\n  operationId: sendBatchInterActMessages\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /interact/messages\n  method: post\n  operationId: sendInterActMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /interact/messages\n  method: get\n  operationId: downloadInterActMessages\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interact/messages/{distribution-id}\n\
  \  method: get\n  operationId: downloadInterActMessage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interact/transmission-reports\n  method: get\n  operationId: downloadInterActTransmissionReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interact/transmission-reports/{distribution-id}\n  method: get\n  operationId: downloadInterActTransmissionReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interact/delivery-reports\n  method: get\n  operationId: downloadInterActDeliveryReports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interact/delivery-reports/{distribution-id}\n\
  \  method: get\n  operationId: downloadInterActDeliveryReport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interact/delivery-notifications\n  method: get\n  operationId: downloadInterActDeliveryNotifications\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interact/delivery-notifications/{distribution-id}\n  method: get\n  operationId: downloadInterActDeliveryNotification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interact/archives\n  method: get\n  operationId: downloadInterActArchives\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interact/archives/{distribution-id}\n\
  \  method: get\n  operationId: downloadInterActArchive\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interact/exports\n  method: get\n  operationId: downloadInterActExports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /interact/exports/{distribution-id}\n  method: get\n  operationId: downloadInterActExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/leis/{lei}\n  method: get\n  operationId: getLei\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/leis/{lei}/validity\n  method: get\n  operationId: validateLei\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/leis/{lei}/bic\n  method: get\n  operationId: getBicForLei\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leis/{lei}/bic\n  method: get\n  operationId: getBicFromLei\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leis/{lei}/validity\n  method: get\n  operationId: getLeiValidity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /leis/{lei}\n  method: get\n  operationId: getLeiDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/national_ids/{national_id}\n\
  \  method: get\n  operationId: getNationalId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/national_ids/{national_id}/validity\n  method: get\n  operationId: validateNationalId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/national_ids/{national_id}/bics\n  method: get\n  operationId: getBicsForNationalId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /national_ids/{national_id}\n  method: get\n  operationId: getNationalIdDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /national_ids/{national_id}/validity\n  method: get\n  operationId: getNationalIdValidity\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /national_ids/{national_id}/bics\n  method: get\n  operationId: getBicsFromNationalId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/verification\n  method: post\n  operationId: verifyBeneficiaryAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/data-provider\n  method: post\n  operationId: getDataProviderIdentityValidationStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment/account-format\n  method: post\n  operationId: getAccountFormatValidationStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment/financial-institution-identity\n  method: post\n  operationId: getFinancialInstitutionIdentityValidationStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment/purpose-code\n  method: post\n  operationId: getPaymentPurposeCodeValidationStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment/payment-purpose\n  method: post\n  operationId: getPaymentPurposeValidationStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment/category-purpose\n  method: post\n  operationId: getCategoryPurposeValidationStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment/amount\n  method: post\n  operationId: getAmountValidationStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment/eligibility-check\n  method: post\n  operationId: getEligibilityCheckStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment/payment-instruction\n  method: post\n  operationId: getPaymentInstructionValidation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /pmis/participants\n  method: get\n  operationId: getPmiParticipants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pmis/participants/{participant_record_id}\n  method: get\n  operationId: getPmiParticipantDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pmis/{service_id}/structure\n  method: get\n  operationId: getPmiParticipantStructure\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pmis/{service_id}\n  method: get\n  operationId: getPmiDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pmis\n  method:\
  \ get\n  operationId: getPmis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account-identification}/statement-lines\n  method: get\n  operationId: getStatementLines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account-identification}/statement-lines\n  method: options\n  operationId: getStatementLinesFeatures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account-identification}/statements\n  method: get\n  operationId: getAccountStatement\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account-identification}/statements\n\
  \  method: options\n  operationId: getAccountStatementFeatures\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/{uetr}/status\n  method: put\n  operationId: statusConfirmations\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/swift/agentic-access/swift-agentic-access.yml
summary_line: 119 operations · 13 acting
tags:
- Banking
- Cross-Border Payments
- Financial Messaging
- Financial Services
- GPI
- ISO 20022
- Payments
- SWIFT
---
