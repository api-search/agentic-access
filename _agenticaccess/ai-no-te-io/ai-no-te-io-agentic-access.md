---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 8
api_specs:
- filename: ai-no-te-io-end-users-api-openapi.yml
  format: yaml
  label: AINS Brain End users API
  slug: ai-no-te-io-end-users-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-no-te-io/openapi/ai-no-te-io-end-users-api-openapi.yml
- filename: ai-no-te-io-memory-api-openapi.yml
  format: yaml
  label: AINS Brain Memory API
  slug: ai-no-te-io-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-no-te-io/openapi/ai-no-te-io-memory-api-openapi.yml
- filename: ai-no-te-io-service-api-openapi.yml
  format: yaml
  label: AINS Brain Service API
  slug: ai-no-te-io-service-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-no-te-io/openapi/ai-no-te-io-service-api-openapi.yml
- filename: ai-no-te-io-sharing-api-openapi.yml
  format: yaml
  label: AINS Brain Sharing API
  slug: ai-no-te-io-sharing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-no-te-io/openapi/ai-no-te-io-sharing-api-openapi.yml
consequence_counts:
  read: 8
  safety-critical: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: AINS Brain Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/users/{user_id}/grants/{grant_id}
operation_count: 14
overview: 'AINS Brain exposes 14 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 5 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AINS Brain
provider_slug: ai-no-te-io
slug: ai-no-te-io-agentic-access
source_filename: ai-no-te-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/ai-no-te-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 8\n    acting: 6\n  by_consequence:\n    read: 8\n    write: 5\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/corrections\n  method: post\n  operationId: correct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memories\n  method: post\n  operationId: retain\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/recall\n  method: post\n  operationId: recall\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/requests/{request_id}\n  method: get\n  operationId: request_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/status\n  method: get\n  operationId: status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users/{user_id}\n  method: delete\n  operationId: delete_user\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/users/{user_id}/access\n  method: get\n  operationId: list_access\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users/{user_id}/export\n  method: get\n  operationId: export_user\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/users/{user_id}/facts\n  method: get\n  operationId: list_facts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users/{user_id}/grants\n  method: get\n  operationId: list_grants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/users/{user_id}/grants\n  method: post\n  operationId: create_grant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/users/{user_id}/grants/{grant_id}\n  method: delete\n  operationId: revoke_grant\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /v1/users/{user_id}/history\n  method: get\n  operationId: history\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ai-no-te-io/agentic-access/ai-no-te-io-agentic-access.yml
summary_line: 14 operations · 6 acting · 1 human-in-the-loop
tags:
- Company
- Artificial Intelligence
- Agents
- Memory
- MCP
- Long-Term Memory
- Privacy
- SDK
---
