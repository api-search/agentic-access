---
acting_count: 76
action_class_counts:
  acting: 76
  connected: 59
api_specs:
- filename: fin-authentication-api-openapi.yml
  format: yaml
  label: Fin.com Authentication API (Orchestration)
  slug: fin-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-authentication-api-openapi.yml
- filename: fin-balances-api-openapi.yml
  format: yaml
  label: Fin.com Balances API (Orchestration)
  slug: fin-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-balances-api-openapi.yml
- filename: fin-beneficiaries-api-openapi.yml
  format: yaml
  label: Fin.com Beneficiaries API (v4)
  slug: fin-beneficiaries-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-beneficiaries-api-openapi.yml
- filename: fin-catalogue-api-openapi.yml
  format: yaml
  label: Fin.com Catalogue API (Orchestration)
  slug: fin-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-catalogue-api-openapi.yml
- filename: fin-customers-api-openapi.yml
  format: yaml
  label: Fin.com Customers API (v4)
  slug: fin-customers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-customers-api-openapi.yml
- filename: fin-transactions-api-openapi.yml
  format: yaml
  label: Fin.com Transactions API (Orchestration)
  slug: fin-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-transactions-api-openapi.yml
- filename: fin-virtual-accounts-api-openapi.yml
  format: yaml
  label: Fin.com Virtual Accounts API (Orchestration)
  slug: fin-virtual-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-virtual-accounts-api-openapi.yml
- filename: fin-webhooks-api-openapi.yml
  format: yaml
  label: Fin.com Webhooks API (Orchestration)
  slug: fin-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-webhooks-api-openapi.yml
- filename: fin-accounts-api-openapi.yml
  format: yaml
  label: Fin.com Accounts API (v4)
  slug: fin-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-accounts-api-openapi.yml
- filename: fin-audit-log-api-openapi.yml
  format: yaml
  label: Fin.com Audit log API (v4)
  slug: fin-audit-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-audit-log-api-openapi.yml
- filename: fin-crypto-orchestration-api-openapi.yml
  format: yaml
  label: Fin.com Crypto Orchestration API
  slug: fin-crypto-orchestration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-crypto-orchestration-api-openapi.yml
- filename: fin-events-api-openapi.yml
  format: yaml
  label: Fin.com Events API (v4)
  slug: fin-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-events-api-openapi.yml
- filename: fin-fees-fx-rates-api-openapi.yml
  format: yaml
  label: Fin.com Fees & FX Rates API (Orchestration)
  slug: fin-fees-fx-rates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-fees-fx-rates-api-openapi.yml
- filename: fin-funding-wallets-and-withdrawals-api-openapi.yml
  format: yaml
  label: Fin.com Funding wallets and withdrawals API (v4)
  slug: fin-funding-wallets-and-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-funding-wallets-and-withdrawals-api-openapi.yml
- filename: fin-organisation-api-openapi.yml
  format: yaml
  label: Fin.com Organisation API (v4)
  slug: fin-organisation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-organisation-api-openapi.yml
- filename: fin-requests-for-information-api-openapi.yml
  format: yaml
  label: Fin.com Requests for information API (v4)
  slug: fin-requests-for-information-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-requests-for-information-api-openapi.yml
- filename: fin-sandbox-money-api-openapi.yml
  format: yaml
  label: Fin.com Sandbox money API (v4)
  slug: fin-sandbox-money-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-sandbox-money-api-openapi.yml
- filename: fin-transfers-api-openapi.yml
  format: yaml
  label: Fin.com Transfers API (v4)
  slug: fin-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-transfers-api-openapi.yml
- filename: fin-usdc-wallets-and-balances-api-openapi.yml
  format: yaml
  label: Fin.com USDC wallets and balances API (v4)
  slug: fin-usdc-wallets-and-balances-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-usdc-wallets-and-balances-api-openapi.yml
- filename: fin-verification-api-openapi.yml
  format: yaml
  label: Fin.com Verification API (v4)
  slug: fin-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-verification-api-openapi.yml
- filename: fin-webhook-endpoints-api-openapi.yml
  format: yaml
  label: Fin.com Webhook endpoints API (v4)
  slug: fin-webhook-endpoints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fin/openapi/fin-webhook-endpoints-api-openapi.yml
consequence_counts:
  physical: 29
  read: 59
  write: 47
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fin.com Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/batch/transactions/commit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/transactions/transfer-payout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/transactions/transfer-payout/settle
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/transit/payment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/transit/quote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/transactions/transfer-payout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/transactions/transfer-payout/settle
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/batch/transactions/commit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/transactions/transfer-payout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v3/transactions/transfer-payout/settle
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v4/customers/{id}/people/{person_id}/verification/answers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v4/customers/{id}/people/{person_id}/verification/details
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v4/customers/{id}/people/{person_id}/verification/documents
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v4/customers/{id}/verification/answers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v4/customers/{id}/verification/details
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v4/customers/{id}/verification/documents
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v4/customers/{id}/verification/selfie
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v4/customers/{id}/wallet
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v4/requests_for_information/{id}/items/{position}/submit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v4/sandbox/customers/{id}/deposits
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v4/sandbox/deposits
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v4/sandbox/transfers/{id}/complete
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v4/sandbox/transfers/{id}/fail
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v4/sandbox/transfers/{id}/return
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v4/transfers
operation_count: 135
overview: 'Fin.com exposes 135 API operations that an AI agent could call, of which 76 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 59 read, 47 write, and 29 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fin.com
provider_slug: fin
slug: fin-agentic-access
source_filename: fin-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/fin-accounts-api-openapi.yml, openapi/fin-audit-log-api-openapi.yml, openapi/fin-authentication-api-openapi.yml,\n  openapi/fin-balances-api-openapi.yml, openapi/fin-beneficiaries-api-openapi.yml, openapi/fin-catalogue-api-openapi.yml,\n  openapi/fin-com-beneficiaries-api-openapi.yml, openapi/fin-com-customers-api-openapi.yml,\n  openapi/fin-crypto-orchestration-api-openapi.yml, openapi/fin-customers-api-openapi.yml, openapi/fin-events-api-openapi.yml,\n  openapi/fin-fees-fx-rates-api-openapi.yml, openapi/fin-funding-wallets-and-withdrawals-api-openapi.yml,\n  openapi/fin-organisation-api-openapi.yml, openapi/fin-requests-for-information-api-openapi.yml,\n  openapi/fin-sandbox-money-api-openapi.yml, openapi/fin-transactions-api-openapi.yml, openapi/fin-transfers-api-openapi.yml,\n  openapi/fin-usdc-wallets-and-balances-api-openapi.yml, openapi/fin-verification-api-openapi.yml,\n  openapi/fin-virtual-accounts-api-openapi.yml,\
  \ openapi/fin-webhook-endpoints-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 135\n  by_action_class:\n    connected: 59\n    acting: 76\n  by_consequence:\n    read: 59\n    write: 47\n    physical: 29\n  human_in_the_loop_required: 0\noperations:\n- path: /v4/accounts\n  method: get\n  operationId: listAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/accounts/{id}\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/customers/{id}/accounts\n  method: get\n  operationId: listCustomerAccounts\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/customers/{id}/accounts\n  method: post\n  operationId: createCustomerAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/audit-log\n  method: get\n  operationId: listAuditLog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/oauth/token\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/oauth/refresh-token\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/wallet/balances\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/customers/{id}/beneficiaries\n  method: get\n  operationId: listBeneficiaries\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/customers/{id}/beneficiaries\n  method: post\n  operationId: addBeneficiary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/customers/{id}/beneficiaries/{beneficiary_id}\n  method: get\n  operationId: getBeneficiary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/customers/{id}/beneficiaries/{beneficiary_id}\n  method: patch\n  operationId: setBeneficiaryHolderType\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/customers/{id}/beneficiaries/{beneficiary_id}\n  method: delete\n  operationId: removeBeneficiary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/beneficiaries/{id}\n  method: get\n  operationId: getBeneficiaryById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/occupations\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/source-of-funds\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/source-of-wealth\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/purposes\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/countries\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/countries/{country_code}/subdivisions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transaction-purposes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/beneficiaries/countries\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/beneficiaries/methods\n  method: get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/beneficiaries/methods/{method_id}/branches\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/beneficiaries\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/beneficiaries/{beneficiary_id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v2/beneficiaries\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/customers/{customer_id}/beneficiaries\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/beneficiaries/details\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/beneficiaries\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/beneficiaries/{beneficiary_id}/documents\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/customers\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/customers/{customer_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/customers/{customer_id}\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/customers/{customer_id}/capabilities\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/customers/required-documents\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/customers/individual\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/customers/business\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/customers/upload\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/customers/{customer_id}/individual/attach\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/customers/{customer_id}/business/attach\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/customers/{customer_id}/associated-parties/individual/attach\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transit/payment\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transit/payment/{payment_id}\n  method:\
  \ get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transit/quote\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/customers\n  method: get\n  operationId: listCustomers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/customers\n  method: post\n  operationId: createCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/customers/{id}\n  method: get\n  operationId: getCustomer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/customers/{id}\n  method: patch\n  operationId: updateCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/customers/{id}\n  method: delete\n  operationId: deleteCustomer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v4/customers/{id}/people\n  method: get\n  operationId: listCustomerPeople\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/customers/{id}/links\n  method: post\n  operationId: createCustomerLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/customers/{id}/people/{person_id}/links\n  method: post\n  operationId: createCustomerPersonLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /v4/customers/{id}/start_again\n  method: post\n  operationId: startCustomerAgain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/events/{id}\n  method: get\n  operationId: getEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/events/{id}/redeliver\n  method: post\n  operationId: redeliverEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fx-rate\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fee-calculation\n  method: post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/funding_wallets\n  method: get\n  operationId: listFundingWallets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/funding_wallets\n  method: post\n  operationId: addFundingWallet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/funding_wallets/{id}\n  method: delete\n  operationId: removeFundingWallet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/withdrawals\n  method: post\n  operationId: createWithdrawal\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/organisation\n  method: get\n  operationId: getOrganisation\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/organisation/capabilities\n  method: get\n  operationId: getCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/requests_for_information\n  method: get\n  operationId: listRequestsForInformation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/requests_for_information/{id}\n  method: get\n  operationId: getRequestForInformation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/requests_for_information/{id}/items/{position}\n  method: get\n  operationId: getRequestForInformationItem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/requests_for_information/{id}/items/{position}/answer\n  method: post\n  operationId: answerRequestForInformationItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/requests_for_information/{id}/items/{position}/files\n  method: post\n  operationId: addRequestForInformationFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/requests_for_information/{id}/items/{position}/submit\n  method: post\n  operationId: submitRequestForInformationItem\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/sandbox/test_funds\n  method: get\n  operationId: getSandboxTestFunds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/sandbox/deposits\n  method: post\n  operationId: simulateWalletDeposit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/sandbox/customers/{id}/deposits\n\
  \  method: post\n  operationId: simulateCustomerDeposit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/sandbox/transfers/{id}/complete\n  method: post\n  operationId: completeTransferInSandbox\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/sandbox/transfers/{id}/fail\n  method: post\n  operationId: failTransferInSandbox\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/sandbox/transfers/{id}/return\n  method: post\n  operationId: returnTransferInSandbox\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/transactions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/transactions\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/transactions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/transactions\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/beneficiaries/{beneficiary_id}/transactions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transactions/transfer-payout\n  method: post\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/transactions/transfer-payout\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/transactions/transfer-payout\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transactions/transfer-payout/settle\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/transactions/transfer-payout/settle\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/transactions/transfer-payout/settle\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/transactions/transfer-payout/{transfer_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/batch/transactions/commit\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/batch/transactions/commit\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/batch/transactions/commit/{batch_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v3/transactions/quote\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/transactions/quote\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v3/transactions/{transaction_id}\n  method: get\n  operationId: getTransactionByIdV3\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/transactions/{transaction_id}\n  method: get\n  operationId: getTransactionByIdV2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/transfers\n  method: get\n  operationId: listTransfers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/transfers\n  method: post\n  operationId: createTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n \
  \   token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/transfers/{id}\n  method: get\n  operationId: getTransfer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/transfers/{id}/cancel\n  method: post\n  operationId: cancelTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/transfers/{id}/tag\n  method: post\n  operationId: tagTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n   \
  \ subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/wallet\n  method: post\n  operationId: retryWallet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/customers/{id}/balance\n  method: get\n  operationId: getCustomerBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v4/customers/{id}/wallet\n  method: post\n  operationId: turnOnCustomerWallet\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/customers/{id}/virtual_accounts\n  method: get\n  operationId: listVirtualAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/customers/{id}/virtual_accounts\n  method: post\n  operationId: openVirtualAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/customers/{id}/virtual_accounts/{virtual_account_id}\n  method: get\n  operationId: getVirtualAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v4/customers/{id}/virtual_accounts/{virtual_account_id}\n  method: patch\n  operationId: changeVirtualAccountNetwork\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v4/customers/{id}/verification\n  method: get\n  operationId: getCustomerVerification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\n\n# --- truncated\
  \ at 32 KB (40 KB total) ---\n# Full source: https://artifacts.apis.io/fin/agentic-access/fin-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/fin/agentic-access/fin-agentic-access.yml
summary_line: 135 operations · 76 acting
tags:
- Company
- Payments
- Cross-Border Payments
- Stablecoins
- Fintech
- Money Movement
- Foreign Exchange
- Virtual Accounts
- Cryptocurrency
---
