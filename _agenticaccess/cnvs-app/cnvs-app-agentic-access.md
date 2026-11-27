---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 18
api_specs:
- filename: cnvs-app-ai-facing-api-openapi.yml
  format: yaml
  label: cnvs.app AI Facing API
  slug: cnvs-app-ai-facing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnvs-app/openapi/cnvs-app-ai-facing-api-openapi.yml
- filename: cnvs-app-boards-api-openapi.yml
  format: yaml
  label: cnvs.app Boards API
  slug: cnvs-app-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnvs-app/openapi/cnvs-app-boards-api-openapi.yml
- filename: cnvs-app-discovery-api-openapi.yml
  format: yaml
  label: cnvs.app Discovery API
  slug: cnvs-app-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnvs-app/openapi/cnvs-app-discovery-api-openapi.yml
- filename: cnvs-app-items-api-openapi.yml
  format: yaml
  label: cnvs.app Items API
  slug: cnvs-app-items-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnvs-app/openapi/cnvs-app-items-api-openapi.yml
- filename: cnvs-app-kanban-api-openapi.yml
  format: yaml
  label: cnvs.app Kanban API
  slug: cnvs-app-kanban-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnvs-app/openapi/cnvs-app-kanban-api-openapi.yml
- filename: cnvs-app-reads-api-openapi.yml
  format: yaml
  label: cnvs.app Reads API
  slug: cnvs-app-reads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cnvs-app/openapi/cnvs-app-reads-api-openapi.yml
consequence_counts:
  read: 18
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: cnvs.app Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 37
overview: 'cnvs.app exposes 37 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 18 read and 19 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: cnvs.app
provider_slug: cnvs-app
slug: cnvs-app-agentic-access
source_filename: cnvs-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/cnvs-app-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 37\n  by_action_class:\n    acting: 19\n    connected: 18\n  by_consequence:\n    write: 19\n    read: 18\n  human_in_the_loop_required: 0\noperations:\n- path: /api/boards\n  method: post\n  operationId: createBoard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /todo\n  method: get\n  operationId: openTodoBoard\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /todo\n  method: head\n  operationId: openTodoBoardHead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /draw\n  method: get\n  operationId: openDrawBoard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /draw\n  method: head\n  operationId: openDrawBoardHead\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/boards/{boardId}/lock\n  method: post\n  operationId: lockBoard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/boards/{boardId}/unlock\n  method: post\n  operationId: unlockBoard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/boards/{boardId}/verify-key\n  method: post\n  operationId: verifyBoardKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/boards/{boardId}\n  method: get\n  operationId: getBoardLegacy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /api/boards/{boardId}\n  method: delete\n  operationId: deleteBoard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/boards/{boardId}/texts\n  method: post\n  operationId: addText\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/boards/{boardId}/{kind}/{itemId}/move\n  method: post\n  operationId: moveItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/boards/{boardId}/strokes\n  method: post\n  operationId: addStroke\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/boards/{boardId}/images\n  method: post\n  operationId: addImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/boards/{boardId}/links\n  method: post\n  operationId: addLink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/boards/{boardId}/mode\n  method: post\n  operationId: setBoardMode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/boards/{boardId}/column-width\n  method: post\n  operationId: setColumnWidth\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/boards/{boardId}/lanes\n  method: post\n  operationId: upsertLane\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/boards/{boardId}/columns\n  method: post\n  operationId: addColumn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/boards/{boardId}/columns/{itemId}\n  method: delete\n  operationId: deleteColumn\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/boards/{boardId}/tasks\n \
  \ method: post\n  operationId: addTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/boards/{boardId}/tasks/{itemId}/move\n  method: post\n  operationId: moveTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/boards/{boardId}/tasks/{itemId}\n  method: delete\n  operationId: deleteTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /api/boards/{boardId}/tasks.csv\n  method: get\n  operationId: exportTasksCsv\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/boards/{boardId}/tasks.md\n  method: get\n  operationId: exportTasksMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/boards/{boardId}/{kind}/{itemId}\n  method: delete\n  operationId: deleteItem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/boards/{boardId}/wait\n  method: get\n  operationId: waitForBoardUpdate\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /json/{boardId}\n  method: get\n  operationId: getBoardJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /json/{boardId}\n  method: head\n  operationId: headBoardJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /json\n  method: get\n  operationId: getBoardJsonQuery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /svg-preview/{boardId}\n  method: get\n  operationId: getSvgPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /svg-preview\n\
  \  method: get\n  operationId: getSvgPreviewQuery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: get\n  operationId: mcpDiscovery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp.json\n  method: get\n  operationId: wellKnownMcp\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: llmsTxt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotas.json\n  method: get\n  operationId: quotasJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n \
  \     max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: openapiJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/cnvs-app/agentic-access/cnvs-app-agentic-access.yml
summary_line: 37 operations · 19 acting
tags:
- Company
- Whiteboard
- Collaboration
- Real-Time
- Kanban
- MCP
- AI Agents
- Diagramming
---
