---
acting_count: 61
action_class_counts:
  acting: 61
  connected: 43
api_specs:
- filename: chimoney-account-api-openapi.yml
  format: yaml
  label: Chimoney Account API
  slug: chimoney-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-account-api-openapi.yml
- filename: chimoney-info-api-openapi.yml
  format: yaml
  label: Chimoney Info API
  slug: chimoney-info-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-info-api-openapi.yml
- filename: chimoney-interledger-api-openapi.yml
  format: yaml
  label: Chimoney Interledger API
  slug: chimoney-interledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-interledger-api-openapi.yml
- filename: chimoney-multicurrency-wallets-api-openapi.yml
  format: yaml
  label: Chimoney MultiCurrency Wallets API
  slug: chimoney-multicurrency-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-multicurrency-wallets-api-openapi.yml
- filename: chimoney-payments-api-openapi.yml
  format: yaml
  label: Chimoney Payments API
  slug: chimoney-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-payments-api-openapi.yml
- filename: chimoney-payouts-api-openapi.yml
  format: yaml
  label: Chimoney Payouts API
  slug: chimoney-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-payouts-api-openapi.yml
- filename: chimoney-redeem-api-openapi.yml
  format: yaml
  label: Chimoney Redeem API
  slug: chimoney-redeem-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-redeem-api-openapi.yml
- filename: chimoney-wallet-api-openapi.yml
  format: yaml
  label: Chimoney Wallet API
  slug: chimoney-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-wallet-api-openapi.yml
- filename: chimoney-agents-api-openapi.yml
  format: yaml
  label: Chimoney Agents API
  slug: chimoney-agents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-agents-api-openapi.yml
- filename: chimoney-ai-api-openapi.yml
  format: yaml
  label: Chimoney AI API
  slug: chimoney-ai-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-ai-api-openapi.yml
- filename: chimoney-beneficiary-api-openapi.yml
  format: yaml
  label: Chimoney Beneficiary API
  slug: chimoney-beneficiary-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-beneficiary-api-openapi.yml
- filename: chimoney-pass-through-api-openapi.yml
  format: yaml
  label: Chimoney Pass Through API
  slug: chimoney-pass-through-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-pass-through-api-openapi.yml
- filename: chimoney-passport-api-openapi.yml
  format: yaml
  label: Chimoney Passport API
  slug: chimoney-passport-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-passport-api-openapi.yml
- filename: chimoney-sub-account-api-openapi.yml
  format: yaml
  label: Chimoney Sub Account API
  slug: chimoney-sub-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chimoney/openapi/chimoney-sub-account-api-openapi.yml
consequence_counts:
  physical: 28
  read: 43
  write: 33
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Chimoney Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0.2.4/accounts/transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0.2.4/ai/invoice/generate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0.2.4/beneficiary/preview
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0.2.4/multicurrency-wallets/transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0.2.4/multicurrency-wallets/transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0.2.4/multicurrency-wallets/transfer/quote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0.2.4/pass-through/payment-attempt
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0.2.4/payment/initiate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0.2.4/payment/simulate
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0.2.4/payment/simulate-funding
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0.2.4/payment/simulate-interac-funding
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0.2.4/payment/verify
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0.2.4/payouts/airtime
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0.2.4/payouts/bank
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0.2.4/payouts/bills/ca
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0.2.4/payouts/chimoney
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0.2.4/payouts/gift-card
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0.2.4/payouts/initiate-chimoney
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0.2.4/payouts/interac
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0.2.4/payouts/interledger-wallet-address
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0.2.4/payouts/interledger-wallet-address
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0.2.4/payouts/mobile-money
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0.2.4/payouts/process
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0.2.4/payouts/spei
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0.2.4/payouts/status
operation_count: 104
overview: 'Chimoney exposes 104 API operations that an AI agent could call, of which 61 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 43 read, 33 write, and 28 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Chimoney
provider_slug: chimoney
slug: chimoney-agentic-access
source_filename: chimoney-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/chimoney-account-api-openapi.yml, openapi/chimoney-agents-api-openapi.yml, openapi/chimoney-ai-api-openapi.yml,\n  openapi/chimoney-beneficiary-api-openapi.yml, openapi/chimoney-info-api-openapi.yml, openapi/chimoney-interledger-api-openapi.yml,\n  openapi/chimoney-multicurrency-wallets-api-openapi.yml, openapi/chimoney-pass-through-api-openapi.yml,\n  openapi/chimoney-passport-api-openapi.yml, openapi/chimoney-payments-api-openapi.yml, openapi/chimoney-payouts-api-openapi.yml,\n  openapi/chimoney-redeem-api-openapi.yml, openapi/chimoney-sub-account-api-openapi.yml, openapi/chimoney-wallet-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 104\n  by_action_class:\n    connected:\
  \ 43\n    acting: 61\n  by_consequence:\n    read: 43\n    physical: 28\n    write: 33\n  human_in_the_loop_required: 0\noperations:\n- path: /v0.2.4/accounts/issue-id-transactions\n  method: post\n  operationId: postV024AccountsIssueIdTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/accounts/public-profile\n  method: post\n  operationId: postV024AccountsPublicProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/accounts/transactions\n  method: post\n  operationId: postV024AccountsTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/accounts/transaction\n  method: post\n  operationId: postV024AccountsTransaction\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/accounts/transfer\n  method: post\n  operationId: postV024AccountsTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/accounts/delete-unpaid-transaction\n  method: delete\n  operationId: deleteV024AccountsDeleteUnpaidTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/accounts/capabilities\n  method:\
  \ get\n  operationId: getV024AccountsCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/accounts/issue-wallet-address\n  method: post\n  operationId: postV024AccountsIssueWalletAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/accounts/claim-reward\n  method: post\n  operationId: postV024AccountsClaimReward\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/agents/create\n  method:\
  \ post\n  operationId: postV024AgentsCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/agents/list\n  method: get\n  operationId: getV024AgentsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/agents/get\n  method: get\n  operationId: getV024AgentsGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/agents/update-policies\n  method: patch\n  operationId: patchV024AgentsUpdatePolicies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n  \
  \    max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/agents/suspend\n  method: post\n  operationId: postV024AgentsSuspend\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/agents/reactivate\n  method: post\n  operationId: postV024AgentsReactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/agents/update\n  method: patch\n  operationId: patchV024AgentsUpdate\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/agents/api-key\n  method: get\n  operationId: getV024AgentsApiKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/agents/api-key\n  method: post\n  operationId: postV024AgentsApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/agents/transactions\n  method: post\n  operationId: postV024AgentsTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/agents/fund\n  method: post\n  operationId: postV024AgentsFund\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/agents/capabilities-limits\n  method: get\n  operationId: getV024AgentsCapabilitiesLimits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/ai/invoice/generate\n  method: post\n  operationId: postV024AiInvoiceGenerate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/beneficiary\n  method: post\n  operationId: postV024Beneficiary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/beneficiary\n  method: get\n  operationId: getV024Beneficiary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/beneficiary/bank\n  method: post\n  operationId: postV024BeneficiaryBank\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/beneficiary/preview\n  method: post\n  operationId: postV024BeneficiaryPreview\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/info/airtime-countries\n  method: get\n  operationId: getV024InfoAirtimeCountries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/info/country-states-regions\n  method: get\n  operationId: getV024InfoCountryStatesRegions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/info/assets\n\
  \  method: get\n  operationId: getV024InfoAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/info/country-banks\n  method: get\n  operationId: getV024InfoCountryBanks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/info/bank-branches\n  method: get\n  operationId: getV024InfoBankBranches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/info/bank-search\n  method: get\n  operationId: getV024InfoBankSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/info/exchange-rates\n  method: get\n  operationId: getV024InfoExchangeRates\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/info/local-amount-in-usd\n  method: get\n  operationId: getV024InfoLocalAmountInUsd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/info/convert/local-amount-to-usd\n  method: get\n  operationId: getV024InfoConvertLocalAmountToUsd\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/info/usd-amount-in-local\n  method: get\n  operationId: getV024InfoUsdAmountInLocal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/info/convert/usd-to-local-amount\n  method: get\n  operationId: getV024InfoConvertUsdToLocalAmount\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/info/mobile-money-codes\n  method: get\n  operationId: getV024InfoMobileMoneyCodes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2/info/verify-bank-account-number\n  method: post\n  operationId: postV02InfoVerifyBankAccountNumber\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/info/communities/verify-code\n  method: post\n  operationId: postV024InfoCommunitiesVerifyCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/info/bill-merchants/ca\n  method: post\n  operationId: postV024InfoBillMerchantsCa\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/info/beneficiary-rules/{countryCode}\n  method: get\n  operationId: getV024InfoBeneficiaryRulesByCountryCode\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/info/identification-types\n  method: get\n  operationId: getV024InfoIdentificationTypes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/info/fee-estimate\n  method: post\n  operationId:\
  \ postV024InfoFeeEstimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/info/kyc-states\n  method: get\n  operationId: getV024InfoKycStates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/sub-account/create\n  method: post\n  operationId: postV024SubAccountCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/payouts/interledger-wallet-address\n  method: post\n  operationId: postV024PayoutsInterledgerWalletAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/multicurrency-wallets/transfer\n  method: post\n  operationId: postV024MulticurrencyWalletsTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/accounts/public-profile\n  method: post\n  operationId: postV024AccountsPublicProfile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/accounts/issue-wallet-address\n  method: post\n  operationId: postV024AccountsIssueWalletAddress\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/multicurrency-wallets/create\n  method: post\n  operationId: postV024MulticurrencyWalletsCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/multicurrency-wallets/update\n  method: post\n  operationId: postV024MulticurrencyWalletsUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/multicurrency-wallets/get\n  method: get\n  operationId: getV024MulticurrencyWalletsGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/multicurrency-wallets/list\n  method: get\n  operationId: getV024MulticurrencyWalletsList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/multicurrency-wallets/transfer/quote\n  method: post\n  operationId: postV024MulticurrencyWalletsTransferQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v0.2.4/multicurrency-wallets/transfer\n  method: post\n  operationId: postV024MulticurrencyWalletsTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/multicurrency-wallets/request\n  method: post\n  operationId: postV024MulticurrencyWalletsRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/multicurrency-wallets/bank-account\n  method: post\n  operationId: postV024MulticurrencyWalletsBankAccount\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/pass-through/payment-attempt\n  method: post\n  operationId: postV024PassThroughPaymentAttempt\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/pass-through/status\n  method: post\n  operationId: postV024PassThroughStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/pass-through/history\n  method: post\n  operationId:\
  \ postV024PassThroughHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/pass-through/search\n  method: post\n  operationId: postV024PassThroughSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/pass-through/ledger-history\n  method: post\n  operationId: postV024PassThroughLedgerHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/passport\n  method: post\n  operationId: postV024Passport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v0.2.4/payment/initiate\n  method: post\n  operationId: postV024PaymentInitiate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/payment/verify\n  method: post\n  operationId: postV024PaymentVerify\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/payment/simulate\n  method: post\n  operationId: postV024PaymentSimulate\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/payment/simulate-interac-funding\n  method: post\n  operationId: postV024PaymentSimulateInteracFunding\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/payment/simulate-funding\n  method: post\n  operationId: postV024PaymentSimulateFunding\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/payouts/airtime\n  method: post\n  operationId: postV024PayoutsAirtime\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/payouts/bank\n  method: post\n  operationId: postV024PayoutsBank\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v0.2.4/payouts/chimoney\n  method: post\n  operationId: postV024PayoutsChimoney\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/payouts/wallet\n  method: post\n  operationId: postV024PayoutsWallet\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/payouts/interledger-wallet-address\n  method: post\n  operationId: postV024PayoutsInterledgerWalletAddress\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/payouts/gift-card\n  method: post\n  operationId: postV024PayoutsGiftCard\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/payouts/mobile-money\n  method: post\n  operationId: postV024PayoutsMobileMoney\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/payouts/interac\n  method: post\n  operationId: postV024PayoutsInterac\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/payouts/spei\n  method: post\n  operationId: postV024PayoutsSpei\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/payouts/status\n\
  \  method: post\n  operationId: postV024PayoutsStatus\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/payouts/process\n  method: post\n  operationId: postV024PayoutsProcess\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/payouts/initiate-chimoney\n  method: post\n  operationId: postV024PayoutsInitiateChimoney\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/payouts/bills/ca\n  method: post\n  operationId: postV024PayoutsBillsCa\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/redeem/any\n  method: post\n  operationId: postV024RedeemAny\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v0.2.4/redeem/airtime\n  method: post\n  operationId: postV024RedeemAirtime\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/redeem/chimoney\n  method: post\n  operationId: postV024RedeemChimoney\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/redeem/gift-card\n  method: post\n  operationId: postV024RedeemGiftCard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/redeem/mobile-money\n  method: post\n  operationId: postV024RedeemMobileMoney\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/sub-account/create\n  method: post\n  operationId: postV024SubAccountCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/sub-account/update\n  method: post\n  operationId: postV024SubAccountUpdate\n  x-agentic-access:\n    action-class: acting\n  \
  \  consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/sub-account/delete\n  method: delete\n  operationId: deleteV024SubAccountDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/sub-account/get\n  method: get\n  operationId: getV024SubAccountGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/sub-account/get-by-email\n  method: get\n  operationId: getV024SubAccountGetByEmail\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/sub-account/list\n  method: get\n  operationId: getV024SubAccountList\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/sub-account/community/create\n  method: post\n  operationId: postV024SubAccountCommunityCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/sub-account/community/update\n  method: post\n  operationId: postV024SubAccountCommunityUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0.2.4/sub-account/community/members\n  method: get\n  operationId: getV024SubAccountCommunityMembers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0.2.4/sub-account/onboarding/send-otp\n  method: post\n  operationId: postV024SubAccountOnboardingSendOtp\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (33 KB total) ---\n# Full source: https://artifacts.apis.io/chimoney/agentic-access/chimoney-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/chimoney/agentic-access/chimoney-agentic-access.yml
summary_line: 104 operations · 61 acting
tags:
- Payouts
- Disbursements
- Payments
- Africa
- Global Payouts
- Wallets
- Multi-Currency
- Gift Cards
- Mobile Money
- Fintech
---
