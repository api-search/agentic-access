---
acting_count: 17
action_class_counts:
  acting: 17
  connected: 41
api_specs:
- filename: pax-markets-accountservice-api-openapi.yml
  format: yaml
  label: PAX Markets Account Service API
  slug: pax-markets-accountservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pax-markets/openapi/pax-markets-accountservice-api-openapi.yml
- filename: pax-markets-compatibilityorderservice-api-openapi.yml
  format: yaml
  label: PAX Markets Compatibility Order Service API
  slug: pax-markets-compatibilityorderservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pax-markets/openapi/pax-markets-compatibilityorderservice-api-openapi.yml
- filename: pax-markets-lambda-api-openapi.yml
  format: yaml
  label: PAX Markets Lambda API
  slug: pax-markets-lambda-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pax-markets/openapi/pax-markets-lambda-api-openapi.yml
- filename: pax-markets-moneyservice-api-openapi.yml
  format: yaml
  label: PAX Markets Money Service API
  slug: pax-markets-moneyservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pax-markets/openapi/pax-markets-moneyservice-api-openapi.yml
- filename: pax-markets-orderservice-api-openapi.yml
  format: yaml
  label: PAX Markets Order Service API
  slug: pax-markets-orderservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pax-markets/openapi/pax-markets-orderservice-api-openapi.yml
- filename: pax-markets-metadata-service-api-openapi.yml
  format: yaml
  label: PAX Markets Metadata Service API
  slug: pax-markets-metadata-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pax-markets/openapi/pax-markets-metadata-service-api-openapi.yml
consequence_counts:
  physical: 10
  read: 41
  safety-critical: 1
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: PAX Markets Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/account/revoke-api-key
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/compatibility/order/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/compatibility/order/cancel-batch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/compatibility/order/submit-batch
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/money/crypto-deposits/attributes
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/money/withdraw-bank-accounts/{withdraw_bank_account_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/money/withdraw-wallets/{withdraw_wallet_id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/order/cancel-all
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/order/cancel-liquidity
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/order/submit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/order/submit-batch-omni
operation_count: 58
overview: 'PAX Markets exposes 58 API operations that an AI agent could call, of which 17 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 41 read, 6 write, 10 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PAX Markets
provider_slug: pax-markets
slug: pax-markets-agentic-access
source_filename: pax-markets-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/pax-markets-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 58\n  by_action_class:\n    acting: 17\n    connected: 41\n  by_consequence:\n    physical: 10\n    read: 41\n    write: 6\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/order/submit\n  method: post\n  operationId: OrderService_SubmitOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - trade\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/order/active\n  method: get\n  operationId: OrderService_GetActiveOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/order/{order_id}\n  method: get\n  operationId: OrderService_GetOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/order/list\n  method: get\n  operationId: OrderService_GetOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/order/cancel-liquidity\n  method: post\n  operationId: OrderService_CancelLiquidityOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - trade\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n    \
  \  purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/order/cancel-all\n  method: post\n  operationId: OrderService_CancelAllOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - trade\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/order/status-updates\n  method: get\n  operationId: OrderService_GetOrderStatusUpdates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/order/status-updates/fills/recent\n  method: get\n  operationId: OrderService_GetRecentFillOrderStatusUpdates\n  x-agentic-access:\n   \
  \ action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/order/status-updates/fills/since\n  method: get\n  operationId: OrderService_GetFillOrderStatusUpdatesSince\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/order/status-updates/by-time\n  method: get\n  operationId: OrderService_GetOrderStatusUpdatesByTime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/order/submit-batch-omni\n  method: post\n  operationId: OrderService_BatchSubmitOmniOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - trade\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n  \
  \    human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lambda/submit\n  method: post\n  operationId: LambdaService_SubmitLambda\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - trade\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lambda/cancel\n  method: post\n  operationId: LambdaService_CancelLambda\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - trade\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lambda/list\n  method: get\n  operationId: LambdaService_GetLambdas\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lambda/{lambda_id}\n  method: get\n  operationId: LambdaService_GetLambda\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lambda/active\n  method: get\n  operationId: LambdaService_GetActiveLambdas\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lambda/pending-cancels\n  method: get\n  operationId: LambdaService_GetPendingLambdaCancels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lambda/status-updates\n  method: get\n  operationId: LambdaService_GetLambdaStatusUpdates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lambda/status-updates/recent\n  method: get\n  operationId: LambdaService_GetRecentLambdaStatusUpdates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lambda/status-updates/since\n  method: get\n  operationId: LambdaService_GetLambdaStatusUpdatesSince\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/lambda/status-updates/by-time\n  method: get\n  operationId: LambdaService_GetLambdaStatusUpdatesByTime\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/get-balance\n  method: get\n  operationId: AccountService_GetBalance\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/get-balances-for-market/{market_id}\n  method: get\n  operationId: AccountService_GetBalancesForMarket\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/status\n  method: get\n  operationId: AccountService_GetAccountStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/revoke-api-key\n  method: post\n  operationId: AccountService_RevokeApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    scope:\n    - withdraw\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /v1/account/api-keys\n  method: get\n  operationId: AccountService_ListApiKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/account/list-accounts\n  method: get\n  operationId: AccountService_ListAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metadata/exchange-info\n  method: get\n  operationId: MetadataService_GetExchangeInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/money/assets/{asset}/chains\n  method: get\n  operationId: MoneyService_GetSupportedChainsForAsset\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/money/deposit-addresses\n  method: get\n  operationId: MoneyService_GetDepositAddresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/money/deposit-addresses/{asset}\n  method: get\n  operationId: MoneyService_GetDepositAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/money/crypto-deposits\n  method: get\n  operationId: MoneyService_GetCryptoDeposits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/money/crypto-deposits/attributes\n  method: post\n  operationId: MoneyService_AttributeCryptoDeposit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - trade\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/money/fiat-deposit-instructions\n  method: get\n  operationId: MoneyService_GetFiatDepositInstructions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/money/fiat-deposits\n  method: get\n  operationId: MoneyService_GetFiatDeposits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/money/withdraw-wallets\n  method: get\n  operationId: MoneyService_GetWithdrawWallets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/money/withdraw-wallets/{withdraw_wallet_id}\n\
  \  method: get\n  operationId: MoneyService_GetWithdrawWallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/money/withdraw-wallets/{withdraw_wallet_id}\n  method: delete\n  operationId: MoneyService_ArchiveWithdrawWallet\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - withdraw\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/money/withdraw-wallets-by-address/{wallet_address}\n  method: get\n  operationId: MoneyService_GetWithdrawWalletByAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/money/crypto-withdrawals\n\
  \  method: get\n  operationId: MoneyService_GetCryptoWithdrawals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/money/crypto-withdrawals\n  method: post\n  operationId: MoneyService_SubmitCryptoWithdrawal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - withdraw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/money/crypto-withdrawals/{withdrawal_id}\n  method: get\n  operationId: MoneyService_GetCryptoWithdrawal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/money/crypto-withdrawals-by-idempotency-key/{idempotency_key}\n  method: get\n  operationId: MoneyService_GetCryptoWithdrawalByIdempotencyKey\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/money/withdraw-bank-accounts\n  method: get\n  operationId: MoneyService_GetWithdrawBankAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/money/withdraw-bank-accounts/{withdraw_bank_account_id}\n  method: get\n  operationId: MoneyService_GetWithdrawBankAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/money/withdraw-bank-accounts/{withdraw_bank_account_id}\n  method: delete\n  operationId: MoneyService_ArchiveWithdrawBankAccount\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - withdraw\n    audience: null\n    token:\n      max-ttl:\
  \ 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/money/fiat-withdrawals\n  method: get\n  operationId: MoneyService_GetFiatWithdrawals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/money/fiat-withdrawals\n  method: post\n  operationId: MoneyService_SubmitFiatWithdrawal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - withdraw\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/money/fiat-withdrawals/{withdrawal_id}\n  method: get\n  operationId: MoneyService_GetFiatWithdrawal\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/money/fiat-withdrawals-by-idempotency-key/{idempotency_key}\n  method: get\n  operationId: MoneyService_GetFiatWithdrawalByIdempotencyKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/money/crypto-transfers\n  method: get\n  operationId: MoneyService_GetCryptoTransfers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/money/conversion-quotes\n  method: post\n  operationId: MoneyService_CreateConversionQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - trade\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/money/conversions\n  method: get\n  operationId: MoneyService_GetConversions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/money/conversions\n  method: post\n  operationId: MoneyService_SubmitConversion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - trade\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/money/conversions/{conversion_id}\n  method: get\n  operationId: MoneyService_GetConversion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/compatibility/order/cancel\n  method: post\n  operationId: CompatibilityOrderService_CancelOrder\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - trade\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/compatibility/order/submit-batch\n  method: post\n  operationId: CompatibilityOrderService_BatchSubmitOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - trade\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/compatibility/order/cancel-batch\n  method: post\n  operationId: CompatibilityOrderService_BatchCancelOrders\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    scope:\n    - trade\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/pax-markets/agentic-access/pax-markets-agentic-access.yml
summary_line: 58 operations · 17 acting · 1 human-in-the-loop
tags:
- Company
- Cryptocurrency
- Trading
- Exchange
- Market Data
- WebSocket
- Fintech
- Low Latency
---
