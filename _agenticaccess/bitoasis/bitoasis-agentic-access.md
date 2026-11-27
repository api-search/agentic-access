---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 35
api_specs:
- filename: bitoasis-market-data-api-openapi.yml
  format: yaml
  label: BitOasis Market Data API
  slug: bitoasis-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitoasis/openapi/bitoasis-market-data-api-openapi.yml
- filename: bitoasis-accounts-api-openapi.yml
  format: yaml
  label: BitOasis Accounts API
  slug: bitoasis-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitoasis/openapi/bitoasis-accounts-api-openapi.yml
- filename: bitoasis-banks-api-openapi.yml
  format: yaml
  label: BitOasis Banks API
  slug: bitoasis-banks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitoasis/openapi/bitoasis-banks-api-openapi.yml
- filename: bitoasis-deposit-api-openapi.yml
  format: yaml
  label: BitOasis Deposit API
  slug: bitoasis-deposit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitoasis/openapi/bitoasis-deposit-api-openapi.yml
- filename: bitoasis-error-responses-api-openapi.yml
  format: yaml
  label: BitOasis Error responses API
  slug: bitoasis-error-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitoasis/openapi/bitoasis-error-responses-api-openapi.yml
- filename: bitoasis-order-api-openapi.yml
  format: yaml
  label: BitOasis Order API
  slug: bitoasis-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitoasis/openapi/bitoasis-order-api-openapi.yml
- filename: bitoasis-withdrawal-api-openapi.yml
  format: yaml
  label: BitOasis Withdrawal API
  slug: bitoasis-withdrawal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/bitoasis/openapi/bitoasis-withdrawal-api-openapi.yml
consequence_counts:
  physical: 6
  read: 35
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: BitOasis Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /exchange/cancel-order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /exchange/cancel-order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /exchange/coin-deposit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /exchange/coin-deposit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /exchange/order
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /exchange/order
operation_count: 47
overview: 'BitOasis exposes 47 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 35 read, 6 write, and 6 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: BitOasis
provider_slug: bitoasis
slug: bitoasis-agentic-access
source_filename: bitoasis-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/bitoasis-account-api-openapi.yml, openapi/bitoasis-accounts-api-openapi.yml,\n  openapi/bitoasis-banks-api-openapi.yml, openapi/bitoasis-coin-deposits-api-openapi.yml, openapi/bitoasis-coin-withdrawals-api-openapi.yml,\n  openapi/bitoasis-deposit-api-openapi.yml, openapi/bitoasis-error-responses-api-openapi.yml,\n  openapi/bitoasis-fiat-deposits-api-openapi.yml, openapi/bitoasis-fiat-withdrawals-api-openapi.yml,\n  openapi/bitoasis-market-data-api-openapi.yml, openapi/bitoasis-order-api-openapi.yml, openapi/bitoasis-orders-api-openapi.yml,\n  openapi/bitoasis-withdrawal-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 47\n  by_action_class:\n    connected: 35\n    acting:\
  \ 12\n  by_consequence:\n    read: 35\n    physical: 6\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /exchange/balances\n  method: get\n  operationId: getBalances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/banks\n  method: get\n  operationId: getBanks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/balances\n  method: get\n  operationId: Balanceslist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/banks\n  method: get\n  operationId: Bankslist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/coin-deposits/{currency}\n\
  \  method: get\n  operationId: getCoinDeposits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/coin-deposit/{deposit_id}\n  method: get\n  operationId: getCoinDeposit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/coin-deposit\n  method: post\n  operationId: newCoinDepositAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exchange/coin-withdrawals/{currency}\n  method: get\n  operationId: getCoinWithdrawals\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/coin-withdrawal/{withdrawal_id}\n  method: get\n  operationId: getCoinWithdrawal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/coin-withdrawal\n  method: post\n  operationId: newCoinWithdrawal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exchange/coin-withdrawal-fees\n  method: get\n  operationId: getCoinWithdrawalFees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/coin-deposits/{currency}\n  method: get\n\
  \  operationId: CoindepositHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/coin-deposit/{id}\n  method: get\n  operationId: Coindepositdetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/coin-deposit\n  method: post\n  operationId: Newcoindeposit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exchange/fiat-deposits\n  method: get\n  operationId: Fiatdepositlist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/fiat-deposit/{id}\n  method: get\n  operationId: Fiatdepositdetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /error-400\n  method: get\n  operationId: 400Invalidorrequiredparameter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /error-401\n  method: get\n  operationId: 401Unauthorizedrequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /error-403\n  method: get\n  operationId: 403Forbiddenrequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /error-404\n  method: get\n  operationId: 404Contentnotfound\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /error-503\n  method: get\n  operationId: 503Applicationexception\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/fiat-deposits\n  method: get\n  operationId: getFiatDeposits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/fiat-deposit/{deposit_id}\n  method: get\n  operationId: getFiatDeposit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/fiat-withdrawals\n  method: get\n  operationId: getFiatWithdrawals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/fiat-withdrawal/{withdrawal_id}\n  method: get\n  operationId: getFiatWithdrawal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/fiat-withdrawal/{withdrawal_id}\n  method: delete\n  operationId: cancelFiatWithdrawal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exchange/fiat-withdrawal\n  method: post\n  operationId: newFiatWithdrawal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /exchange/markets\n  method: get\n  operationId: getMarkets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/ticker/{pair}\n  method: get\n  operationId: getTicker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/order-book/{pair}\n  method: get\n  operationId: getOrderBook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/trades/{pair}\n  method: get\n  operationId: getTrades\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/orders/{pair}\n  method: get\n  operationId:\
  \ Orderlist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/order/{id}\n  method: get\n  operationId: Orderdetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/order\n  method: post\n  operationId: Neworder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exchange/cancel-order\n  method: post\n  operationId: Cancelorder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n\
  \      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exchange/orders/{pair}\n  method: get\n  operationId: getOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/order/{order_id}\n  method: get\n  operationId: getOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/order\n  method: post\n  operationId: placeOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /exchange/cancel-order\n  method: post\n  operationId: cancelOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exchange/coin-withdrawals/{currency}\n  method: get\n  operationId: Coinwithdrawallist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/coin-withdrawal/{id}\n  method: get\n  operationId: Coinwithdrawaldetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/coin-withdrawal\n  method: post\n  operationId: Newcoinwithdrawal\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exchange/fiat-withdrawals\n  method: get\n  operationId: Fiatwithdrawallist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/fiat-withdrawal\n  method: post\n  operationId: postExchangeFiatWithdrawal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exchange/fiat-withdrawal/{id}\n  method: get\n  operationId: Fiatwithdrawaldetail\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /exchange/fiat-withdrawal/{id}\n  method: delete\n  operationId: deleteExchangeFiatWithdrawalById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /exchange/coin-withdrawal-fees\n  method: get\n  operationId: Coinwithdrawalfees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/bitoasis/agentic-access/bitoasis-agentic-access.yml
summary_line: 47 operations · 12 acting
tags:
- Company
- Cryptocurrency
- Exchange
- Trading
- Digital Assets
- Bitcoin
- MENA
- Fintech
- MCP
---
