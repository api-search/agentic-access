---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 2
api_specs:
- filename: slicker-ingestservice-api-openapi.yml
  format: yaml
  label: Slicker Ingest Service API
  slug: slicker-ingestservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slicker/openapi/slicker-ingestservice-api-openapi.yml
- filename: slicker-pause-collection-api-openapi.yml
  format: yaml
  label: Slicker Pause Collection API
  slug: slicker-pause-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slicker/openapi/slicker-pause-collection-api-openapi.yml
- filename: slicker-publicapiservice-api-openapi.yml
  format: yaml
  label: Slicker Public API Service API
  slug: slicker-publicapiservice-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slicker/openapi/slicker-publicapiservice-api-openapi.yml
- filename: slicker-recovery-action-api-openapi.yml
  format: yaml
  label: Slicker Recovery Action API
  slug: slicker-recovery-action-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slicker/openapi/slicker-recovery-action-api-openapi.yml
consequence_counts:
  physical: 3
  read: 2
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Slicker Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /pause_collection
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /recovery_action
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/invoices
operation_count: 7
overview: 'Slicker exposes 7 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 2 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Slicker
provider_slug: slicker
slug: slicker-agentic-access
source_filename: slicker-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/slicker-ingest-openapi.yml, openapi/slicker-merchant-webhook-v1-openapi.yml,\n  openapi/slicker-public-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 5\n    connected: 2\n  by_consequence:\n    physical: 3\n    write: 2\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/invoices\n  method: post\n  operationId: IngestService_IngestInvoices\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /v1/subscriptions\n  method: post\n  operationId: IngestService_IngestSubscriptions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transactions\n  method: post\n  operationId: IngestService_IngestTransactions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/recovery_actions\n  method: get\n  operationId: IngestService_ListRecoveryActions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n     \
  \ max-ttl: 3600\n    audit: none\n- path: /recovery_action\n  method: post\n  operationId: receiveRetryInstructions\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /pause_collection\n  method: post\n  operationId: pauseCollectionRetries\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /recovery_actions\n  method: get\n  operationId: PublicAPIService_ListRecoveryActions\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/slicker/agentic-access/slicker-agentic-access.yml
summary_line: 7 operations · 5 acting
tags:
- Company
- Payments
- Failed Payment Recovery
- Dunning
- Payment Analytics
- Subscriptions
- Billing
- Artificial Intelligence
- MCP
---
