---
acting_count: 11
action_class_counts:
  acting: 11
  connected: 5
api_specs:
- filename: keygarden-io-mcp-api-openapi.yml
  format: yaml
  label: KeyGarden MCP API
  slug: keygarden-io-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-mcp-api-openapi.yml
- filename: keygarden-io-packs-api-openapi.yml
  format: yaml
  label: KeyGarden Packs API
  slug: keygarden-io-packs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-packs-api-openapi.yml
- filename: keygarden-io-public-api-openapi.yml
  format: yaml
  label: KeyGarden Public API
  slug: keygarden-io-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-public-api-openapi.yml
- filename: keygarden-io-push-api-openapi.yml
  format: yaml
  label: KeyGarden Push API
  slug: keygarden-io-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-push-api-openapi.yml
- filename: keygarden-io-qr-push-api-openapi.yml
  format: yaml
  label: KeyGarden Qr Push API
  slug: keygarden-io-qr-push-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-qr-push-api-openapi.yml
- filename: keygarden-io-stamp-api-openapi.yml
  format: yaml
  label: KeyGarden Stamp API
  slug: keygarden-io-stamp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-stamp-api-openapi.yml
- filename: keygarden-io-usage-api-openapi.yml
  format: yaml
  label: KeyGarden Usage API
  slug: keygarden-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-usage-api-openapi.yml
- filename: keygarden-io-verify-api-openapi.yml
  format: yaml
  label: KeyGarden Verify API
  slug: keygarden-io-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-verify-api-openapi.yml
- filename: keygarden-io-well-known-api-openapi.yml
  format: yaml
  label: KeyGarden .well Known API
  slug: keygarden-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keygarden-io/openapi/keygarden-io-well-known-api-openapi.yml
consequence_counts:
  physical: 7
  read: 5
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: KeyGarden Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/public/transfer/finish
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/public/transfer/shard
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/public/transfer/start
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/packs/100
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/packs/1000
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/push
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mcp/agents
operation_count: 16
overview: 'KeyGarden exposes 16 API operations that an AI agent could call, of which 11 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 4 write, and 7 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: KeyGarden
provider_slug: keygarden-io
slug: keygarden-io-agentic-access
source_filename: keygarden-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-27'\nmethod: generated\nsource: openapi/keygarden-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    acting: 11\n    connected: 5\n  by_consequence:\n    write: 4\n    physical: 7\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/stamp\n  method: post\n  operationId: stamp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/packs/100\n  method: post\n  operationId: buyPack100\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/packs/1000\n  method: post\n  operationId: buyPack1000\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/transfer/start\n  method: post\n  operationId: transferStart\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/transfer/shard\n  method: post\n  operationId: transferShard\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/transfer/finish\n  method: post\n  operationId: transferFinish\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/public/transfer/download/{token}\n  method: get\n  operationId: transferDownload\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/public/transfer/verify/{record_id}\n  method: get\n  operationId: transferVerify\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/packs\n  method: get\n  operationId: packBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/verify\n  method: post\n  operationId: verify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/usage\n  method: get\n  operationId: usage\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/push\n  method: post\n  operationId: cpPush\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/qr-push/encode\n  method: post\n  operationId: qrPushEncode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/qr-push/verify\n  method: post\n  operationId: qrPushVerify\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/uska-key.json\n  method: get\n  operationId: signingKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp/agents\n  method: post\n  operationId: mcpAgents\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/keygarden-io/agentic-access/keygarden-io-agentic-access.yml
summary_line: 16 operations · 11 acting
tags:
- Company
- Proof-of-Record
- Stamping
- Supply-Chain
- API
---
