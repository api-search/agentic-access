---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 3
api_specs:
- filename: frasma-org-chat-api-openapi.yml
  format: yaml
  label: Frasma Chat API
  slug: frasma-org-chat-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frasma-org/openapi/frasma-org-chat-api-openapi.yml
- filename: frasma-org-conversations-api-openapi.yml
  format: yaml
  label: Frasma Conversations API
  slug: frasma-org-conversations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frasma-org/openapi/frasma-org-conversations-api-openapi.yml
- filename: frasma-org-mcp-api-openapi.yml
  format: yaml
  label: Frasma MCP API
  slug: frasma-org-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frasma-org/openapi/frasma-org-mcp-api-openapi.yml
- filename: frasma-org-request-process-assessment-api-openapi.yml
  format: yaml
  label: Frasma Request Process Assessment API
  slug: frasma-org-request-process-assessment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frasma-org/openapi/frasma-org-request-process-assessment-api-openapi.yml
- filename: frasma-org-status-api-openapi.yml
  format: yaml
  label: Frasma Status API
  slug: frasma-org-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frasma-org/openapi/frasma-org-status-api-openapi.yml
consequence_counts:
  physical: 1
  read: 3
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Frasma Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/chat
operation_count: 7
overview: 'Frasma exposes 7 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 3 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Frasma
provider_slug: frasma-org
slug: frasma-org-agentic-access
source_filename: frasma-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-09'\nmethod: generated\nsource: openapi/frasma-org-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 3\n    acting: 4\n  by_consequence:\n    read: 3\n    physical: 1\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/chat\n  method: post\n  operationId: postChat\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/conversations/{id}\n  method: get\n  operationId: getConversation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/request-process-assessment\n  method: post\n  operationId: requestProcessAssessment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp\n  method: post\n  operationId: mcpStreamableHttp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp\n  method: get\n  operationId: mcpStreamableHttpGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: delete\n  operationId: mcpStreamableHttpDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/frasma-org/agentic-access/frasma-org-agentic-access.yml
summary_line: 7 operations · 4 acting
tags:
- Automation
- Document Management
- ERP Integration
- Italian SME
- Business Process
---
