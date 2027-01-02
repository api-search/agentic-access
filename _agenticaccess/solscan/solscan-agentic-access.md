---
acting_count: 0
action_class_counts:
  connected: 22
api_specs:
- filename: solscan-account-api-openapi.yml
  format: yaml
  label: Solscan Account API
  slug: solscan-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solscan/openapi/solscan-account-api-openapi.yml
- filename: solscan-block-api-openapi.yml
  format: yaml
  label: Solscan Block API
  slug: solscan-block-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solscan/openapi/solscan-block-api-openapi.yml
- filename: solscan-nft-api-openapi.yml
  format: yaml
  label: Solscan NFT API
  slug: solscan-nft-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solscan/openapi/solscan-nft-api-openapi.yml
- filename: solscan-token-api-openapi.yml
  format: yaml
  label: Solscan Token API
  slug: solscan-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solscan/openapi/solscan-token-api-openapi.yml
- filename: solscan-transaction-api-openapi.yml
  format: yaml
  label: Solscan Transaction API
  slug: solscan-transaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/solscan/openapi/solscan-transaction-api-openapi.yml
consequence_counts:
  read: 22
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Solscan Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 22
overview: 'Solscan exposes 22 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 22 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Solscan
provider_slug: solscan
slug: solscan-agentic-access
source_filename: solscan-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-19'\nmethod: generated\nsource: openapi/solscan-account-api-openapi.yml, openapi/solscan-block-api-openapi.yml, openapi/solscan-nft-api-openapi.yml,\n  openapi/solscan-token-api-openapi.yml, openapi/solscan-transaction-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 22\n  by_action_class:\n    connected: 22\n  by_consequence:\n    read: 22\n  human_in_the_loop_required: 0\noperations:\n- path: /account/detail\n  method: get\n  operationId: getAccountDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/data-decoded\n  method: get\n  operationId: getAccountDecoded\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/transfer\n  method: get\n  operationId: getAccountTransfer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/transfer-total\n  method: get\n  operationId: getAccountTransferTotal\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/defi-activities\n  method: get\n  operationId: getAccountDefiActivities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/balance-change\n  method: get\n  operationId: getAccountBalanceChange\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /account/transactions\n  method: get\n  operationId: getAccountTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/portfolio\n  method: get\n  operationId: getAccountPortfolio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/token-accounts\n  method: get\n  operationId: getAccountTokenAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/stake\n  method: get\n  operationId: getAccountStake\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /block/last\n  method: get\n  operationId: getBlockLast\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nft/news\n  method: get\n  operationId: getNftNews\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /nft/collection-lists\n  method: get\n  operationId: getNftCollectionLists\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /token/transfer\n  method: get\n  operationId: getTokenTransfer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /token/defi-activities\n  method: get\n  operationId: getTokenDefiActivities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n  \
  \    max-ttl: 3600\n    audit: none\n- path: /token/markets\n  method: get\n  operationId: getTokenMarkets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /token/price-latest\n  method: get\n  operationId: getTokenPriceLatest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /token/price-history\n  method: get\n  operationId: getTokenPriceHistory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /token/holders\n  method: get\n  operationId: getTokenHolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transaction/last\n  method: get\n  operationId: getTransactionLast\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transaction/detail\n  method: get\n  operationId: getTransactionDetail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transaction/decoded\n  method: get\n  operationId: getTransactionDecoded\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/solscan/agentic-access/solscan-agentic-access.yml
summary_line: 22 operations
tags:
- Web3
- Solana
- Explorer
- Onchain
- Tokens
- NFT
---
