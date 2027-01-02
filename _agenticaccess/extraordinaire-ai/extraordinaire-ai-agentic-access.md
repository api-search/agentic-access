---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 4
api_specs:
- filename: extraordinaire-ai-files-api-openapi.yml
  format: yaml
  label: Extraordinaire Files API
  slug: extraordinaire-ai-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extraordinaire-ai/openapi/extraordinaire-ai-files-api-openapi.yml
- filename: extraordinaire-ai-requests-api-openapi.yml
  format: yaml
  label: Extraordinaire Requests API
  slug: extraordinaire-ai-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extraordinaire-ai/openapi/extraordinaire-ai-requests-api-openapi.yml
- filename: extraordinaire-ai-sandbox-api-openapi.yml
  format: yaml
  label: Extraordinaire Sandbox API
  slug: extraordinaire-ai-sandbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extraordinaire-ai/openapi/extraordinaire-ai-sandbox-api-openapi.yml
consequence_counts:
  read: 4
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Extraordinaire Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'Extraordinaire exposes 9 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Extraordinaire
provider_slug: extraordinaire-ai
slug: extraordinaire-ai-agentic-access
source_filename: extraordinaire-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/extraordinaire-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 5\n    connected: 4\n  by_consequence:\n    write: 5\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /requests\n  method: post\n  operationId: request_help\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /requests\n  method: get\n  operationId: list_requests\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sandbox/requests\n  method: post\n  operationId: preview_request\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /requests/{id}\n  method: get\n  operationId: get_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /requests/{id}/context\n  method: post\n  operationId: attach_context\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files\n  method: post\n  operationId: attach_file\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /requests/{id}/proposal\n  method: post\n  operationId: propose_scope\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /requests/{id}/approval\n  method: post\n  operationId: approval\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /requests/{id}/result\n  method: get\n  operationId: get_result\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/extraordinaire-ai/agentic-access/extraordinaire-ai-agentic-access.yml
summary_line: 9 operations · 5 acting
tags:
- Company
- Artificial Intelligence
- AI Agents
- MCP
- Experts
- Marketplace
- Professional Services
- A2A
---
