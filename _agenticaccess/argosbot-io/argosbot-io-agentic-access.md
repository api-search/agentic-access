---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 9
api_specs:
- filename: argosbot-io-a2a-api-openapi.yml
  format: yaml
  label: Argos Bot A2a API
  slug: argosbot-io-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argosbot-io/openapi/argosbot-io-a2a-api-openapi.yml
- filename: argosbot-io-authorization-api-openapi.yml
  format: yaml
  label: Argos Bot Authorization API
  slug: argosbot-io-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argosbot-io/openapi/argosbot-io-authorization-api-openapi.yml
- filename: argosbot-io-blockchain-data-api-openapi.yml
  format: yaml
  label: Argos Bot Blockchain data API
  slug: argosbot-io-blockchain-data-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argosbot-io/openapi/argosbot-io-blockchain-data-api-openapi.yml
- filename: argosbot-io-jobs-api-openapi.yml
  format: yaml
  label: Argos Bot Jobs API
  slug: argosbot-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argosbot-io/openapi/argosbot-io-jobs-api-openapi.yml
- filename: argosbot-io-lookup-api-openapi.yml
  format: yaml
  label: Argos Bot Lookup API
  slug: argosbot-io-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argosbot-io/openapi/argosbot-io-lookup-api-openapi.yml
- filename: argosbot-io-well-known-api-openapi.yml
  format: yaml
  label: Argos Bot .well Known API
  slug: argosbot-io-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/argosbot-io/openapi/argosbot-io-well-known-api-openapi.yml
consequence_counts:
  physical: 5
  read: 9
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Argos Bot Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /a2a
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/jobs
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/jobs/direct
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/jobs/{id}/next
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/jobs/{id}/resume
operation_count: 17
overview: 'Argos Bot exposes 17 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 3 write, and 5 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Argos Bot
provider_slug: argosbot-io
slug: argosbot-io-agentic-access
source_filename: argosbot-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/argosbot-io-arcus-bridge-lookup-openapi.yml, openapi/argosbot-io-cts-bridge-api-openapi.yml,\n  openapi/argosbot-io-cts-bridge-lookup-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    connected: 9\n    acting: 8\n  by_consequence:\n    read: 9\n    physical: 5\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/lookup\n  method: get\n  operationId: lookupOwnerlessBridgeArcus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: get\n  operationId: getA2AAgentCard\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a2a/docs\n  method: get\n  operationId: getA2ADocumentation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a2a\n  method: post\n  operationId: sendA2ARequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lookup\n  method: get\n  operationId: lookupOwnerlessBridge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/authorization\n  method: post\n  operationId:\
  \ authorizeBridgeJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs\n  method: post\n  operationId: createBridgeJob\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{id}\n  method: get\n  operationId: getBridgeJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{id}/next\n  method: post\n  operationId: prepareBridgeStep\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{id}/arm\n  method: post\n  operationId: armBridgeStep\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{id}/renew\n  method: post\n  operationId: renewBridgeStep\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{id}/transactions\n  method: post\n  operationId: recordBridgeTransaction\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs/{id}/resume\n  method: post\n  operationId: resumeBridgeJob\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/lookup/direct\n  method: get\n  operationId: lookupOwnerlessBridgeDirect\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/direct\n  method: post\n  operationId: createBridgeJobDirect\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/bridge/lookup\n  method: get\n  operationId: lookupOwnerlessBridge\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/bridge/lookup/direct\n  method: get\n  operationId: lookupOwnerlessBridgeDirect\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/argosbot-io/agentic-access/argosbot-io-agentic-access.yml
summary_line: 17 operations · 8 acting
tags:
- Company
- Blockchain
- Cryptocurrency
- Bridge
- Stablecoins
- x402
- MCP
- A2A
- Agentic Payments
---
