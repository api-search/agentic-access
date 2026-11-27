---
acting_count: 32
action_class_counts:
  acting: 32
  connected: 24
api_specs:
- filename: coinmate-account-api-openapi.yml
  format: yaml
  label: Coinmate Account API
  slug: coinmate-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinmate/openapi/coinmate-account-api-openapi.yml
- filename: coinmate-bitcoin-api-openapi.yml
  format: yaml
  label: Coinmate Bitcoin API
  slug: coinmate-bitcoin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinmate/openapi/coinmate-bitcoin-api-openapi.yml
- filename: coinmate-cardano-api-openapi.yml
  format: yaml
  label: Coinmate Cardano API
  slug: coinmate-cardano-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinmate/openapi/coinmate-cardano-api-openapi.yml
- filename: coinmate-currencies-api-openapi.yml
  format: yaml
  label: Coinmate Currencies API
  slug: coinmate-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinmate/openapi/coinmate-currencies-api-openapi.yml
- filename: coinmate-ethereum-api-openapi.yml
  format: yaml
  label: Coinmate Ethereum API
  slug: coinmate-ethereum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinmate/openapi/coinmate-ethereum-api-openapi.yml
- filename: coinmate-fiat-api-openapi.yml
  format: yaml
  label: Coinmate FIAT API
  slug: coinmate-fiat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinmate/openapi/coinmate-fiat-api-openapi.yml
- filename: coinmate-history-api-openapi.yml
  format: yaml
  label: Coinmate History API
  slug: coinmate-history-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinmate/openapi/coinmate-history-api-openapi.yml
- filename: coinmate-litecoin-api-openapi.yml
  format: yaml
  label: Coinmate Litecoin API
  slug: coinmate-litecoin-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinmate/openapi/coinmate-litecoin-api-openapi.yml
- filename: coinmate-market-data-api-openapi.yml
  format: yaml
  label: Coinmate Market Data API
  slug: coinmate-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinmate/openapi/coinmate-market-data-api-openapi.yml
- filename: coinmate-orders-api-openapi.yml
  format: yaml
  label: Coinmate Orders API
  slug: coinmate-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinmate/openapi/coinmate-orders-api-openapi.yml
- filename: coinmate-ripple-api-openapi.yml
  format: yaml
  label: Coinmate Ripple API
  slug: coinmate-ripple-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinmate/openapi/coinmate-ripple-api-openapi.yml
- filename: coinmate-solana-api-openapi.yml
  format: yaml
  label: Coinmate Solana API
  slug: coinmate-solana-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinmate/openapi/coinmate-solana-api-openapi.yml
- filename: coinmate-system-api-openapi.yml
  format: yaml
  label: Coinmate System API
  slug: coinmate-system-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinmate/openapi/coinmate-system-api-openapi.yml
- filename: coinmate-virtual-currency-api-openapi.yml
  format: yaml
  label: Coinmate Virtual Currency API
  slug: coinmate-virtual-currency-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/coinmate/openapi/coinmate-virtual-currency-api-openapi.yml
consequence_counts:
  physical: 32
  read: 24
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Coinmate Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /accounts/transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /adaDepositAddresses
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /adaWithdrawal
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /bankWireWithdrawal
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /bitcoinDepositAddresses
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /bitcoinWithdrawal
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /buyInstant
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /buyLimit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cancelAllOpenOrders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cancelOrder
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cancelOrderWithInfo
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /ethereumDepositAddresses
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /ethereumWithdrawal
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /lightningDeposit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /lightningWithdraw
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /litecoinDepositAddresses
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /litecoinWithdrawal
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /replaceByBuyInstant
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /replaceByBuyLimit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /replaceBySellInstant
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /replaceBySellLimit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /rippleDepositAddresses
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /rippleWithdrawal
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /sellInstant
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /sellLimit
operation_count: 56
overview: 'Coinmate exposes 56 API operations that an AI agent could call, of which 32 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 24 read and 32 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Coinmate
provider_slug: coinmate
slug: coinmate-agentic-access
source_filename: coinmate-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-16'\nmethod: generated\nsource: openapi/coinmate-trading.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 56\n  by_action_class:\n    acting: 32\n    connected: 24\n  by_consequence:\n    physical: 32\n    read: 24\n  human_in_the_loop_required: 0\noperations:\n- path: /withdrawVirtualCurrency\n  method: post\n  operationId: withdrawVirtualCurrency\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /virtualCurrencyDepositAddresses\n\
  \  method: post\n  operationId: getVirtualCurrencyDepositAddresses\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /unconfirmedVirtualCurrencyDeposits\n  method: post\n  operationId: getUnconfirmedVirtualCurrencyDeposits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /unconfirmedSolDeposits\n  method: post\n  operationId: getUnconfirmedSolDeposits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /unconfirmedRippleDeposits\n  method: post\n  operationId: getUnconfirmedRippleDeposits\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /unconfirmedLitecoinDeposits\n  method: post\n  operationId: getUnconfirmedLitecoinDeposits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /unconfirmedEthereumDeposits\n  method: post\n  operationId: getUnconfirmedEthereumDeposits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /unconfirmedBitcoinDeposits\n  method: post\n  operationId: getUnconfirmedBitcoinDeposits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /unconfirmedAdaDeposits\n  method: post\n  operationId: getUnconfirmedAdaDeposits\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transfer\n  method: post\n  operationId: getTransfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transferHistory\n  method: post\n  operationId: getTransferHistory\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transactionHistory\n  method: post\n  operationId: getTransactionHistory\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /traderFees\n  method: post\n  operationId: getTraderFees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tradeHistory\n  method: post\n  operationId: getTradeHistory\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solWithdrawal\n  method: post\n  operationId: withdrawSol\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solDepositAddresses\n  method: post\n  operationId: getSolDepositAddresses\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sellLimit\n  method: post\n  operationId: sellLimit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sellInstant\n  method: post\n  operationId:\
  \ sellInstant\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rippleWithdrawal\n  method: post\n  operationId: withdrawRipple\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /rippleDepositAddresses\n  method: post\n  operationId: getRippleDepositAddresses\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /replaceBySellLimit\n  method: post\n  operationId: replaceBySellLimit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /replaceBySellInstant\n  method: post\n  operationId: replaceBySellInstant\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /replaceByBuyLimit\n  method: post\n  operationId: replaceByBuyLimit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /replaceByBuyInstant\n  method: post\n  operationId: replaceByBuyInstant\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /order\n  method: post\n  operationId: getOrderByClientOrderId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /orderHistory\n  method: post\n  operationId: getOrderHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orderById\n  method: post\n  operationId: getOrderById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openOrders\n  method: post\n  operationId: getOpenOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /litecoinWithdrawal\n  method: post\n  operationId: withdrawLitecoin\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /litecoinDepositAddresses\n  method: post\n  operationId: getLitecoinDepositAddresses\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lightningWithdraw\n  method: post\n  operationId: withdrawLightning\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /lightningDeposit\n  method: post\n  operationId: createLightningDeposit\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ethereumWithdrawal\n  method: post\n  operationId: withdrawEthereum\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ethereumDepositAddresses\n  method: post\n  operationId: getEthereumDepositAddresses\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /currencies\n  method: post\n  operationId: getCurrencies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cancelOrder\n  method: post\n  operationId: cancelOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cancelOrderWithInfo\n  method: post\n  operationId: cancelOrderWithInfo\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cancelAllOpenOrders\n  method: post\n  operationId: cancelAllOpenOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /buyLimit\n  method: post\n  operationId: buyLimit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /buyInstant\n  method: post\n  operationId: buyInstant\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bitcoinWithdrawal\n  method: post\n  operationId: withdrawBitcoin\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bitcoinWithdrawalFees\n  method: post\n  operationId: getBitcoinWithdrawalFees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /bitcoinDepositAddresses\n  method: post\n  operationId: getBitcoinDepositAddresses\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /bankWireWithdrawal\n  method: post\n  operationId: bankWireWithdrawal\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /balances\n  method: post\n  operationId: getBalances\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /adaWithdrawal\n  method: post\n  operationId: withdrawAda\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /adaDepositAddresses\n  method: post\n  operationId: getAdaDepositAddresses\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /accounts/transfer\n  method: post\n  operationId: transferBetweenAccounts\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transactions\n  method: get\n  operationId: getTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tradingPairs\n  method: get\n  operationId: getTradingPairs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ticker\n  method: get\n  operationId: getTicker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickerAll\n  method: get\n  operationId: getTickerAll\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /system/time\n  method: get\n  operationId: getServerTime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products\n  method: get\n  operationId: getProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orderBook\n  method: get\n  operationId: getOrderBook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts\n  method: get\n  operationId: getAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/coinmate/agentic-access/coinmate-agentic-access.yml
summary_line: 56 operations · 32 acting
tags:
- Cryptocurrency Exchange
- Trading Platform
- Recurring Buy
- Premium Trading
- Czech Market
---
