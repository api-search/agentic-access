---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 3
api_specs:
- filename: verifiedstate-ai-memory-api-openapi.yml
  format: yaml
  label: VerifiedState Memory API
  slug: verifiedstate-ai-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedstate-ai/openapi/verifiedstate-ai-memory-api-openapi.yml
- filename: verifiedstate-ai-observability-api-openapi.yml
  format: yaml
  label: VerifiedState Observability API
  slug: verifiedstate-ai-observability-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedstate-ai/openapi/verifiedstate-ai-observability-api-openapi.yml
- filename: verifiedstate-ai-verification-api-openapi.yml
  format: yaml
  label: VerifiedState Verification API
  slug: verifiedstate-ai-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/verifiedstate-ai/openapi/verifiedstate-ai-verification-api-openapi.yml
consequence_counts:
  read: 3
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: VerifiedState Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'VerifiedState exposes 7 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: VerifiedState
provider_slug: verifiedstate-ai
slug: verifiedstate-ai-agentic-access
source_filename: verifiedstate-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/verifiedstate-ai-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 4\n    connected: 3\n  by_consequence:\n    write: 4\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /ingest\n  method: post\n  operationId: ingestContent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /query\n  method: post\n  operationId: queryMemory\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verify\n  method: post\n  operationId: verifyAssertion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extract\n  method: post\n  operationId: extractAssertions\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /stream\n  method: post\n  operationId: streamIngest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /receipt/{receipt_id}\n  method: get\n  operationId: getReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health/{namespace_id}\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/verifiedstate-ai/agentic-access/verifiedstate-ai-agentic-access.yml
summary_line: 7 operations · 4 acting
tags:
- Artificial Intelligence
- Platform
- State Management
- Agents
- Trusted Data
---
