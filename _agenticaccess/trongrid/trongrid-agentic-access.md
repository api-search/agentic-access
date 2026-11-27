---
acting_count: 0
action_class_counts:
  connected: 18
api_specs:
- filename: trongrid-accounts-api-openapi.yml
  format: yaml
  label: TronGrid Accounts API
  slug: trongrid-accounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trongrid/openapi/trongrid-accounts-api-openapi.yml
- filename: trongrid-assets-api-openapi.yml
  format: yaml
  label: TronGrid Assets API
  slug: trongrid-assets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trongrid/openapi/trongrid-assets-api-openapi.yml
- filename: trongrid-blocks-api-openapi.yml
  format: yaml
  label: TronGrid Blocks API
  slug: trongrid-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trongrid/openapi/trongrid-blocks-api-openapi.yml
- filename: trongrid-contracts-api-openapi.yml
  format: yaml
  label: TronGrid Contracts API
  slug: trongrid-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trongrid/openapi/trongrid-contracts-api-openapi.yml
- filename: trongrid-transactions-api-openapi.yml
  format: yaml
  label: TronGrid Transactions API
  slug: trongrid-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trongrid/openapi/trongrid-transactions-api-openapi.yml
- filename: trongrid-trc20-api-openapi.yml
  format: yaml
  label: TronGrid Trc20 API
  slug: trongrid-trc20-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trongrid/openapi/trongrid-trc20-api-openapi.yml
consequence_counts:
  read: 18
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TronGrid Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'TronGrid exposes 18 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TronGrid
provider_slug: trongrid
slug: trongrid-agentic-access
source_filename: trongrid-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-16'\nmethod: generated\nsource: openapi/trongrid-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 18\n  by_consequence:\n    read: 18\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/accounts/{address}\n  method: get\n  operationId: get-account-info-by-address\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{address}/transactions\n  method: get\n  operationId: get-transaction-info-by-account-address\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/accounts/{address}/transactions/trc20\n  method: get\n  operationId: get-trc20-transaction-info-by-account-address\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{address}/internal-transactions\n  method: get\n  operationId: get-internal-transactions-by-address\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transactions/{transactionId}/internal-transactions\n  method: get\n  operationId: get-internal-transactions-by-transactionid\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assets\n  method: get\n  operationId: list-all-assets-trc10-tokens-on-chain\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assets/{name}/list\n  method: get\n  operationId: get-asset-by-name\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/assets/{identifier}\n  method: get\n  operationId: get-asset-by-id-or-issuer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contracts/{contractAddress}/transactions\n  method: get\n  operationId: get-transaction-info-by-contract-address\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contracts/{contractAddress}/tokens\n  method: get\n  operationId: get-trc20-token-holder-balances\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transactions/{transactionID}/events\n  method: get\n  operationId: get-events-by-transaction-id\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contracts/{address}/events\n  method: get\n  operationId: get-events-by-contract-address\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blocks/{block_number}/events\n  method: get\n  operationId: get-events-by-block-number\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/blocks/latest/events\n  method: get\n  operationId: get-events-by-latest-block\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/blocks/{blockNum}/stats\n  method: get\n  operationId: get-block-statistics\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/accounts/{address}/trc20/balance\n  method: get\n  operationId: get_v1-accounts-address-trc20-balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/contracts/{contractAddress}/internal-transactions\n  method: get\n  operationId: get-internal-transactions-by-contract-address\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/trc20/info\n  method: get\n  operationId: get_v1-trc20-info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/trongrid/agentic-access/trongrid-agentic-access.yml
summary_line: 18 operations
tags:
- Blockchain
- Developer Tools
- Decentralized Applications
- TRON
- BTTC
---
