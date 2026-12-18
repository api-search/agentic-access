---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 85
api_specs:
- filename: fluid-io-blocknumber-api-openapi.yml
  format: yaml
  label: Fluid BLOCKNUMBER API
  slug: fluid-io-blocknumber-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-blocknumber-api-openapi.yml
- filename: fluid-io-borrowing-api-openapi.yml
  format: yaml
  label: Fluid BORROWING API
  slug: fluid-io-borrowing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-borrowing-api-openapi.yml
- filename: fluid-io-chainid-api-openapi.yml
  format: yaml
  label: Fluid CHAINID API
  slug: fluid-io-chainid-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-chainid-api-openapi.yml
- filename: fluid-io-dex-transactions-api-openapi.yml
  format: yaml
  label: Fluid DEX TRANSACTIONS API
  slug: fluid-io-dex-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-dex-transactions-api-openapi.yml
- filename: fluid-io-dexes-api-openapi.yml
  format: yaml
  label: Fluid DEXES API
  slug: fluid-io-dexes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-dexes-api-openapi.yml
- filename: fluid-io-etherfi-api-openapi.yml
  format: yaml
  label: Fluid ETHERFI API
  slug: fluid-io-etherfi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-etherfi-api-openapi.yml
- filename: fluid-io-fluid-api-api-openapi.yml
  format: yaml
  label: Fluid Fluid API
  slug: fluid-io-fluid-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-fluid-api-api-openapi.yml
- filename: fluid-io-fluid-tokens-api-openapi.yml
  format: yaml
  label: Fluid FLUID TOKENS API
  slug: fluid-io-fluid-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-fluid-tokens-api-openapi.yml
- filename: fluid-io-ip-api-openapi.yml
  format: yaml
  label: Fluid Ip API
  slug: fluid-io-ip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-ip-api-openapi.yml
- filename: fluid-io-kelp-api-openapi.yml
  format: yaml
  label: Fluid KELP API
  slug: fluid-io-kelp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-kelp-api-openapi.yml
- filename: fluid-io-lending-api-openapi.yml
  format: yaml
  label: Fluid LENDING API
  slug: fluid-io-lending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-lending-api-openapi.yml
- filename: fluid-io-liquidity-api-openapi.yml
  format: yaml
  label: Fluid LIQUIDITY API
  slug: fluid-io-liquidity-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-liquidity-api-openapi.yml
- filename: fluid-io-liquidity-tokens-api-openapi.yml
  format: yaml
  label: Fluid LIQUIDITY TOKENS API
  slug: fluid-io-liquidity-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-liquidity-tokens-api-openapi.yml
- filename: fluid-io-nfts-api-openapi.yml
  format: yaml
  label: Fluid NFTS API
  slug: fluid-io-nfts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-nfts-api-openapi.yml
- filename: fluid-io-rewards-api-openapi.yml
  format: yaml
  label: Fluid REWARDS API
  slug: fluid-io-rewards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-rewards-api-openapi.yml
- filename: fluid-io-smart-lending-api-openapi.yml
  format: yaml
  label: Fluid SMART LENDING API
  slug: fluid-io-smart-lending-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-smart-lending-api-openapi.yml
- filename: fluid-io-staking-apr-api-openapi.yml
  format: yaml
  label: Fluid STAKING APR API
  slug: fluid-io-staking-apr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-staking-apr-api-openapi.yml
- filename: fluid-io-stats-api-openapi.yml
  format: yaml
  label: Fluid STATS API
  slug: fluid-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-stats-api-openapi.yml
- filename: fluid-io-tokens-api-openapi.yml
  format: yaml
  label: Fluid TOKENS API
  slug: fluid-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-tokens-api-openapi.yml
- filename: fluid-io-users-api-openapi.yml
  format: yaml
  label: Fluid USERS API
  slug: fluid-io-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-users-api-openapi.yml
- filename: fluid-io-vaults-api-openapi.yml
  format: yaml
  label: Fluid VAULTS API
  slug: fluid-io-vaults-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fluid-io/openapi/fluid-io-vaults-api-openapi.yml
consequence_counts:
  read: 85
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Fluid Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 90
overview: 'Fluid exposes 90 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 85 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Fluid
provider_slug: fluid-io
slug: fluid-io-agentic-access
source_filename: fluid-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/fluid-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 90\n  by_action_class:\n    connected: 85\n    acting: 5\n  by_consequence:\n    read: 85\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /{chainId}/users/{user}/forks\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/users/{user}/forks\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /{chainId}/users/{user}/forks/{forkId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/users/{user}/forks/{forkId}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{chainId}/users/{user}/forks/{forkId}/balances\n  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{chainId}/users/{user}/forks/{forkId}/erc20-balances\n\
  \  method: patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{chainId}/users/{user}/forks/{forkId}/transactions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/users/{user}/virtual-networks\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/users/{user}/virtual-networks\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n    \
  \  triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /{chainId}/stats/nfts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/stats/nfts/types\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/stats/nfts/top-ticks\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{chainId}/stats/vault-positions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{chainId}/stats/vault-positions/symbols\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{chainId}/stats/vault-positions/top-ticks\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/tokens\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/tokens/{address}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/staking-apr\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n \
  \   token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/users/{user}/positions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/users/{user}/positions/{position}/transfers\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/users/{user}/positions/{position}/earnings\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/users/{user}/lending-transfers\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/liquidity/tokens\n  method: get\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/users/{user}/rewards\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/users/{user}/reward-claims\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/rewards/top-collectors\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/rewards/overall-top-collectors\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/fluid-tokens/{id}/apr-history\n  method: get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/liquidity-tokens/{id}/apr-history\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{chainId}/dexes/stats/tickers\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{chainId}/dexes/coingecko/tickers\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{chainId}/dexes/cmc/tickers\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{chainId}/dexes/stats\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{chainId}/dexes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{chainId}/dexes/apy\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{chainId}/dexes/{address}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{chainId}/dexes/{address}/apy\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{chainId}/dexes/{address}/stats\n  method:\
  \ get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{chainId}/dexes/{address}/historical-stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/blocknumber\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/dexes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/nfts/level-1/users/{user}/eligible\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/nfts/level-2/users/{user}/eligible\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/nfts/{community}/users/{user}/eligible\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ip\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{chainId}/vaults\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{chainId}/vaults/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{chainId}/users/{user}/nfts\n  method: get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{chainId}/nfts/{nft}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{chainId}/vaults/{idOrAddress}/oracle\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{chainId}/vaults/{id}/apr-history\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/borrowing/{chainId}/vaults\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/borrowing/{chainId}/vaults/{id}\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/borrowing/{chainId}/users/{user}/nfts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/borrowing/{chainId}/nfts/{nft}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/borrowing/{chainId}/vaults/{idOrAddress}/oracle\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/borrowing/{chainId}/vaults/{id}/apr-history\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /{chainId}/vaults\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/vaults/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/vaults/{idOrAddress}/nfts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/vaults/{idOrAddress}/oracle\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/users/{user}/nfts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n  \
  \  audit: none\n- path: /{chainId}/nfts/{nft}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{version}/{chainId}/vaults\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{version}/{chainId}/vaults/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{version}/{chainId}/users/{user}/nfts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{version}/{chainId}/nfts/{nft}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /{version}/{chainId}/vaults/{idOrAddress}/nfts\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{version}/{chainId}/vaults/{idOrAddress}/oracle\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/lending/{chainId}/tokens\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/lending/{chainId}/tokens/{address}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/lending/{chainId}/users/{user}/positions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/lending/{chainId}/users/{user}/positions/{position}/transfers\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/lending/{chainId}/users/{user}/positions/{position}/earnings\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/smart-lending/{chainId}/tokens\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/smart-lending/{chainId}/users/{user}/positions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/smart-lending/{chainId}/tokens/{id}/apr-history\n\
  \  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/etherfi/weeth/effective-balances\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/etherfi/weeths/effective-balances\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/etherfi/ebtc/effective-balances\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /{chainId}/kelp/rseth/effective-balances\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n- path: /v2/dex-transactions\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /binance/lending/rewards\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{chainId}/lite-dexes\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/{chainId}/lite-dexes/{dexId}/historical-stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gecko-terminal/{chainId}/latest-block\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /gecko-terminal/{chainId}/asset\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gecko-terminal/{chainId}/pair\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gecko-terminal/{chainId}/events\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fluid-io/agentic-access/fluid-io-agentic-access.yml
summary_line: 90 operations · 5 acting
tags:
- Company
- DeFi
- Lending
- Decentralized Exchange
- Blockchain
- Ethereum
- Smart Contracts
- Cryptocurrency
---
