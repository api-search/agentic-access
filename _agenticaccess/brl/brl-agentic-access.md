---
acting_count: 27
action_class_counts:
  acting: 27
  connected: 38
api_specs:
- filename: brl-accounts-api-openapi.yml
  format: yaml
  label: BRL Accounts API
  slug: brl-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brl/openapi/brl-accounts-api-openapi.yml
- filename: brl-assets-api-openapi.yml
  format: yaml
  label: BRL Assets API
  slug: brl-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brl/openapi/brl-assets-api-openapi.yml
- filename: brl-claims-api-openapi.yml
  format: yaml
  label: BRL Claims API
  slug: brl-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brl/openapi/brl-claims-api-openapi.yml
- filename: brl-nft-transfers-api-openapi.yml
  format: yaml
  label: BRL Nft Transfers API
  slug: brl-nft-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brl/openapi/brl-nft-transfers-api-openapi.yml
- filename: brl-orders-api-openapi.yml
  format: yaml
  label: BRL Orders API
  slug: brl-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brl/openapi/brl-orders-api-openapi.yml
- filename: brl-quotes-api-openapi.yml
  format: yaml
  label: BRL Quotes API
  slug: brl-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brl/openapi/brl-quotes-api-openapi.yml
- filename: brl-tax-exemption-api-openapi.yml
  format: yaml
  label: BRL Tax Exemption API
  slug: brl-tax-exemption-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brl/openapi/brl-tax-exemption-api-openapi.yml
- filename: brl-transfers-api-openapi.yml
  format: yaml
  label: BRL Transfers API
  slug: brl-transfers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brl/openapi/brl-transfers-api-openapi.yml
- filename: brl-wallets-api-openapi.yml
  format: yaml
  label: BRL Wallets API
  slug: brl-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brl/openapi/brl-wallets-api-openapi.yml
- filename: brl-withdrawals-api-openapi.yml
  format: yaml
  label: BRL Withdrawals API
  slug: brl-withdrawals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brl/openapi/brl-withdrawals-api-openapi.yml
- filename: brl-crown-api-webhooks-api-openapi.yml
  format: yaml
  label: BRL Crown API & Webhooks API
  slug: brl-crown-api-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/brl/openapi/brl-crown-api-webhooks-api-openapi.yml
consequence_counts:
  physical: 6
  read: 38
  write: 21
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: BRL Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v0/nft-transfers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v0/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v0/transfers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/accounts/{account-id}/nft-transfers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/accounts/{account-id}/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/accounts/{account-id}/transfers
operation_count: 65
overview: 'BRL exposes 65 API operations that an AI agent could call, of which 27 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 38 read, 21 write, and 6 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: BRL
provider_slug: brl
slug: brl-agentic-access
source_filename: brl-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/brl-accounts-api-openapi.yml, openapi/brl-assets-api-openapi.yml, openapi/brl-claims-api-openapi.yml,\n  openapi/brl-nft-transfers-api-openapi.yml, openapi/brl-orders-api-openapi.yml, openapi/brl-quotes-api-openapi.yml,\n  openapi/brl-tax-exemption-api-openapi.yml, openapi/brl-transfers-api-openapi.yml, openapi/brl-wallets-api-openapi.yml,\n  openapi/brl-withdrawals-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 65\n  by_action_class:\n    connected: 38\n    acting: 27\n  by_consequence:\n    read: 38\n    write: 21\n    physical: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/accounts/{account-id}/auto-claims/{schedule-id}\n  method: get\n  operationId:\
  \ getApiV1AccountsByAccountIdAutoClaimsByScheduleId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{account-id}/auto-claims/{schedule-id}\n  method: delete\n  operationId: deleteApiV1AccountsByAccountIdAutoClaimsByScheduleId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/{account-id}/quotes\n  method: post\n  operationId: postApiV1AccountsByAccountIdQuotes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /api/v1/accounts/{account-id}/orders/{id}\n  method: get\n  operationId: getApiV1AccountsByAccountIdOrdersById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{account-id}/orders\n  method: get\n  operationId: getApiV1AccountsByAccountIdOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{account-id}/orders\n  method: post\n  operationId: postApiV1AccountsByAccountIdOrders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/{account-id}/wallets/{wallet-address}/claims/certificates\n\
  \  method: get\n  operationId: getApiV1AccountsByAccountIdWalletsByWalletAddressClaimsCertificates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{account-id}/assets/{asset}/deposits\n  method: get\n  operationId: getApiV1AccountsByAccountIdAssetsByAssetDeposits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{account-id}/tax-exemption/progress\n  method: get\n  operationId: getApiV1AccountsByAccountIdTaxExemptionProgress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{account-id}/transfers\n  method: get\n  operationId: getApiV1AccountsByAccountIdTransfers\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{account-id}/transfers\n  method: post\n  operationId: postApiV1AccountsByAccountIdTransfers\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/{account-id}/wallets/{wallet-id}/metadata\n  method: patch\n  operationId: patchApiV1AccountsByAccountIdWalletsByWalletIdMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/{account-id}/wallets/{wallet-address}/claims\n\
  \  method: get\n  operationId: getApiV1AccountsByAccountIdWalletsByWalletAddressClaims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{account-id}/wallets/{wallet-address}/claims\n  method: post\n  operationId: postApiV1AccountsByAccountIdWalletsByWalletAddressClaims\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/{account-id}/withdrawals\n  method: get\n  operationId: getApiV1AccountsByAccountIdWithdrawals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{account-id}/withdrawals\n  method: post\n\
  \  operationId: postApiV1AccountsByAccountIdWithdrawals\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/{account-id}/claims/certificates\n  method: get\n  operationId: getApiV1AccountsByAccountIdClaimsCertificates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{account-id}/auto-claims/{schedule-id}/skips/{skip-id}\n  method: delete\n  operationId: deleteApiV1AccountsByAccountIdAutoClaimsByScheduleIdSkipsBySkipId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/{account-id}/assets/{asset}/balance\n  method: get\n  operationId: getApiV1AccountsByAccountIdAssetsByAssetBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts\n  method: get\n  operationId: getApiV1Accounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts\n  method: post\n  operationId: postApiV1Accounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/{account-id}/auto-claims/{schedule-id}/skips\n\
  \  method: get\n  operationId: getApiV1AccountsByAccountIdAutoClaimsByScheduleIdSkips\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{account-id}/auto-claims/{schedule-id}/skips\n  method: post\n  operationId: postApiV1AccountsByAccountIdAutoClaimsByScheduleIdSkips\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/{account-id}/wallets/{wallet-address}/auto-claims\n  method: get\n  operationId: getApiV1AccountsByAccountIdWalletsByWalletAddressAutoClaims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{account-id}/wallets/{wallet-address}/auto-claims\n\
  \  method: post\n  operationId: postApiV1AccountsByAccountIdWalletsByWalletAddressAutoClaims\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/{account-id}/auto-claims/{schedule-id}/resume\n  method: post\n  operationId: postApiV1AccountsByAccountIdAutoClaimsByScheduleIdResume\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/{account-id}\n  method: get\n  operationId: getApiV1AccountsByAccountId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{account-id}/assets/{asset}/deposits/{id}\n  method: get\n  operationId: getApiV1AccountsByAccountIdAssetsByAssetDepositsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{account-id}/deposits/pix\n  method: get\n  operationId: getApiV1AccountsByAccountIdDepositsPix\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{account-id}/auto-claims/{schedule-id}/pause\n  method: post\n  operationId: postApiV1AccountsByAccountIdAutoClaimsByScheduleIdPause\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n     \
  \ - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/{account-id}/withdrawals/{id}\n  method: get\n  operationId: getApiV1AccountsByAccountIdWithdrawalsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{account-id}/claims\n  method: get\n  operationId: getApiV1AccountsByAccountIdClaims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{account-id}/claims\n  method: post\n  operationId: postApiV1AccountsByAccountIdClaims\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/{account-id}/auto-claims\n\
  \  method: get\n  operationId: getApiV1AccountsByAccountIdAutoClaims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{account-id}/auto-claims\n  method: post\n  operationId: postApiV1AccountsByAccountIdAutoClaims\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/{account-id}/nft-transfers\n  method: get\n  operationId: getApiV1AccountsByAccountIdNftTransfers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{account-id}/nft-transfers\n  method: post\n  operationId: postApiV1AccountsByAccountIdNftTransfers\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/accounts/{account-id}/wallets\n  method: get\n  operationId: getApiV1AccountsByAccountIdWallets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/accounts/{account-id}/wallets\n  method: post\n  operationId: postApiV1AccountsByAccountIdWallets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v0/assets/{asset}/withdrawals/{id}\n\
  \  method: get\n  operationId: getApiV0AssetsByAssetWithdrawalsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v0/assets/{asset}/withdrawals\n  method: get\n  operationId: getApiV0AssetsByAssetWithdrawals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v0/assets/{asset}/withdrawals\n  method: post\n  operationId: postApiV0AssetsByAssetWithdrawals\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v0/assets/{asset}/deposits\n  method: get\n  operationId: getApiV0AssetsByAssetDeposits\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v0/assets/{asset}/balance\n  method: get\n  operationId: getApiV0AssetsByAssetBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v0/claims\n  method: get\n  operationId: getApiV0Claims\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v0/claims\n  method: post\n  operationId: postApiV0Claims\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v0/claims/certificates\n  method: get\n  operationId: getApiV0ClaimsCertificates\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v0/nft-transfers\n  method: get\n  operationId: getApiV0NftTransfers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v0/nft-transfers\n  method: post\n  operationId: postApiV0NftTransfers\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v0/orders\n  method: get\n  operationId: getApiV0Orders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v0/orders\n  method: post\n  operationId: postApiV0Orders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v0/orders/{id}\n  method: get\n  operationId: getApiV0OrdersById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v0/quotes\n  method: post\n  operationId: postApiV0Quotes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v0/tax-exemption/progress\n\
  \  method: get\n  operationId: getApiV0TaxExemptionProgress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v0/transfers\n  method: get\n  operationId: getApiV0Transfers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v0/transfers\n  method: post\n  operationId: postApiV0Transfers\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v0/wallets/{wallet-address}/claims\n  method: get\n  operationId: getApiV0WalletsByWalletAddressClaims\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v0/wallets/{wallet-address}/claims\n  method: post\n  operationId: postApiV0WalletsByWalletAddressClaims\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v0/wallets\n  method: get\n  operationId: getApiV0Wallets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v0/wallets\n  method: post\n  operationId: postApiV0Wallets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v0/wallets/{wallet-id}/metadata\n  method: patch\n  operationId: patchApiV0WalletsByWalletIdMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v0/wallets/{wallet-address}/claims/certificates\n  method: get\n  operationId: getApiV0WalletsByWalletAddressClaimsCertificates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v0/withdrawals/{id}\n  method: get\n  operationId: getApiV0WithdrawalsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v0/withdrawals\n\
  \  method: get\n  operationId: getApiV0Withdrawals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v0/withdrawals\n  method: post\n  operationId: postApiV0Withdrawals\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/brl/agentic-access/brl-agentic-access.yml
summary_line: 65 operations · 27 acting
tags:
- Company
- Cryptocurrency
- Stablecoins
- Payments
- Brazil
- Pix
- Fintech
- Blockchain
- Digital Assets
- Wallets
- Yield
- Stablecoin Issuance
---
