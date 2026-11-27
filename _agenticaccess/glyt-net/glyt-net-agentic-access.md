---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 3
api_specs:
- filename: glyt-net-receipts-api-openapi.yml
  format: yaml
  label: Glyt Receipts API
  slug: glyt-net-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glyt-net/openapi/glyt-net-receipts-api-openapi.yml
- filename: glyt-net-requests-api-openapi.yml
  format: yaml
  label: Glyt Requests API
  slug: glyt-net-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glyt-net/openapi/glyt-net-requests-api-openapi.yml
- filename: glyt-net-verify-api-openapi.yml
  format: yaml
  label: Glyt Verify API
  slug: glyt-net-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glyt-net/openapi/glyt-net-verify-api-openapi.yml
- filename: glyt-net-well-known-api-openapi.yml
  format: yaml
  label: Glyt .well Known API
  slug: glyt-net-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/glyt-net/openapi/glyt-net-well-known-api-openapi.yml
consequence_counts:
  read: 3
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Glyt Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Glyt exposes 6 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Glyt
provider_slug: glyt-net
slug: glyt-net-agentic-access
source_filename: glyt-net-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/glyt-net-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 3\n    connected: 3\n  by_consequence:\n    write: 3\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/requests\n  method: post\n  operationId: createApprovalRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/requests/{id}\n  method: get\n  operationId: getApprovalRequest\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/receipts/{id}\n  method: get\n  operationId: getReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/verify\n  method: post\n  operationId: verifyReceipt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/glyt.json\n  method: get\n  operationId: discovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/receipts/{id}/contest\n  method: post\n  operationId: fileContest\n  x-agentic-access:\n \
  \   action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/glyt-net/agentic-access/glyt-net-agentic-access.yml
summary_line: 6 operations · 3 acting
tags:
- Company
- Human-in-the-Loop
- Agent-Approval
- Security
- Automation
---
