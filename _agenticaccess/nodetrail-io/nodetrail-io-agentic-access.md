---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 11
api_specs:
- filename: nodetrail-io-feetrail-api-openapi.yml
  format: yaml
  label: Nodetrail Feetrail API
  slug: nodetrail-io-feetrail-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodetrail-io/openapi/nodetrail-io-feetrail-api-openapi.yml
- filename: nodetrail-io-payee-api-openapi.yml
  format: yaml
  label: Nodetrail Payee API
  slug: nodetrail-io-payee-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodetrail-io/openapi/nodetrail-io-payee-api-openapi.yml
- filename: nodetrail-io-solana-api-openapi.yml
  format: yaml
  label: Nodetrail Solana API
  slug: nodetrail-io-solana-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodetrail-io/openapi/nodetrail-io-solana-api-openapi.yml
- filename: nodetrail-io-x402-api-openapi.yml
  format: yaml
  label: Nodetrail X402 API
  slug: nodetrail-io-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodetrail-io/openapi/nodetrail-io-x402-api-openapi.yml
consequence_counts:
  read: 11
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Nodetrail Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 13
overview: 'Nodetrail exposes 13 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nodetrail
provider_slug: nodetrail-io
slug: nodetrail-io-agentic-access
source_filename: nodetrail-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/nodetrail-io-feetrail-openapi.yml, openapi/nodetrail-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 11\n    acting: 2\n  by_consequence:\n    read: 11\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/x402/v1/feetrail\n  method: get\n  operationId: feeTrailX402\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/feetrail\n  method: get\n  operationId: feeTrailRest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/feetrail?op=hooks\n  method: post\n  operationId: createFeeTrailWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/feetrail?op=hooks\n  method: get\n  operationId: listFeeTrailWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/feetrail?op=hooks\n  method: delete\n  operationId: deleteFeeTrailWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/v1/info\n  method:\
  \ get\n  operationId: getX402Info\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/v1/scan/token\n  method: get\n  operationId: scanToken\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/v1/scan/wallet\n  method: get\n  operationId: scanWallet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/v1/scan/dev\n  method: get\n  operationId: scanDeep\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/v1/scan/trio\n  method: get\n  operationId: scanTrio\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/v1/fee-trail\n  method: get\n  operationId: feeTrail\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/v1/launch-block\n  method: get\n  operationId: launchBlock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/x402/v1/payee-check\n  method: get\n  operationId: payeeCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nodetrail-io/agentic-access/nodetrail-io-agentic-access.yml
summary_line: 13 operations · 2 acting
tags:
- Company
- Blockchain
- Cryptocurrency
- Token Scanning
- Wallets
- Risk Management
- x402
- MCP
- AI Agents
- Solana
---
