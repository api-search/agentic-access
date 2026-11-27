---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 2
api_specs:
- filename: kaptionai-com-mcp-api-openapi.yml
  format: yaml
  label: Kaption AI MCP API
  slug: kaptionai-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kaptionai-com/openapi/kaptionai-com-mcp-api-openapi.yml
consequence_counts:
  physical: 2
  read: 2
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Kaption AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mcp
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /sse/message
operation_count: 5
overview: 'Kaption AI exposes 5 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 1 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Kaption AI
provider_slug: kaptionai-com
slug: kaptionai-com-agentic-access
source_filename: kaptionai-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/kaptionai-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 3\n    connected: 2\n  by_consequence:\n    physical: 2\n    read: 2\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp\n  method: post\n  operationId: mcpMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - kaption:access\n- path: /mcp\n  method: get\n\
  \  operationId: mcpStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - kaption:access\n- path: /mcp\n  method: delete\n  operationId: mcpEndSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - kaption:access\n- path: /sse\n  method: get\n  operationId: legacySse\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - kaption:access\n- path: /sse/message\n  method: post\n  operationId: legacySseMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - kaption:access\n"
source_yaml_url: https://artifacts.apis.io/kaptionai-com/agentic-access/kaptionai-com-agentic-access.yml
summary_line: 5 operations · 3 acting
tags:
- AI Assistant
- Transcription
- Call Recording
- Translation
- Scheduling
- Backups
---
