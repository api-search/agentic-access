---
acting_count: 0
action_class_counts:
  connected: 13
api_specs:
- filename: cleartracedata-com-contract-intelligence-api-openapi.yml
  format: yaml
  label: ClearTrace Contract Intelligence API
  slug: cleartracedata-com-contract-intelligence-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleartracedata-com/openapi/cleartracedata-com-contract-intelligence-api-openapi.yml
- filename: cleartracedata-com-core-data-api-openapi.yml
  format: yaml
  label: ClearTrace Core Data API
  slug: cleartracedata-com-core-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleartracedata-com/openapi/cleartracedata-com-core-data-api-openapi.yml
- filename: cleartracedata-com-execution-benchmarks-api-openapi.yml
  format: yaml
  label: ClearTrace Execution Benchmarks API
  slug: cleartracedata-com-execution-benchmarks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleartracedata-com/openapi/cleartracedata-com-execution-benchmarks-api-openapi.yml
- filename: cleartracedata-com-live-feed-api-openapi.yml
  format: yaml
  label: ClearTrace Live Feed API
  slug: cleartracedata-com-live-feed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleartracedata-com/openapi/cleartracedata-com-live-feed-api-openapi.yml
- filename: cleartracedata-com-network-status-api-openapi.yml
  format: yaml
  label: ClearTrace Network Status API
  slug: cleartracedata-com-network-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cleartracedata-com/openapi/cleartracedata-com-network-status-api-openapi.yml
consequence_counts:
  read: 13
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ClearTrace Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'ClearTrace exposes 13 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 13 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ClearTrace
provider_slug: cleartracedata-com
slug: cleartracedata-com-agentic-access
source_filename: cleartracedata-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/cleartracedata-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 13\n  by_consequence:\n    read: 13\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/protocols\n  method: get\n  operationId: get_protocols_api_v1_protocols_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/transactions\n  method: get\n  operationId: get_recent_transactions_api_v1_transactions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/v1/contract/{address}/profile\n  method: get\n  operationId: get_contract_profile_api_v1_contract__address__profile_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/contract/{address}/attribution\n  method: get\n  operationId: get_address_attribution_api_v1_contract__address__attribution_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tx/{tx_hash}\n  method: get\n  operationId: get_tx_attribution_api_v1_tx__tx_hash__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/gas\n  method: get\n  operationId: get_gas_prices_api_v1_gas_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/labels\n  method: get\n  operationId: get_contract_labels_api_v1_labels_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/attribution\n  method: get\n  operationId: get_attribution_api_v1_attribution_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mev/sandwiches\n  method: get\n  operationId: get_sandwiches_api_v1_mev_sandwiches_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/revert-rates\n  method: get\n  operationId: get_revert_rates_api_v1_revert_rates_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n    \
  \  max-ttl: 3600\n    audit: none\n- path: /api/v1/flows\n  method: get\n  operationId: get_routing_flows_api_v1_flows_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keys\n  method: get\n  operationId: api_key_howto_api_v1_keys_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/keys\n  method: post\n  operationId: create_api_key_api_v1_keys_post\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/cleartracedata-com/agentic-access/cleartracedata-com-agentic-access.yml
summary_line: 13 operations
tags:
- Company
- Blockchain
- DeFi
- Decentralized Exchange
- Analytics
- On-Chain Data
- MEV
- Benchmarks
---
