---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 14
api_specs:
- filename: appwrite-network-audit-compaction-api-openapi.yml
  format: yaml
  label: NeonLive Audit Compaction API
  slug: appwrite-network-audit-compaction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appwrite-network/openapi/appwrite-network-audit-compaction-api-openapi.yml
- filename: appwrite-network-extract-api-openapi.yml
  format: yaml
  label: NeonLive Extract API
  slug: appwrite-network-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appwrite-network/openapi/appwrite-network-extract-api-openapi.yml
- filename: appwrite-network-health-api-openapi.yml
  format: yaml
  label: NeonLive Health API
  slug: appwrite-network-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appwrite-network/openapi/appwrite-network-health-api-openapi.yml
- filename: appwrite-network-llms-txt-api-openapi.yml
  format: yaml
  label: NeonLive Llms.txt API
  slug: appwrite-network-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appwrite-network/openapi/appwrite-network-llms-txt-api-openapi.yml
- filename: appwrite-network-preflight-api-openapi.yml
  format: yaml
  label: NeonLive Preflight API
  slug: appwrite-network-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appwrite-network/openapi/appwrite-network-preflight-api-openapi.yml
- filename: appwrite-network-preview-api-openapi.yml
  format: yaml
  label: NeonLive Preview API
  slug: appwrite-network-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appwrite-network/openapi/appwrite-network-preview-api-openapi.yml
- filename: appwrite-network-token-risk-api-openapi.yml
  format: yaml
  label: NeonLive Token Risk API
  slug: appwrite-network-token-risk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appwrite-network/openapi/appwrite-network-token-risk-api-openapi.yml
- filename: appwrite-network-verify-endpoint-api-openapi.yml
  format: yaml
  label: NeonLive Verify Endpoint API
  slug: appwrite-network-verify-endpoint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appwrite-network/openapi/appwrite-network-verify-endpoint-api-openapi.yml
- filename: appwrite-network-wallet-intel-api-openapi.yml
  format: yaml
  label: NeonLive Wallet Intel API
  slug: appwrite-network-wallet-intel-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appwrite-network/openapi/appwrite-network-wallet-intel-api-openapi.yml
- filename: appwrite-network-well-known-api-openapi.yml
  format: yaml
  label: NeonLive .well Known API
  slug: appwrite-network-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/appwrite-network/openapi/appwrite-network-well-known-api-openapi.yml
consequence_counts:
  read: 14
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: NeonLive Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'NeonLive exposes 15 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: NeonLive
provider_slug: appwrite-network
slug: appwrite-network-agentic-access
source_filename: appwrite-network-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/appwrite-network-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 14\n    acting: 1\n  by_consequence:\n    read: 14\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/receipt-key.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/x402.json\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/x402\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/x402-trust.txt\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/402index-verify.txt\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/preview\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/preview/{slug}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/preflight\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/token-risk\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/extract\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/verify-endpoint\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/v1/wallet-intel\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/audit-compaction\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/appwrite-network/agentic-access/appwrite-network-agentic-access.yml
summary_line: 15 operations · 1 acting
tags:
- Company
- x402
- Agents
- MCP
- A2A
- Cryptocurrency
- Web3
- Security
- Payments
---
