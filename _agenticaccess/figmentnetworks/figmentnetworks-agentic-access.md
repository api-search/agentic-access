---
acting_count: 52
action_class_counts:
  acting: 52
  connected: 32
api_specs:
- filename: figmentnetworks-addresses-api-openapi.yml
  format: yaml
  label: Figment Addresses API
  slug: figmentnetworks-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-addresses-api-openapi.yml
- filename: figmentnetworks-avalanche-api-openapi.yml
  format: yaml
  label: Figment Avalanche API
  slug: figmentnetworks-avalanche-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-avalanche-api-openapi.yml
- filename: figmentnetworks-blockfrost-projects-api-openapi.yml
  format: yaml
  label: Figment Blockfrost Projects API
  slug: figmentnetworks-blockfrost-projects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-blockfrost-projects-api-openapi.yml
- filename: figmentnetworks-cardano-api-openapi.yml
  format: yaml
  label: Figment Cardano API
  slug: figmentnetworks-cardano-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-cardano-api-openapi.yml
- filename: figmentnetworks-cosmos-api-openapi.yml
  format: yaml
  label: Figment Cosmos API
  slug: figmentnetworks-cosmos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-cosmos-api-openapi.yml
- filename: figmentnetworks-ethereum-api-openapi.yml
  format: yaml
  label: Figment Ethereum API
  slug: figmentnetworks-ethereum-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-ethereum-api-openapi.yml
- filename: figmentnetworks-near-api-openapi.yml
  format: yaml
  label: Figment NEAR API
  slug: figmentnetworks-near-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-near-api-openapi.yml
- filename: figmentnetworks-polkadot-api-openapi.yml
  format: yaml
  label: Figment Polkadot API
  slug: figmentnetworks-polkadot-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-polkadot-api-openapi.yml
- filename: figmentnetworks-polygon-api-openapi.yml
  format: yaml
  label: Figment Polygon API
  slug: figmentnetworks-polygon-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-polygon-api-openapi.yml
- filename: figmentnetworks-rewards-api-openapi.yml
  format: yaml
  label: Figment Rewards API
  slug: figmentnetworks-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-rewards-api-openapi.yml
- filename: figmentnetworks-solana-api-openapi.yml
  format: yaml
  label: Figment Solana API
  slug: figmentnetworks-solana-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-solana-api-openapi.yml
- filename: figmentnetworks-stablecoins-api-openapi.yml
  format: yaml
  label: Figment Stablecoins API
  slug: figmentnetworks-stablecoins-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-stablecoins-api-openapi.yml
- filename: figmentnetworks-statements-api-openapi.yml
  format: yaml
  label: Figment Statements API
  slug: figmentnetworks-statements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-statements-api-openapi.yml
- filename: figmentnetworks-sui-api-openapi.yml
  format: yaml
  label: Figment Sui API
  slug: figmentnetworks-sui-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-sui-api-openapi.yml
- filename: figmentnetworks-validators-api-openapi.yml
  format: yaml
  label: Figment Validators API
  slug: figmentnetworks-validators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/figmentnetworks/openapi/figmentnetworks-validators-api-openapi.yml
consequence_counts:
  physical: 7
  read: 32
  safety-critical: 1
  write: 44
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Figment Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /polkadot/nomination_proxy/revoke_proxy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cardano/transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cardano/withdraw_rewards
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /cosmos/transfer
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /near/withdraw
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /opentrade/vaults/{vault_address}/deposit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /solana/withdraw
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /sui/withdraw
operation_count: 84
overview: 'Figment exposes 84 API operations that an AI agent could call, of which 52 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 32 read, 44 write, 7 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Figment
provider_slug: figmentnetworks
slug: figmentnetworks-agentic-access
source_filename: figmentnetworks-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-01'\nmethod: generated\nsource: openapi/figmentnetworks-figment-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 84\n  by_action_class:\n    acting: 52\n    connected: 32\n  by_consequence:\n    write: 44\n    read: 32\n    physical: 7\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /addresses\n  method: post\n  operationId: tracked-address-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /addresses\n  method: get\n  operationId: get-addresses\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /addresses/fee_history\n  method: get\n  operationId: get-address-fee-history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /avalanche/broadcast\n  method: post\n  operationId: broadcast-avalanche-tx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /avalanche/delegate\n  method: post\n  operationId: build-avalanche-delegate-tx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /avalanche/export\n  method: post\n  operationId: build-avalanche-export-tx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /avalanche/import\n  method: post\n  operationId: build-avalanche-import-tx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /avalanche/rewards\n  method: post\n  operationId: get-avalanche-rewards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /avalanche/self_bond\n  method: post\n  operationId: build-avalanche-self-bond-tx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cardano/blockfrost_projects\n  method: post\n  operationId: add-blockfrost-project\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cardano/blockfrost_projects\n  method: get\n  operationId: get-blockfrost-projects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /cardano/blockfrost_projects/{id}\n  method: delete\n  operationId: remove-blockfrost-projects\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cardano/broadcast\n  method: post\n  operationId: cardano-broadcast-transaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cardano/broadcast/fireblocks\n  method: post\n  operationId: cardano-broadcast-fireblocks-transaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cardano/delegate\n  method: post\n  operationId: cardano-delegate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cardano/epochs/{epoch_number}\n  method: get\n  operationId: cardano-epoch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cardano/pools\n  method: get\n  operationId: cardano-pools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cardano/rewards\n  method:\
  \ post\n  operationId: ada-rewards\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cardano/rewards_all\n  method: post\n  operationId: get-cardano-rewards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cardano/rewards_rates\n  method: get\n  operationId: get-cardano-rewards-rates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cardano/rewards_withdrawals\n  method: get\n  operationId: cardano-rewards-withdrawals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /cardano/transfer\n  method: post\n  operationId: cardano-transfer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cardano/transfers\n  method: get\n  operationId: cardano-transfers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /cardano/unstake\n  method: post\n  operationId: cardano-unstake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /cardano/withdraw_rewards\n  method: post\n  operationId: cardano-withdraw-rewards\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cosmos/broadcast\n  method: post\n  operationId: broadcast-cosmos-tx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cosmos/claim_rewards\n  method: post\n  operationId: createCosmosClaimRewardsTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cosmos/delegate\n  method: post\n  operationId: createCosmosDelegateTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cosmos/rewards\n  method: post\n  operationId: atom-rewards\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cosmos/transfer\n  method: post\n  operationId: createCosmosTransferTransaction\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /cosmos/undelegate\n  method: post\n  operationId: createCosmosUndelegateTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ethereum/activities\n  method: get\n  operationId: ethereum-activities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ethereum/activities/{id}\n  method: get\n  operationId: ethereum-activity-v2\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ethereum/broadcast\n  method: post\n  operationId: broadcast-staking-tx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ethereum/broadcast_exit_message\n  method: post\n  operationId: broadcast-exit-message\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ethereum/compound\n  method: post\n  operationId: ethereum-compound-transaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ethereum/consolidation\n  method: post\n  operationId: ethereum-consolidation-transaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ethereum/network_estimates\n  method: get\n  operationId: ethereum-network-estimates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ethereum/rewards\n  method: post\n  operationId: eth-rewards\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ethereum/rewards_net\n  method: post\n  operationId: get-ethereum-net-rewards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ethereum/rewards_rates\n  method: get\n  operationId: eth-rewards-rates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ethereum/validators\n  method: get\n  operationId: get-validators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ethereum/validators/0x02\n  method: post\n  operationId: create-pectra-validators\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ethereum/validators/exits\n  method: post\n  operationId: exit-validators\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ethereum/validators/{pubkey}\n  method: get\n  operationId: get-validator\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ethereum/validators_summary\n  method: get\n  operationId: ethereum-validators-summary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /ethereum/withdrawal\n  method: post\n  operationId: ethereum-withdrawal-transaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ethereum/withdrawals\n  method: post\n  operationId: eth-withdrawals\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /near/broadcast\n  method: post\n  operationId: near-broadcast-tx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /near/delegate\n  method: post\n  operationId: near-delegate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /near/rewards\n  method: post\n  operationId: near-rewards\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /near/stakes\n  method: get\n  operationId: near-get-stakes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /near/undelegate\n  method: post\n  operationId: near-undelegate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /near/withdraw\n  method: post\n  operationId: near-withdraw\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /opentrade/rewards\n  method: post\n  operationId: get-opentrade-rewards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /opentrade/vaults/{vault_address}/approve\n  method: post\n  operationId: opentrade-approve-tx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /opentrade/vaults/{vault_address}/balances/{address}\n  method: get\n  operationId: opentrade-get-address-balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /opentrade/vaults/{vault_address}/deposit\n  method: post\n  operationId: opentrade-deposit-tx\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /opentrade/vaults/{vault_address}/redeem\n  method: post\n  operationId: opentrade-redeem-tx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /opentrade/{vault_address}/apr\n  method: get\n  operationId: opentrade-apr\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /polkadot/nomination_proxy\n  method: post\n  operationId: polkadot-add-nomination-proxy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /polkadot/nomination_proxy/revoke_proxy\n  method: post\n  operationId: polkadot-revoke-nomination-proxy\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /polkadot/rewards\n  method: post\n  operationId: polkadot-rewards\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /polkadot/rewards_rates\n  method: get\n  operationId: polkadot-rewards-rates\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /polygon/rewards\n  method: post\n  operationId: matic-rewards\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solana/activities\n  method: get\n  operationId: solana-activities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solana/activities/{id}\n  method: get\n  operationId: get-solana-activity\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solana/broadcast\n  method: post\n  operationId: solana-broadcast\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solana/merge\n  method: post\n  operationId: build-solana-merge-tx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solana/rewards\n  method: post\n  operationId: sol-rewards\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solana/rewards_rates\n  method: get\n  operationId: sol-rewards-rates\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solana/split\n  method: post\n  operationId: build-solana-split-tx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solana/stake\n  method: post\n  operationId: solana-stake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solana/stakes\n  method: get\n  operationId: solana-stakes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /solana/undelegate\n  method: post\n  operationId: solana-undelegate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /solana/withdraw\n  method: post\n  operationId: solana-withdraw\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /statements\n  method: get\n  operationId: get-statements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /sui/broadcast\n  method: post\n  operationId: broadcast-sui-tx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sui/rewards\n  method: post\n  operationId: get-sui-rewards\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sui/rewards_rates\n  method: get\n  operationId: get-sui-rewards-rates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sui/stake\n  method: post\n  operationId: build-sui-stake-tx\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n   \
  \ audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sui/stakes\n  method: get\n  operationId: sui-get-stakes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sui/withdraw\n  method: post\n  operationId: sui-withdraw-tx\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /validators\n  method: get\n  operationId: list-validators\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n"
source_yaml_url: https://artifacts.apis.io/figmentnetworks/agentic-access/figmentnetworks-agentic-access.yml
summary_line: 84 operations · 52 acting · 1 human-in-the-loop
tags:
- Staking
- Developers
- Ethereum
- Solana
- Polkadot
---
