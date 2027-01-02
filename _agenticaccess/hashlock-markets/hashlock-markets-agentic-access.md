---
acting_count: 24
action_class_counts:
  acting: 24
  connected: 13
api_specs:
- filename: hashlock-markets-assets-api-openapi.yml
  format: yaml
  label: Hashlock Markets Assets API
  slug: hashlock-markets-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashlock-markets/openapi/hashlock-markets-assets-api-openapi.yml
- filename: hashlock-markets-keys-api-openapi.yml
  format: yaml
  label: Hashlock Markets Keys API
  slug: hashlock-markets-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashlock-markets/openapi/hashlock-markets-keys-api-openapi.yml
- filename: hashlock-markets-me-api-openapi.yml
  format: yaml
  label: Hashlock Markets Me API
  slug: hashlock-markets-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashlock-markets/openapi/hashlock-markets-me-api-openapi.yml
- filename: hashlock-markets-rfqs-api-openapi.yml
  format: yaml
  label: Hashlock Markets Rfqs API
  slug: hashlock-markets-rfqs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashlock-markets/openapi/hashlock-markets-rfqs-api-openapi.yml
- filename: hashlock-markets-swaps-api-openapi.yml
  format: yaml
  label: Hashlock Markets Swaps API
  slug: hashlock-markets-swaps-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashlock-markets/openapi/hashlock-markets-swaps-api-openapi.yml
- filename: hashlock-markets-threads-api-openapi.yml
  format: yaml
  label: Hashlock Markets Threads API
  slug: hashlock-markets-threads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashlock-markets/openapi/hashlock-markets-threads-api-openapi.yml
- filename: hashlock-markets-tx-api-openapi.yml
  format: yaml
  label: Hashlock Markets Tx API
  slug: hashlock-markets-tx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashlock-markets/openapi/hashlock-markets-tx-api-openapi.yml
- filename: hashlock-markets-wallets-api-openapi.yml
  format: yaml
  label: Hashlock Markets Wallets API
  slug: hashlock-markets-wallets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashlock-markets/openapi/hashlock-markets-wallets-api-openapi.yml
- filename: hashlock-markets-webhooks-api-openapi.yml
  format: yaml
  label: Hashlock Markets Webhooks API
  slug: hashlock-markets-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hashlock-markets/openapi/hashlock-markets-webhooks-api-openapi.yml
consequence_counts:
  physical: 6
  read: 13
  write: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hashlock Markets Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/rfqs/{id}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/swaps/{id}/address
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/swaps/{id}/legs/{leg}/presign
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/swaps/{id}/legs/{leg}/refund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /v1/wallets/{address}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/webhooks/{id}/ping
operation_count: 37
overview: 'Hashlock Markets exposes 37 API operations that an AI agent could call, of which 24 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read, 18 write, and 6 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hashlock Markets
provider_slug: hashlock-markets
slug: hashlock-markets-agentic-access
source_filename: hashlock-markets-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/hashlock-markets-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    connected: 13\n    acting: 24\n  by_consequence:\n    read: 13\n    write: 18\n    physical: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/wallets/nonce\n  method: get\n  operationId: getWalletsNonce\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys/nonce\n\
  \  method: get\n  operationId: getKeysNonce\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/keys\n  method: post\n  operationId: postKeys\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/wallets/{address}\n  method: delete\n  operationId: deleteWalletsByAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/wallets/evm\n  method: post\n  operationId:\
  \ postWalletsEvm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/wallets/tron\n  method: post\n  operationId: postWalletsTron\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/wallets/solana\n  method: post\n  operationId: postWalletsSolana\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/wallets/bitcoin\n  method: post\n  operationId: postWalletsBitcoin\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/assets\n  method: get\n  operationId: getAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assets\n  method: post\n  operationId: postAssets\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rfqs\n  method: get\n  operationId: getRfqs\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rfqs\n  method: post\n  operationId: postRfqs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rfqs/mine\n  method: get\n  operationId: getRfqsMine\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rfqs/{id}/threads\n  method: get\n  operationId: getRfqsByIdThreads\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rfqs/{id}\n  method: get\n  operationId: getRfqsById\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/rfqs/{id}/cancel\n  method: post\n  operationId: postRfqsByIdCancel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rfqs/{id}/quotes\n  method: post\n  operationId: postRfqsByIdQuotes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/swaps\n  method: get\n  operationId: getSwaps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/swaps/{id}\n  method: get\n  operationId: getSwapsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/swaps/{id}/legs/{leg}/fund\n  method: post\n  operationId: postSwapsByIdLegsByLegFund\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/swaps/{id}/legs/{leg}/claim\n  method: post\n  operationId: postSwapsByIdLegsByLegClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/swaps/{id}/legs/{leg}/refund\n  method: post\n  operationId: postSwapsByIdLegsByLegRefund\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/swaps/{id}/legs/{leg}/presign\n  method: get\n  operationId: getSwapsByIdLegsByLegPresign\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/swaps/{id}/legs/{leg}/presign\n  method: post\n  operationId: postSwapsByIdLegsByLegPresign\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n\
  \      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/threads/{id}\n  method: get\n  operationId: getThreadsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/threads/{id}/propose\n  method: post\n  operationId: postThreadsByIdPropose\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/threads/{id}/accept-proposal\n  method: post\n  operationId: postThreadsByIdAcceptProposal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n   \
  \ escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/threads/{id}/accept\n  method: post\n  operationId: postThreadsByIdAccept\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/swaps/{id}/address\n  method: post\n  operationId: postSwapsByIdAddress\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/swaps/{id}/fund-intent\n  method: post\n  operationId: postSwapsByIdFundIntent\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/swaps/{id}/fund-intent/{leg}\n  method: delete\n  operationId: deleteSwapsByIdFundIntentByLeg\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks\n  method: get\n  operationId: getWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: post\n  operationId: postWebhooks\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}\n  method: delete\n  operationId: deleteWebhooksById\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{id}/ping\n  method: post\n  operationId: postWebhooksByIdPing\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tx/broadcast\n\
  \  method: post\n  operationId: postTxBroadcast\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/hashlock-markets/agentic-access/hashlock-markets-agentic-access.yml
summary_line: 37 operations · 24 acting
tags:
- Finance
- Cryptocurrency
- Atomic Swap
- Non-custodial
- Cross-Chain
---
