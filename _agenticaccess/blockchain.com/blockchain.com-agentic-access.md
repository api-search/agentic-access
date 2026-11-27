---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 61
api_specs:
- filename: blockchain.com-nft-market-api-swagger.json
  format: json
  label: Blockchain.com NFT Market API
  slug: blockchaincom-nft-market-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockchain.com/openapi/_original/blockchain.com-nft-market-api-swagger.json
- filename: blockchain.com-eligibility-api-openapi.yml
  format: yaml
  label: Blockchain.com Eligibility API
  slug: blockchain.com-eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockchain.com/openapi/blockchain.com-eligibility-api-openapi.yml
- filename: blockchain.com-nft-api-openapi.yml
  format: yaml
  label: Blockchain.com Nft API
  slug: blockchain.com-nft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockchain.com/openapi/blockchain.com-nft-api-openapi.yml
- filename: blockchain.com-nft-v2-api-openapi.yml
  format: yaml
  label: Blockchain.com Nft V2 API
  slug: blockchain.com-nft-v2-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockchain.com/openapi/blockchain.com-nft-v2-api-openapi.yml
- filename: blockchain.com-orders-api-openapi.yml
  format: yaml
  label: Blockchain.com Orders API
  slug: blockchain.com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockchain.com/openapi/blockchain.com-orders-api-openapi.yml
- filename: blockchain.com-payments-api-openapi.yml
  format: yaml
  label: Blockchain.com Payments API
  slug: blockchain.com-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockchain.com/openapi/blockchain.com-payments-api-openapi.yml
- filename: blockchain.com-public-api-openapi.yml
  format: yaml
  label: Blockchain.com Public API
  slug: blockchain.com-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockchain.com/openapi/blockchain.com-public-api-openapi.yml
- filename: blockchain.com-quote-api-openapi.yml
  format: yaml
  label: Blockchain.com Quote API
  slug: blockchain.com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockchain.com/openapi/blockchain.com-quote-api-openapi.yml
- filename: blockchain.com-trading-api-openapi.yml
  format: yaml
  label: Blockchain.com Trading API
  slug: blockchain.com-trading-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockchain.com/openapi/blockchain.com-trading-api-openapi.yml
- filename: blockchain.com-unauthenticated-api-openapi.yml
  format: yaml
  label: Blockchain.com Unauthenticated API
  slug: blockchain.com-unauthenticated-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockchain.com/openapi/blockchain.com-unauthenticated-api-openapi.yml
- filename: blockchain-com-asyncapi.yml
  format: yaml
  label: Blockchain.com WebSocket APIs
  slug: blockchaincom-websocket-apis
  spec_type: AsyncAPI
  url: https://artifacts.apis.io/blockchain.com/asyncapi/blockchain-com-asyncapi.yml
- filename: blockchain.com-addresses-api-openapi.yml
  format: yaml
  label: Blockchain.com Addresses API
  slug: blockchain.com-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockchain.com/openapi/blockchain.com-addresses-api-openapi.yml
- filename: blockchain.com-blocks-api-openapi.yml
  format: yaml
  label: Blockchain.com Blocks API
  slug: blockchain.com-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockchain.com/openapi/blockchain.com-blocks-api-openapi.yml
- filename: blockchain.com-charts-api-openapi.yml
  format: yaml
  label: Blockchain.com Charts API
  slug: blockchain.com-charts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockchain.com/openapi/blockchain.com-charts-api-openapi.yml
- filename: blockchain.com-market-data-api-openapi.yml
  format: yaml
  label: Blockchain.com Market Data API
  slug: blockchain.com-market-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockchain.com/openapi/blockchain.com-market-data-api-openapi.yml
- filename: blockchain.com-network-api-openapi.yml
  format: yaml
  label: Blockchain.com Network API
  slug: blockchain.com-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockchain.com/openapi/blockchain.com-network-api-openapi.yml
- filename: blockchain.com-pools-api-openapi.yml
  format: yaml
  label: Blockchain.com Pools API
  slug: blockchain.com-pools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockchain.com/openapi/blockchain.com-pools-api-openapi.yml
- filename: blockchain.com-stats-api-openapi.yml
  format: yaml
  label: Blockchain.com Stats API
  slug: blockchain.com-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockchain.com/openapi/blockchain.com-stats-api-openapi.yml
- filename: blockchain.com-transactions-api-openapi.yml
  format: yaml
  label: Blockchain.com Transactions API
  slug: blockchain.com-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/blockchain.com/openapi/blockchain.com-transactions-api-openapi.yml
consequence_counts:
  physical: 5
  read: 61
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Blockchain.com Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /deposits/{currency}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /orders/{orderId}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /withdrawals
operation_count: 66
overview: 'Blockchain.com exposes 66 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 61 read and 5 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Blockchain.com
provider_slug: blockchain.com
slug: blockchain.com-agentic-access
source_filename: blockchain.com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/blockchain.com-addresses-api-openapi.yml, openapi/blockchain.com-blocks-api-openapi.yml,\n  openapi/blockchain.com-charts-api-openapi.yml, openapi/blockchain.com-eligibility-api-openapi.yml,\n  openapi/blockchain.com-market-data-api-openapi.yml, openapi/blockchain.com-network-api-openapi.yml,\n  openapi/blockchain.com-nft-api-openapi.yml, openapi/blockchain.com-nft-v2-api-openapi.yml,\n  openapi/blockchain.com-orders-api-openapi.yml, openapi/blockchain.com-payments-api-openapi.yml,\n  openapi/blockchain.com-pools-api-openapi.yml, openapi/blockchain.com-public-api-openapi.yml,\n  openapi/blockchain.com-quote-api-openapi.yml, openapi/blockchain.com-stats-api-openapi.yml,\n  openapi/blockchain.com-trading-api-openapi.yml, openapi/blockchain.com-transactions-api-openapi.yml,\n  openapi/blockchain.com-unauthenticated-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically\
  \ from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 66\n  by_action_class:\n    connected: 61\n    acting: 5\n  by_consequence:\n    read: 61\n    physical: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /rawaddr/{bitcoin_address}\n  method: get\n  operationId: getAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /multiaddr\n  method: get\n  operationId: getMultiAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /unspent\n  method: get\n  operationId: getUnspentOutputs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /rawblock/{block_hash}\n  method: get\n  operationId: getBlock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /block-height/{block_height}\n  method: get\n  operationId: getBlocksByHeight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /latestblock\n  method: get\n  operationId: getLatestBlock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /charts/{chartName}\n  method: get\n  operationId: getChart\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/currencies\n  method: get\n  operationId: GetCurrencies\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/regions\n  method: get\n  operationId: GetRegions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/payment-methods\n  method: get\n  operationId: GetPaymentMethods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ticker\n  method: get\n  operationId: getTicker\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tobtc\n  method: get\n  operationId: convertToBtc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /symbols\n  method: get\n  operationId: listSymbols\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /symbols/{symbol}\n  method: get\n  operationId: getSymbol\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickers\n  method: get\n  operationId: listTickers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickers/{symbol}\n  method: get\n  operationId: getTickersBySymbol\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /l2/{symbol}\n  method: get\n  operationId: getL2OrderBook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /l3/{symbol}\n  method: get\n  operationId: getL3OrderBook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /q/getdifficulty\n  method: get\n  operationId: getDifficulty\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /q/getblockcount\n  method: get\n  operationId: getBlockCount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /q/latesthash\n  method: get\n  operationId: getLatestHash\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /q/bcperblock\n  method: get\n  operationId: getBcPerBlock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /q/totalbc\n  method: get\n  operationId: getTotalBc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /q/probability\n  method: get\n  operationId: getProbability\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /q/hashestowin\n  method: get\n  operationId: getHashesToWin\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /q/nextretarget\n  method: get\n  operationId: getNextRetarget\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /q/avgtxsize\n  method: get\n  operationId: getAverageTxSize\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /q/avgtxvalue\n  method: get\n  operationId: getAverageTxValue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /q/interval\n  method: get\n  operationId: getBlockInterval\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /q/eta\n  method: get\n  operationId: getEta\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /q/avgtxnumber\n  method: get\n  operationId: getAverageTxNumber\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /public/nft/account_assets/{owner_address}\n  method: get\n  operationId: getPublicNftAccountAssetsByOwnerAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/nft/v2/asset/{network}/{contract_address}/{token_id}\n  method: get\n  operationId: getPublicNftV2AssetByNetworkByContractAddressByTokenId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/nft/v2/account_assets/{owner_address}\n  method: get\n  operationId: getPublicNftV2AccountAssetsByOwnerAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orders\n  method: get\n  operationId: ListOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orders/{id}\n  method: get\n  operationId: GetOrderById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts\n  method: get\n  operationId: getAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /accounts/{account}/{currency}\n  method: get\n  operationId: getAccountByTypeAndCurrency\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deposits/{currency}\n  method: post\n  operationId: getDepositAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /deposits\n  method: get\n  operationId: getDeposits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /deposits/{depositId}\n  method: get\n  operationId: getDepositById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /whitelist\n  method: get\n  operationId: getWhitelist\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /whitelist/{currency}\n  method: get\n  operationId: getWhitelistByCurrency\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /withdrawals\n  method: get\n  operationId: getWithdrawals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /withdrawals\n  method: post\n  operationId: createWithdrawal\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /withdrawals/{withdrawalId}\n  method: get\n  operationId: getWithdrawalById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pools\n  method: get\n  operationId: getPools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/nft/account_assets/{owner_address}/\n  method: get\n  operationId: getPublicNftAccountAssetsByOwnerAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/nft/v2/account_assets/{owner_address}/\n  method: get\n  operationId: getPublicNftV2AccountAssetsByOwnerAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/nft/v2/asset/{network}/{contract_address}/{token_id}/\n  method: get\n  operationId: getPublicNftV2AssetByNetworkByContractAddressByTokenId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quote/buy\n  method: get\n  operationId: GetQuoteBuy\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fees\n  method: get\n  operationId: getFees\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders\n  method: get\n  operationId: getOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders\n  method: post\n  operationId: createOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders\n  method: delete\n  operationId: deleteAllOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /orders/{orderId}\n  method: get\n  operationId: getOrderById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{orderId}\n  method: delete\n  operationId: deleteOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /trades\n  method: get\n  operationId: getFills\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rawtx/{tx_hash}\n  method: get\n  operationId: getTransaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /l2/{symbol}\n  method: get\n  operationId: getL2OrderBook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /l3/{symbol}\n  method: get\n  operationId: getL3OrderBook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickers\n\
  \  method: get\n  operationId: getTickers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tickers/{symbol}\n  method: get\n  operationId: getTickerBySymbol\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /symbols\n  method: get\n  operationId: getSymbols\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /symbols/{symbol}\n  method: get\n  operationId: getSymbolByName\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/blockchain.com/agentic-access/blockchain.com-agentic-access.yml
summary_line: 66 operations · 5 acting
tags:
- Cryptocurrency
- Bitcoin
- Blockchain
- Exchange
- Trading
- Market Data
- Payments
- On-Ramp
- Wallets
- Block Explorer
- Fintech
- Webhook
- Data
---
