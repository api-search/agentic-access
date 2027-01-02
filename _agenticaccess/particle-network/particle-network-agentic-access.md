---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 6
api_specs:
- filename: particle-network-particle-network-enhanced-rpc-api-openapi.yml
  format: yaml
  label: Particle Network Particle Network Enhanced RPC API
  slug: particle-network-particle-network-enhanced-rpc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/particle-network/openapi/particle-network-particle-network-enhanced-rpc-api-openapi.yml
consequence_counts:
  read: 6
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Particle Network Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'Particle Network exposes 12 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Particle Network
provider_slug: particle-network
slug: particle-network-agentic-access
source_filename: particle-network-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: generated\nsource: openapi/evm-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    acting: 6\n    connected: 6\n  by_consequence:\n    write: 6\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /#particle_abi_encodeFunctionCall\n  method: post\n  operationId: abiEncodeFunctionCall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#particle_abi_getContractAbi\n  method: post\n  operationId: getContractABI\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#particle_crosschain_getNFTs\n  method: post\n  operationId: crosschainGetNFTs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#particle_deserializeTransaction\n  method: post\n  operationId: deserializeTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#particle_getTokensAndNFTs\n  method: post\n  operationId: getTokensAndNFTs\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#particle_getTokens\n  method: post\n  operationId: getTokens\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /#particle_getNFTs\n  method: post\n  operationId: getNFTs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#particle_getPrice\n  method: post\n  operationId: getPrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /#particle_getTransactionsByAddress\n  method: post\n  operationId: getTransactionsByAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#particle_getPendingTransactionsByAddress\n  method: post\n  operationId: getPendingTransactionsByAddress\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#particle_getLatestBlock\n  method: post\n  operationId: getLatestBlock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /#particle_suggestedGasFees\n  method: post\n  operationId: suggestedGasFees\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/particle-network/agentic-access/particle-network-agentic-access.yml
summary_line: 12 operations · 6 acting
tags:
- Company
- Web3
- Blockchain
- Payments
- SDK
---
