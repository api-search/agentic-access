---
acting_count: 16
action_class_counts:
  acting: 16
  connected: 19
api_specs:
- filename: nftport-collection-contracts-api-openapi.yml
  format: yaml
  label: NFTPort Collection contracts API
  slug: nftport-collection-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-collection-contracts-api-openapi.yml
- filename: nftport-contracts-api-openapi.yml
  format: yaml
  label: NFTPort Contracts API
  slug: nftport-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-contracts-api-openapi.yml
- filename: nftport-contracts-metadata-assets-api-openapi.yml
  format: yaml
  label: NFTPort Contracts, Metadata & Assets API
  slug: nftport-contracts-metadata-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-contracts-metadata-assets-api-openapi.yml
- filename: nftport-easy-minting-api-openapi.yml
  format: yaml
  label: NFTPort Easy minting API
  slug: nftport-easy-minting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-easy-minting-api-openapi.yml
- filename: nftport-mints-api-openapi.yml
  format: yaml
  label: NFTPort Mints API
  slug: nftport-mints-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-mints-api-openapi.yml
- filename: nftport-ownership-api-openapi.yml
  format: yaml
  label: NFTPort Ownership API
  slug: nftport-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-ownership-api-openapi.yml
- filename: nftport-product-batch-minting-api-openapi.yml
  format: yaml
  label: NFTPort Product batch minting API
  slug: nftport-product-batch-minting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-product-batch-minting-api-openapi.yml
- filename: nftport-product-contracts-api-openapi.yml
  format: yaml
  label: NFTPort Product contracts API
  slug: nftport-product-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-product-contracts-api-openapi.yml
- filename: nftport-product-minting-api-openapi.yml
  format: yaml
  label: NFTPort Product minting API
  slug: nftport-product-minting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-product-minting-api-openapi.yml
- filename: nftport-search-api-openapi.yml
  format: yaml
  label: NFTPort Search API
  slug: nftport-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-search-api-openapi.yml
- filename: nftport-storage-api-openapi.yml
  format: yaml
  label: NFTPort Storage API
  slug: nftport-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-storage-api-openapi.yml
- filename: nftport-transactions-api-openapi.yml
  format: yaml
  label: NFTPort Transactions API
  slug: nftport-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-transactions-api-openapi.yml
- filename: nftport-user-api-openapi.yml
  format: yaml
  label: NFTPort User API
  slug: nftport-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nftport/openapi/nftport-user-api-openapi.yml
consequence_counts:
  physical: 6
  read: 19
  write: 10
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: NFTPort Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v0/contracts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0/contracts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v0/contracts/collections
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0/contracts/collections
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0/mints/transfers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v0/mints/transfers/batch
operation_count: 35
overview: 'NFTPort exposes 35 API operations that an AI agent could call, of which 16 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 19 read, 10 write, and 6 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: NFTPort
provider_slug: nftport
slug: nftport-agentic-access
source_filename: nftport-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/nftport-enhanced-apis-api-openapi.yml, openapi/nftport-ethereum-polygon-nft-data-api-openapi.yml,\n  openapi/nftport-minting-contracts-storage-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 35\n  by_action_class:\n    connected: 19\n    acting: 16\n  by_consequence:\n    read: 19\n    physical: 6\n    write: 10\n  human_in_the_loop_required: 0\noperations:\n- path: /v0/search\n  method: get\n  operationId: multi-chain-nft-search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/search/contracts\n  method: get\n  operationId: multi-chain-contract-search\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/accounts/contracts/{account_address}\n  method: get\n  operationId: retrieve-contracts-owned-by-account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/accounts/{account_address}\n  method: get\n  operationId: retrieve-nfts-owned-by-account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/nfts/{contract_address}\n  method: get\n  operationId: retrieve-contract-nfts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/nfts/{contract_address}/{token_id}\n  method: get\n  operationId: retrieve-nft-details\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/transactions/accounts/{account_address}\n  method: get\n  operationId: retrieve-transactions-owned-by-account\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/transactions/nfts/{contract_address}\n  method: get\n  operationId: retrieve-transactions-by-contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/transactions/nfts/{contract_address}/{token_id}\n  method: get\n  operationId: retrieve-transactions-owned-by-nft\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/transactions/stats/{contract_address}\n  method: get\n  operationId: retrieve-contract-sales-statistics\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/contracts\n  method: put\n  operationId: update-nft-product-contract\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/contracts\n  method: post\n  operationId: deploy-nft-product-contract\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/contracts/collections\n\
  \  method: put\n  operationId: update-nft-collection-contract\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/contracts/collections\n  method: post\n  operationId: deploy-nft-collection-contract\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/contracts/{transaction_hash}\n  method: get\n  operationId: retrieve-nft-collection-contract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/files\n  method: post\n  operationId: upload-file-to-ipfs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/me/contracts\n  method: get\n  operationId: get_user_contracts_v0_me_contracts_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/me/contracts/abis/{contract_address}\n  method: get\n  operationId: get_user_contracts_abis_v0_me_contracts_abis__contract_address__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/me/contracts/collections\n  method:\
  \ get\n  operationId: get_user_contracts_collection_v0_me_contracts_collections_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/me/mints\n  method: get\n  operationId: get_user_minted_nfts_v0_me_mints_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/me/settings\n  method: get\n  operationId: get_user_settings_v0_me_settings_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/me/storage\n  method: get\n  operationId: get_user_storage_v0_me_storage_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/metadata\n  method: post\n  operationId: upload-metadata-to-ipfs\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/metadata/directory\n  method: post\n  operationId: upload-metadata-directory-to-ipfs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/mints/batch/{transaction_hash}\n  method: get\n  operationId: get_batch_minted_nft_v0_mints_batch__transaction_hash__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v0/mints/customizable\n  method: put\n  operationId: update-minted-nft\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/mints/customizable\n  method: post\n  operationId: customizable-minting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/mints/customizable\n  method: delete\n  operationId: burn-minted-nft\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v0/mints/customizable/batch\n  method: post\n  operationId: batch-customizable-minting\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/mints/customizable/batch\n  method: delete\n  operationId: batch-burn-minted-nfts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/mints/easy/files\n  method: post\n  operationId: easy-minting-file-upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n   \
  \   human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/mints/easy/urls\n  method: post\n  operationId: easy-minting-urls\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/mints/transfers\n  method: post\n  operationId: transfer-minted-nft\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/mints/transfers/batch\n  method: post\n  operationId: batch-transfer-minted-nfts\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v0/mints/{transaction_hash}\n  method: get\n  operationId: get_minted_nft_v0_mints__transaction_hash__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nftport/agentic-access/nftport-agentic-access.yml
summary_line: 35 operations · 16 acting
tags:
- Company
---
