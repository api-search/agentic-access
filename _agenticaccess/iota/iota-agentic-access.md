---
acting_count: 94
action_class_counts:
  acting: 94
  connected: 44
api_specs:
- filename: iota-auth-api-openapi.yml
  format: yaml
  label: IOTA Auth API
  slug: iota-auth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-auth-api-openapi.yml
- filename: iota-chains-api-openapi.yml
  format: yaml
  label: IOTA Chains API
  slug: iota-chains-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-chains-api-openapi.yml
- filename: iota-coin-query-api-openapi.yml
  format: yaml
  label: IOTA Coin Query API
  slug: iota-coin-query-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-coin-query-api-openapi.yml
- filename: iota-corecontracts-api-openapi.yml
  format: yaml
  label: IOTA Corecontracts API
  slug: iota-corecontracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-corecontracts-api-openapi.yml
- filename: iota-extended-api-openapi.yml
  format: yaml
  label: IOTA Extended API
  slug: iota-extended-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-extended-api-openapi.yml
- filename: iota-governance-api-openapi.yml
  format: yaml
  label: IOTA Governance API
  slug: iota-governance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-governance-api-openapi.yml
- filename: iota-health-api-openapi.yml
  format: yaml
  label: IOTA Health API
  slug: iota-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-health-api-openapi.yml
- filename: iota-metrics-api-openapi.yml
  format: yaml
  label: IOTA Metrics API
  slug: iota-metrics-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-metrics-api-openapi.yml
- filename: iota-move-utils-api-openapi.yml
  format: yaml
  label: IOTA Move Utils API
  slug: iota-move-utils-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-move-utils-api-openapi.yml
- filename: iota-node-api-openapi.yml
  format: yaml
  label: IOTA Node API
  slug: iota-node-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-node-api-openapi.yml
- filename: iota-read-api-openapi.yml
  format: yaml
  label: IOTA Read API
  slug: iota-read-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-read-api-openapi.yml
- filename: iota-requests-api-openapi.yml
  format: yaml
  label: IOTA Requests API
  slug: iota-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-requests-api-openapi.yml
- filename: iota-transaction-builder-api-openapi.yml
  format: yaml
  label: IOTA Transaction Builder API
  slug: iota-transaction-builder-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-transaction-builder-api-openapi.yml
- filename: iota-users-api-openapi.yml
  format: yaml
  label: IOTA Users API
  slug: iota-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-users-api-openapi.yml
- filename: iota-write-api-openapi.yml
  format: yaml
  label: IOTA Write API
  slug: iota-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-write-api-openapi.yml
- filename: iota-ws-api-openapi.yml
  format: yaml
  label: IOTA Ws API
  slug: iota-ws-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/iota/openapi/iota-ws-api-openapi.yml
consequence_counts:
  physical: 4
  read: 44
  safety-critical: 1
  write: 89
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: IOTA Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /v1/node/shutdown
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /unsafe_requestWithdrawStake
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /unsafe_requestWithdrawTimelockedStake
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /unsafe_transferIota
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /unsafe_transferObject
operation_count: 138
overview: 'IOTA exposes 138 API operations that an AI agent could call, of which 94 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 44 read, 89 write, 4 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: IOTA
provider_slug: iota
slug: iota-agentic-access
source_filename: iota-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/iota-auth-api-openapi.yml, openapi/iota-chains-api-openapi.yml, openapi/iota-coin-query-api-openapi.yml,\n  openapi/iota-corecontracts-api-openapi.yml, openapi/iota-extended-api-openapi.yml, openapi/iota-governance-api-openapi.yml,\n  openapi/iota-health-api-openapi.yml, openapi/iota-metrics-api-openapi.yml, openapi/iota-move-utils-api-openapi.yml,\n  openapi/iota-node-api-openapi.yml, openapi/iota-read-api-openapi.yml, openapi/iota-requests-api-openapi.yml,\n  openapi/iota-transaction-builder-api-openapi.yml, openapi/iota-users-api-openapi.yml, openapi/iota-write-api-openapi.yml,\n  openapi/iota-ws-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 138\n  by_action_class:\n\
  \    acting: 94\n    connected: 44\n  by_consequence:\n    write: 89\n    read: 44\n    safety-critical: 1\n    physical: 4\n  human_in_the_loop_required: 1\noperations:\n- path: /auth\n  method: post\n  operationId: authenticate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/info\n  method: get\n  operationId: authInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain\n  method: get\n  operationId: getChainInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/access-node/{peer}\n  method: delete\n  operationId: removeAccessNode\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/access-node/{peer}\n  method: put\n  operationId: addAccessNode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/activate/{chainID}\n  method: post\n  operationId: activateChain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /v1/chain/callview\n  method: post\n  operationId: callView\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/chainrecord/{chainID}\n  method: post\n  operationId: setChainRecord\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/committee\n  method: get\n  operationId: getCommitteeInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/contracts\n  method: get\n  operationId: getContracts\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/deactivate\n  method: post\n  operationId: deactivateChain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/dump-accounts\n  method: post\n  operationId: dump-accounts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/estimategas-offledger\n  method: post\n  operationId: estimateGasOffledger\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/estimategas-onledger\n  method: post\n  operationId: estimateGasOnledger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/evm\n  method: post\n  operationId: postV1ChainEvm\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/evm/ws\n  method: get\n  operationId: getV1ChainEvmWs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/mempool\n  method: get\n  operationId: getMempoolContents\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/receipts/{requestID}\n  method: get\n  operationId: getReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/requests/{requestID}/wait\n  method: get\n  operationId: waitForRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/rotate\n  method: post\n  operationId: rotateChain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/state/{stateKey}\n  method: get\n  operationId:\
  \ getStateValue\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /iotax_getAllBalances\n  method: post\n  operationId: iotax_getAllBalances\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getAllCoins\n  method: post\n  operationId: iotax_getAllCoins\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getBalance\n  method: post\n  operationId: iotax_getBalance\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getCirculatingSupply\n  method: post\n  operationId: iotax_getCirculatingSupply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getCoinMetadata\n  method: post\n  operationId: iotax_getCoinMetadata\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getCoins\n  method:\
  \ post\n  operationId: iotax_getCoins\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getTotalSupply\n  method: post\n  operationId: iotax_getTotalSupply\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/chain/core/accounts/account/{agentID}/balance\n  method: get\n  operationId: accountsGetAccountBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/core/accounts/account/{agentID}/nonce\n  method:\
  \ get\n  operationId: accountsGetAccountNonce\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/core/accounts/total_assets\n  method: get\n  operationId: accountsGetTotalAssets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/core/blocklog/blocks/latest\n  method: get\n  operationId: blocklogGetLatestBlockInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/core/blocklog/blocks/latest/receipts\n  method: get\n  operationId: blocklogGetRequestReceiptsOfLatestBlock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/core/blocklog/blocks/latest/requestids\n\
  \  method: get\n  operationId: blocklogGetRequestIDsForLatestBlock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/core/blocklog/blocks/{blockIndex}\n  method: get\n  operationId: blocklogGetBlockInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/core/blocklog/blocks/{blockIndex}/receipts\n  method: get\n  operationId: blocklogGetRequestReceiptsOfBlock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/core/blocklog/blocks/{blockIndex}/requestids\n  method: get\n  operationId: blocklogGetRequestIDsForBlock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /v1/chain/core/blocklog/controladdresses\n  method: get\n  operationId: blocklogGetControlAddresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/core/blocklog/events/block/latest\n  method: get\n  operationId: blocklogGetEventsOfLatestBlock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/core/blocklog/events/block/{blockIndex}\n  method: get\n  operationId: blocklogGetEventsOfBlock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/core/blocklog/events/request/{requestID}\n  method: get\n  operationId: blocklogGetEventsOfRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/core/blocklog/requests/{requestID}\n  method: get\n  operationId: blocklogGetRequestReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/core/blocklog/requests/{requestID}/is_processed\n  method: get\n  operationId: blocklogGetRequestIsProcessed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/core/errors/{contractHname}/message/{errorID}\n  method: get\n  operationId: errorsGetErrorMessageFormat\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/core/governance/chainadmin\n  method: get\n  operationId: governanceGetChainAdmin\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/chain/core/governance/chaininfo\n  method: get\n  operationId: governanceGetChainInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /iotax_getCheckpointAddressMetrics\n  method: post\n  operationId: iotax_getCheckpointAddressMetrics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getDynamicFieldObject\n  method: post\n  operationId: iotax_getDynamicFieldObject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getDynamicFieldObjectV2\n  method: post\n  operationId: iotax_getDynamicFieldObjectV2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getDynamicFields\n  method: post\n  operationId: iotax_getDynamicFields\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getLatestAddressMetrics\n  method: post\n  operationId: iotax_getLatestAddressMetrics\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getMoveCallMetrics\n  method: post\n  operationId: iotax_getMoveCallMetrics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getNetworkMetrics\n  method: post\n  operationId: iotax_getNetworkMetrics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getOwnedObjects\n  method: post\n\
  \  operationId: iotax_getOwnedObjects\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getTotalTransactions\n  method: post\n  operationId: iotax_getTotalTransactions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_iotaNamesFindAllRegistrationNFTs\n  method: post\n  operationId: iotax_iotaNamesFindAllRegistrationNFTs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_iotaNamesLookup\n  method: post\n  operationId: iotax_iotaNamesLookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_iotaNamesReverseLookup\n  method: post\n  operationId: iotax_iotaNamesReverseLookup\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_queryEvents\n  method: post\n  operationId: iotax_queryEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_queryTransactionBlocks\n  method: post\n  operationId: iotax_queryTransactionBlocks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_subscribeEvent\n  method: post\n  operationId: iotax_subscribeEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_subscribeTransaction\n  method: post\n  operationId: iotax_subscribeTransaction\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getAllEpochAddressMetrics\n  method: post\n  operationId: iotax_getAllEpochAddressMetrics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getCommitteeInfo\n  method: post\n  operationId: iotax_getCommitteeInfo\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /iotax_getCurrentEpoch\n  method: post\n  operationId: iotax_getCurrentEpoch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getEpochMetrics\n  method: post\n  operationId: iotax_getEpochMetrics\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getEpochs\n  method: post\n  operationId: iotax_getEpochs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getLatestIotaSystemState\n  method: post\n  operationId: iotax_getLatestIotaSystemState\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getLatestIotaSystemStateV2\n  method: post\n  operationId: iotax_getLatestIotaSystemStateV2\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getParticipationMetrics\n  method: post\n  operationId: iotax_getParticipationMetrics\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getReferenceGasPrice\n  method: post\n  operationId: iotax_getReferenceGasPrice\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getStakes\n  method: post\n  operationId: iotax_getStakes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getStakesByIds\n  method: post\n\
  \  operationId: iotax_getStakesByIds\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getTimelockedStakes\n  method: post\n  operationId: iotax_getTimelockedStakes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getTimelockedStakesByIds\n  method: post\n  operationId: iotax_getTimelockedStakesByIds\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /iotax_getValidatorsApy\n  method: post\n  operationId: iotax_getValidatorsApy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metrics/chain/messages\n  method: get\n  operationId: getChainMessageMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metrics/chain/pipe\n  method: get\n  operationId: getChainPipeMetrics\n  x-agentic-access:\n    action-class: connected\n \
  \   consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/metrics/chain/workflow\n  method: get\n  operationId: getChainWorkflowMetrics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /iota_getMoveFunctionArgTypes\n  method: post\n  operationId: iota_getMoveFunctionArgTypes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iota_getNormalizedMoveFunction\n  method: post\n  operationId: iota_getNormalizedMoveFunction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iota_getNormalizedMoveModule\n  method: post\n  operationId: iota_getNormalizedMoveModule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iota_getNormalizedMoveModulesByPackage\n  method: post\n  operationId: iota_getNormalizedMoveModulesByPackage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iota_getNormalizedMoveStruct\n  method: post\n  operationId: iota_getNormalizedMoveStruct\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/node/config\n  method: get\n  operationId: getConfiguration\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/node/dks\n  method: post\n  operationId: generateDKS\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/node/dks/{sharedAddress}\n  method: get\n  operationId: getDKSInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /v1/node/info\n  method: get\n  operationId: getInfo\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/node/owner/certificate\n  method: get\n  operationId: ownerCertificate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/node/peers\n  method: get\n  operationId: getAllPeers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/node/peers/identity\n  method: get\n  operationId: getPeeringIdentity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/node/peers/trusted\n  method: get\n  operationId: getTrustedPeers\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/node/peers/trusted\n  method: post\n  operationId: trustPeer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/node/peers/trusted/{peer}\n  method: delete\n  operationId: distrustPeer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/node/shutdown\n  method: post\n  operationId: shutdownNode\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/node/version\n  method: get\n  operationId: getVersion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /iota_getChainIdentifier\n  method: post\n  operationId: iota_getChainIdentifier\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iota_getCheckpoint\n  method: post\n  operationId: iota_getCheckpoint\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iota_getCheckpoints\n  method: post\n  operationId: iota_getCheckpoints\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iota_getEvents\n  method: post\n  operationId: iota_getEvents\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iota_getLatestCheckpointSequenceNumber\n  method: post\n  operationId: iota_getLatestCheckpointSequenceNumber\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iota_getObject\n  method: post\n  operationId: iota_getObject\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /iota_getProtocolConfig\n  method: post\n  operationId: iota_getProtocolConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\n\n# --- truncated at 32 KB\
  \ (43 KB total) ---\n# Full source: https://artifacts.apis.io/iota/agentic-access/iota-agentic-access.yml\n"
source_yaml_url: https://artifacts.apis.io/iota/agentic-access/iota-agentic-access.yml
summary_line: 138 operations · 94 acting · 1 human-in-the-loop
tags:
- Blockchain
- Distributed Ledger
- Web3
- DeFi
- Cryptocurrency
- Move
- Tangle
---
