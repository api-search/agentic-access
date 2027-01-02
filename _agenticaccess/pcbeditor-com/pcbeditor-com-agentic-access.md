---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 6
api_specs:
- filename: pcbeditor-com-agent-api-api-openapi.yml
  format: yaml
  label: PCBEditor Agent API
  slug: pcbeditor-com-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pcbeditor-com/openapi/pcbeditor-com-agent-api-api-openapi.yml
consequence_counts:
  read: 6
  write: 12
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PCBEditor Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 18
overview: 'PCBEditor exposes 18 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 12 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PCBEditor
provider_slug: pcbeditor-com
slug: pcbeditor-com-agentic-access
source_filename: pcbeditor-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/pcbeditor-com-agent-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    acting: 12\n    connected: 6\n  by_consequence:\n    write: 12\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /agent-api/v1/tools/design_board\n  method: post\n  operationId: design_board\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - pcb\n- path: /agent-api/v1/tools/get_job\n  method: post\n  operationId: get_job\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - pcb\n- path: /agent-api/v1/tools/answer_question\n  method: post\n  operationId: answer_question\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - pcb\n- path: /agent-api/v1/tools/edit_board\n  method: post\n  operationId: edit_board\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - pcb\n- path: /agent-api/v1/tools/route_board\n  method: post\n\
  \  operationId: route_board\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - pcb\n- path: /agent-api/v1/tools/review_board\n  method: post\n  operationId: review_board\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - pcb\n- path: /agent-api/v1/tools/get_board\n  method: post\n  operationId: get_board\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - pcb\n- path: /agent-api/v1/tools/run_drc\n\
  \  method: post\n  operationId: run_drc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - pcb\n- path: /agent-api/v1/tools/export_board\n  method: post\n  operationId: export_board\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - pcb\n- path: /agent-api/v1/tools/import_kicad\n  method: post\n  operationId: import_kicad\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - pcb\n- path: /agent-api/v1/tools/list_designs\n  method: post\n  operationId: list_designs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - pcb\n- path: /agent-api/v1/tools/search_parts\n  method: post\n  operationId: search_parts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - pcb\n- path: /agent-api/v1/tools/get_part\n  method: post\n  operationId: get_part\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - pcb\n- path: /agent-api/v1/tools/list_inventory\n  method: post\n  operationId: list_inventory\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - pcb\n- path: /agent-api/v1/tools/add_inventory_part\n  method: post\n  operationId: add_inventory_part\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - pcb\n- path: /agent-api/v1/tools/open_in_editor\n  method: post\n  operationId: open_in_editor\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - pcb\n- path: /agent-api/v1/tools/rate_board\n  method: post\n  operationId: rate_board\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - pcb\n- path: /agent-api/v1/tools/account_status\n  method: post\n  operationId: account_status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - pcb\n"
source_yaml_url: https://artifacts.apis.io/pcbeditor-com/agentic-access/pcbeditor-com-agentic-access.yml
summary_line: 18 operations · 12 acting
tags:
- Company
- PCB Design
- Electronics
- EDA
- Hardware
- MCP
- AI Agents
- KI Cad
---
