---
acting_count: 0
action_class_counts:
  connected: 20
api_specs:
- filename: altscan-io-addresses-api-openapi.yml
  format: yaml
  label: Altscan Addresses API
  slug: altscan-io-addresses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-addresses-api-openapi.yml
- filename: altscan-io-blocks-api-openapi.yml
  format: yaml
  label: Altscan Blocks API
  slug: altscan-io-blocks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-blocks-api-openapi.yml
- filename: altscan-io-bnbscan-com-rest-api-api-openapi.yml
  format: yaml
  label: Altscan BNBScan.com REST API
  slug: altscan-io-bnbscan-com-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-bnbscan-com-rest-api-api-openapi.yml
- filename: altscan-io-contracts-api-openapi.yml
  format: yaml
  label: Altscan Contracts API
  slug: altscan-io-contracts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-contracts-api-openapi.yml
- filename: altscan-io-ethscan-io-rest-api-api-openapi.yml
  format: yaml
  label: Altscan EthScan.io REST API
  slug: altscan-io-ethscan-io-rest-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-ethscan-io-rest-api-api-openapi.yml
- filename: altscan-io-stats-api-openapi.yml
  format: yaml
  label: Altscan Stats API
  slug: altscan-io-stats-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-stats-api-openapi.yml
- filename: altscan-io-tokens-api-openapi.yml
  format: yaml
  label: Altscan Tokens API
  slug: altscan-io-tokens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-tokens-api-openapi.yml
- filename: altscan-io-transactions-api-openapi.yml
  format: yaml
  label: Altscan Transactions API
  slug: altscan-io-transactions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/altscan-io/openapi/altscan-io-transactions-api-openapi.yml
consequence_counts:
  read: 20
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Altscan Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 20
overview: 'Altscan exposes 20 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 20 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Altscan
provider_slug: altscan-io
slug: altscan-io-agentic-access
source_filename: altscan-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/altscan-io-bnbscan-openapi.yml, openapi/altscan-io-ethscan-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 20\n  by_action_class:\n    connected: 20\n  by_consequence:\n    read: 20\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/blocks\n  method: get\n  operationId: listBlocks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/blocks/{number}\n\
  \  method: get\n  operationId: getBlock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transactions\n  method: get\n  operationId: listTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transactions/{hash}\n  method: get\n  operationId: getTransaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/addresses/{address}\n  method: get\n  operationId: getAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tokens\n  method: get\n  operationId: listTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tokens/{contract}\n  method: get\n  operationId: getToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contracts/{address}\n  method: get\n  operationId: getContract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api\n  method: get\n  operationId: etherscanCompatible\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/stats\n  method: get\n  operationId: getStats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/blocks\n  method: get\n  operationId: listBlocks\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/blocks/{number}\n  method: get\n  operationId: getBlock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transactions\n  method: get\n  operationId: listTransactions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transactions/{hash}\n  method: get\n  operationId: getTransaction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/addresses/{address}\n  method: get\n  operationId: getAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /api/v1/tokens\n  method: get\n  operationId: listTokens\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tokens/{contract}\n  method: get\n  operationId: getToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contracts/{address}\n  method: get\n  operationId: getContract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api\n  method: get\n  operationId: etherscanCompatible\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/altscan-io/agentic-access/altscan-io-agentic-access.yml
summary_line: 20 operations
tags:
- Company
- Blockchain
- Block Explorer
- Ethereum
- BNB Chain
- Open Source
- Web3
- MCP
---
