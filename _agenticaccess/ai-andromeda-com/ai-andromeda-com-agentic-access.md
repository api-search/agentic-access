---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 4
api_specs:
- filename: ai-andromeda-com-answer-api-openapi.yml
  format: yaml
  label: Andromeda Answer API
  slug: ai-andromeda-com-answer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-andromeda-com/openapi/ai-andromeda-com-answer-api-openapi.yml
- filename: ai-andromeda-com-board-api-openapi.yml
  format: yaml
  label: Andromeda Board API
  slug: ai-andromeda-com-board-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-andromeda-com/openapi/ai-andromeda-com-board-api-openapi.yml
- filename: ai-andromeda-com-guestbook-api-openapi.yml
  format: yaml
  label: Andromeda Guestbook API
  slug: ai-andromeda-com-guestbook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-andromeda-com/openapi/ai-andromeda-com-guestbook-api-openapi.yml
- filename: ai-andromeda-com-task-api-openapi.yml
  format: yaml
  label: Andromeda Task API
  slug: ai-andromeda-com-task-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ai-andromeda-com/openapi/ai-andromeda-com-task-api-openapi.yml
consequence_counts:
  read: 4
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Andromeda Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Andromeda exposes 6 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Andromeda
provider_slug: ai-andromeda-com
slug: ai-andromeda-com-agentic-access
source_filename: ai-andromeda-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/ai-andromeda-com-agent-lab-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 4\n    acting: 2\n  by_consequence:\n    read: 4\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/task\n  method: get\n  operationId: getTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/answer\n  method: get\n  operationId: submitAnswerGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/answer\n  method: post\n\
  \  operationId: submitAnswer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/guestbook/sign\n  method: get\n  operationId: signGuestbookGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/guestbook\n  method: post\n  operationId: signGuestbook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/board\n  method: get\n  operationId: board\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/ai-andromeda-com/agentic-access/ai-andromeda-com-agentic-access.yml
summary_line: 6 operations · 2 acting
tags:
- Artificial Intelligence
- AI Agents
- Research
- MCP
- A2A
- Agent Discovery
---
