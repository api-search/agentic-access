---
acting_count: 50
action_class_counts:
  acting: 50
  connected: 57
api_specs:
- filename: hifi-account-api-openapi.yml
  format: yaml
  label: Hifi Account API
  slug: hifi-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-account-api-openapi.yml
- filename: hifi-common-api-openapi.yml
  format: yaml
  label: Hifi Common API
  slug: hifi-common-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-common-api-openapi.yml
- filename: hifi-cross-chain-bridge-api-openapi.yml
  format: yaml
  label: Hifi Cross-Chain Bridge API
  slug: hifi-cross-chain-bridge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-cross-chain-bridge-api-openapi.yml
- filename: hifi-crypto-transfer-api-openapi.yml
  format: yaml
  label: Hifi Crypto Transfer API
  slug: hifi-crypto-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-crypto-transfer-api-openapi.yml
- filename: hifi-file-api-openapi.yml
  format: yaml
  label: Hifi File API
  slug: hifi-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-file-api-openapi.yml
- filename: hifi-kyc-api-openapi.yml
  format: yaml
  label: Hifi Kyc API
  slug: hifi-kyc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-kyc-api-openapi.yml
- filename: hifi-offramp-api-openapi.yml
  format: yaml
  label: Hifi Offramp API
  slug: hifi-offramp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-offramp-api-openapi.yml
- filename: hifi-onramp-api-openapi.yml
  format: yaml
  label: Hifi Onramp API
  slug: hifi-onramp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-onramp-api-openapi.yml
- filename: hifi-reporting-api-openapi.yml
  format: yaml
  label: Hifi Reporting API
  slug: hifi-reporting-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-reporting-api-openapi.yml
- filename: hifi-settlement-rules-api-openapi.yml
  format: yaml
  label: Hifi Settlement Rules API
  slug: hifi-settlement-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-settlement-rules-api-openapi.yml
- filename: hifi-token-swap-api-openapi.yml
  format: yaml
  label: Hifi Token Swap API
  slug: hifi-token-swap-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-token-swap-api-openapi.yml
- filename: hifi-transfer-approvals-api-openapi.yml
  format: yaml
  label: Hifi Transfer Approvals API
  slug: hifi-transfer-approvals-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-transfer-approvals-api-openapi.yml
- filename: hifi-user-api-openapi.yml
  format: yaml
  label: Hifi User API
  slug: hifi-user-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-user-api-openapi.yml
- filename: hifi-virtual-account-api-openapi.yml
  format: yaml
  label: Hifi Virtual Account API
  slug: hifi-virtual-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-virtual-account-api-openapi.yml
- filename: hifi-wallet-api-openapi.yml
  format: yaml
  label: Hifi Wallet API
  slug: hifi-wallet-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-wallet-api-openapi.yml
- filename: hifi-canton-offers-api-openapi.yml
  format: yaml
  label: Hifi Canton Offers API
  slug: hifi-canton-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-canton-offers-api-openapi.yml
- filename: hifi-external-account-api-openapi.yml
  format: yaml
  label: Hifi External Account API
  slug: hifi-external-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-external-account-api-openapi.yml
- filename: hifi-orchestration-address-api-openapi.yml
  format: yaml
  label: Hifi Orchestration Address API
  slug: hifi-orchestration-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-orchestration-address-api-openapi.yml
- filename: hifi-rfi-api-openapi.yml
  format: yaml
  label: Hifi RFI API
  slug: hifi-rfi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hifi/openapi/hifi-rfi-api-openapi.yml
consequence_counts:
  physical: 9
  read: 57
  write: 41
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hifi Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/offramps/{transferId}/quote/accept
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/onramps/{transferId}/quote/accept
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/onramps/{transferId}/quote/refresh
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/transfer-approvals/{approvalId}/approve
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/transfer-approvals/{approvalId}/reject
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/users/{userId}/virtual-accounts/{accountId}/simulate-deposit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/wallets/bridges/{transferId}/accept
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/wallets/transfers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/wallets/transfers/batches
operation_count: 107
overview: 'Hifi exposes 107 API operations that an AI agent could call, of which 50 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 57 read, 41 write, and 9 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hifi
provider_slug: hifi
slug: hifi-agentic-access
source_filename: hifi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/hifi-account-api-openapi.yml, openapi/hifi-canton-offers-api-openapi.yml, openapi/hifi-common-api-openapi.yml,\n  openapi/hifi-cross-chain-bridge-api-openapi.yml, openapi/hifi-crypto-transfer-api-openapi.yml,\n  openapi/hifi-external-account-api-openapi.yml, openapi/hifi-file-api-openapi.yml, openapi/hifi-kyc-api-openapi.yml,\n  openapi/hifi-offramp-api-openapi.yml, openapi/hifi-onramp-api-openapi.yml, openapi/hifi-orchestration-address-api-openapi.yml,\n  openapi/hifi-reporting-api-openapi.yml, openapi/hifi-rfi-api-openapi.yml, openapi/hifi-settlement-rules-api-openapi.yml,\n  openapi/hifi-token-swap-api-openapi.yml, openapi/hifi-transfer-approvals-api-openapi.yml,\n  openapi/hifi-user-api-openapi.yml, openapi/hifi-virtual-account-api-openapi.yml, openapi/hifi-wallet-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point\
  \ for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 107\n  by_action_class:\n    acting: 50\n    connected: 57\n  by_consequence:\n    write: 41\n    read: 57\n    physical: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/users/{userId}/accounts\n  method: post\n  operationId: postV2UsersByUserIdAccounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/users/{userId}/accounts\n  method: get\n  operationId: getV2UsersByUserIdAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users/{userId}/accounts/{accountId}\n  method: get\n\
  \  operationId: getV2UsersByUserIdAccountsByAccountId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users/{userId}/accounts/{accountId}\n  method: delete\n  operationId: deleteV2UsersByUserIdAccountsByAccountId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/wallets/{walletId}/offers\n  method: get\n  operationId: getV2WalletsByWalletIdOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/wallets/{walletId}/offers/{offerId}\n  method: get\n  operationId: getV2WalletsByWalletIdOffersByOfferId\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/wallets/{walletId}/offers/{offerId}/accept\n  method: post\n  operationId: postV2WalletsByWalletIdOffersByOfferIdAccept\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/wallets/{walletId}/offers/{offerId}/reject\n  method: post\n  operationId: postV2WalletsByWalletIdOffersByOfferIdReject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/ping\n  method: get\n  operationId: getV2Ping\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/wallets/bridges\n  method: post\n  operationId: postV2WalletsBridges\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/wallets/bridges\n  method: get\n  operationId: getV2WalletsBridges\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/wallets/bridges/{transferId}/accept\n  method: post\n  operationId: postV2WalletsBridgesByTransferIdAccept\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n\
  \      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/wallets/bridges/{transferId}\n  method: get\n  operationId: getV2WalletsBridgesByTransferId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/wallets/transfers\n  method: post\n  operationId: postV2WalletsTransfers\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/wallets/transfers\n  method: get\n  operationId: getV2WalletsTransfers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/wallets/transfers/{transferId}\n  method: get\n  operationId: getV2WalletsTransfersByTransferId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/wallets/transfers/batches\n  method: post\n  operationId: postV2WalletsTransfersBatches\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/wallets/transfers/batches\n  method: get\n  operationId: getV2WalletsTransfersBatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v2/wallets/transfers/batches/{transferId}\n  method: get\n  operationId: getV2WalletsTransfersBatchesByTransferId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users/{userId}/external-accounts\n  method: post\n  operationId: postV2UsersByUserIdExternalAccounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/users/{userId}/external-accounts\n  method: get\n  operationId: getV2UsersByUserIdExternalAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users/{userId}/external-accounts/{accountId}\n  method: get\n  operationId:\
  \ getV2UsersByUserIdExternalAccountsByAccountId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users/{userId}/external-accounts/{accountId}\n  method: delete\n  operationId: deleteV2UsersByUserIdExternalAccountsByAccountId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/files\n  method: post\n  operationId: postV2Files\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/users/{userId}/kyc\n  method: post\n\
  \  operationId: postV2UsersByUserIdKyc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/users/{userId}/kyc\n  method: get\n  operationId: getV2UsersByUserIdKyc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users/{userId}/kyc/requirements\n  method: get\n  operationId: getV2UsersByUserIdKycRequirements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users/{userId}/kyc/submissions\n  method: post\n  operationId: postV2UsersByUserIdKycSubmissions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/users/{userId}/kyc/status\n  method: get\n  operationId: getV2UsersByUserIdKycStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/kyc/status\n  method: get\n  operationId: getV2KycStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/kyc-link\n  method: post\n  operationId: postV2KycLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/users/{userId}/kyc/ubos\n\
  \  method: post\n  operationId: postV2UsersByUserIdKycUbos\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/users/{userId}/kyc/ubos\n  method: get\n  operationId: getV2UsersByUserIdKycUbos\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users/{userId}/kyc/ubos/{uboId}\n  method: post\n  operationId: postV2UsersByUserIdKycUbosByUboId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/users/{userId}/kyc/ubos/{uboId}\n\
  \  method: get\n  operationId: getV2UsersByUserIdKycUbosByUboId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users/{userId}/kyc/documents\n  method: post\n  operationId: postV2UsersByUserIdKycDocuments\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/users/{userId}/kyc/documents\n  method: get\n  operationId: getV2UsersByUserIdKycDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users/{userId}/kyc/documents/{documentId}\n  method: post\n  operationId: postV2UsersByUserIdKycDocumentsByDocumentId\n  x-agentic-access:\n   \
  \ action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/users/{userId}/kyc/documents/{documentId}\n  method: get\n  operationId: getV2UsersByUserIdKycDocumentsByDocumentId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/offramps\n  method: post\n  operationId: postV2Offramps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/offramps\n  method: get\n  operationId: getV2Offramps\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/offramps/{transferId}\n  method: get\n  operationId: getV2OfframpsByTransferId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/offramps/{transferId}/quote/accept\n  method: post\n  operationId: postV2OfframpsByTransferIdQuoteAccept\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/offramps/rates\n  method: get\n  operationId: getV2OfframpsRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v2/onramps\n  method: post\n  operationId: postV2Onramps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/onramps\n  method: get\n  operationId: getV2Onramps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/onramps/{transferId}\n  method: get\n  operationId: getV2OnrampsByTransferId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/onramps/{transferId}/quote/accept\n  method: post\n  operationId: postV2OnrampsByTransferIdQuoteAccept\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n \
  \   audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/onramps/{transferId}/quote/refresh\n  method: post\n  operationId: postV2OnrampsByTransferIdQuoteRefresh\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/onramps/rates\n  method: get\n  operationId: getV2OnrampsRates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users/{userId}/orchestration-addresses\n  method: post\n  operationId: postV2UsersByUserIdOrchestrationAddresses\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/users/{userId}/orchestration-addresses\n  method: get\n  operationId: getV2UsersByUserIdOrchestrationAddresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users/{userId}/orchestration-addresses/{orchestrationAddressId}\n  method: get\n  operationId: getV2UsersByUserIdOrchestrationAddressesByOrchestrationAddressId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users/{userId}/orchestration-addresses/{orchestrationAddressId}/update\n  method: post\n  operationId: postV2UsersByUserIdOrchestrationAddressesByOrchestrationAddressIdUpdate\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/users/{userId}/orchestration-addresses/{orchestrationAddressId}/deactivate\n  method: post\n  operationId: postV2UsersByUserIdOrchestrationAddressesByOrchestrationAddressIdDeactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/users/{userId}/orchestration-addresses/{orchestrationAddressId}/orchestrate\n  method: post\n  operationId: postV2UsersByUserIdOrchestrationAddressesByOrchestrationAddressIdOrchestrate\n  x-agentic-access:\n    action-class: acting\n   \
  \ consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/users/{userId}/orchestration-addresses/{orchestrationAddressId}/deposits\n  method: get\n  operationId: getV2UsersByUserIdOrchestrationAddressesByOrchestrationAddressIdDeposits\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users/{userId}/orchestration-addresses/{orchestrationAddressId}/deposits/{depositId}\n  method: get\n  operationId: getV2UsersByUserIdOrchestrationAddressesByOrchestrationAddressIdDepositsByDepositId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users/{userId}/orchestration-addresses/{orchestrationAddressId}/batches\n\
  \  method: get\n  operationId: getV2UsersByUserIdOrchestrationAddressesByOrchestrationAddressIdBatches\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users/{userId}/orchestration-addresses/{orchestrationAddressId}/batches/{batchId}\n  method: get\n  operationId: getV2UsersByUserIdOrchestrationAddressesByOrchestrationAddressIdBatchesByBatchId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/reporting/templates\n  method: get\n  operationId: getV2ReportingTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/reporting/templates/{name}\n  method: get\n  operationId: getV2ReportingTemplatesByName\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/reporting/params/{name}/options\n  method: get\n  operationId: getV2ReportingParamsByNameOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/reporting/metrics\n  method: post\n  operationId: postV2ReportingMetrics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/reporting/metrics\n  method: get\n  operationId: getV2ReportingMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/reporting/metrics/{id}\n  method: get\n  operationId: getV2ReportingMetricsById\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/reporting/metrics/{id}\n  method: post\n  operationId: postV2ReportingMetricsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/reporting/metrics/{id}\n  method: delete\n  operationId: deleteV2ReportingMetricsById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/reporting/metrics/preview\n  method: post\n  operationId: postV2ReportingMetricsPreview\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/reporting/metrics/{id}/results\n  method: get\n  operationId: getV2ReportingMetricsByIdResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/rfis\n  method: get\n  operationId: getV2Rfis\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/rfis/{rfiId}/submissions\n  method: post\n  operationId: postV2RfisByRfiIdSubmissions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/virtual-accounts/settlement-rules/{ruleId}\n\
  \  method: get\n  operationId: getV2VirtualAccountsSettlementRulesByRuleId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/virtual-accounts/settlement-rules/{ruleId}\n  method: delete\n  operationId: deleteV2VirtualAccountsSettlementRulesByRuleId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/virtual-accounts/settlement-rules\n  method: post\n  operationId: postV2VirtualAccountsSettlementRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v2/virtual-accounts/settlement-rules\n  method: get\n  operationId: getV2VirtualAccountsSettlementRules\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/virtual-accounts/settlement-rules/{ruleId}/update\n  method: post\n  operationId: postV2VirtualAccountsSettlementRulesByRuleIdUpdate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/users/{userId}/virtual-accounts/{accountId}/settlement-rules/{ruleId}\n  method: post\n  operationId: postV2UsersByUserIdVirtualAccountsByAccountIdSettlementRulesByRuleId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/users/{userId}/virtual-accounts/{accountId}/settlement-rules\n  method: delete\n  operationId: deleteV2UsersByUserIdVirtualAccountsByAccountIdSettlementRules\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/wallets/swaps\n  method: post\n  operationId: postV2WalletsSwaps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/wallets/swaps\n  method:\
  \ get\n  operationId: getV2WalletsSwaps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/wallets/swaps/{swapId}\n  method: get\n  operationId: getV2WalletsSwapsBySwapId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/wallets/swaps/{swapId}/accept\n  method: post\n  operationId: postV2WalletsSwapsBySwapIdAccept\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/transfer-approvals\n  method: get\n  operationId: getV2TransferApprovals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v2/transfer-approvals/{approvalId}/approve\n  method: post\n  operationId: postV2TransferApprovalsByApprovalIdApprove\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/transfer-approvals/{approvalId}/reject\n  method: post\n  operationId: postV2TransferApprovalsByApprovalIdReject\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/transfer-approvals/{approvalId}\n\
  \  method: get\n  operationId: getV2TransferApprovalsByApprovalId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/tos-link\n  method: post\n  operationId: postV2TosLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/tos-link/{signedAgreementId}\n  method: get\n  operationId: getV2TosLinkBySignedAgreementId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users\n  method: post\n  operationId: postV2Users\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n \
  \     max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/users\n  method: get\n  operationId: getV2Users\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users/{userId}\n  method: get\n  operationId: getV2UsersByUserId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users/{userId}\n  method: post\n  operationId: postV2UsersByUserId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/users/{userId}/virtual-accounts\n  method: post\n\
  \  operationId: postV2UsersByUserIdVirtualAccounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/users/{userId}/virtual-accounts\n  method: get\n  operationId: getV2UsersByUserIdVirtualAccounts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users/{userId}/virtual-accounts/{accountId}\n  method: get\n  operationId: getV2UsersByUserIdVirtualAccountsByAccountId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/users/{userId}/virtual-accounts/{accountId}/update\n  method: post\n  operationId: postV2UsersByUserIdVirtualAccountsByAccountIdUpdate\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/users/{userId}/virtual-accounts/{accountId}/deactivate\n  method: post\n  operationId: postV2UsersByUserIdVirtualAccountsByAccountIdDeactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/users/{userId}/virtual-accounts/{accountId}/reactivate\n  method: post\n  operationId: postV2UsersByUserIdVirtualAccountsByAccountIdReactivate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/users/{userId}/virtual-accounts/{accountId}/simulate-deposit\n  method: post\n  operationId: postV2UsersByUserIdVirtualAccountsByAccountIdSimulateDeposit\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB (33 KB total) ---\n# Full source: https://artifacts.apis.io/hifi/agentic-access/hifi-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/hifi/agentic-access/hifi-agentic-access.yml
summary_line: 107 operations · 50 acting
tags:
- Company
- Stablecoins
- Payments
- Money Movement
- On-Ramp
- Off-Ramp
- Cryptocurrency
- Fintech
- KYC
- Virtual Accounts
- Cross-Chain
- Financial Infrastructure
---
