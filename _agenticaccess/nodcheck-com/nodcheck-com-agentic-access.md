---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 9
api_specs:
- filename: nodcheck-com-a2a-api-openapi.yml
  format: yaml
  label: nodcheck A2a API
  slug: nodcheck-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodcheck-com/openapi/nodcheck-com-a2a-api-openapi.yml
- filename: nodcheck-com-check-api-openapi.yml
  format: yaml
  label: nodcheck Check API
  slug: nodcheck-com-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodcheck-com/openapi/nodcheck-com-check-api-openapi.yml
- filename: nodcheck-com-mcp-api-openapi.yml
  format: yaml
  label: nodcheck MCP API
  slug: nodcheck-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodcheck-com/openapi/nodcheck-com-mcp-api-openapi.yml
- filename: nodcheck-com-me-api-openapi.yml
  format: yaml
  label: nodcheck Me API
  slug: nodcheck-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodcheck-com/openapi/nodcheck-com-me-api-openapi.yml
- filename: nodcheck-com-note-api-openapi.yml
  format: yaml
  label: nodcheck Note API
  slug: nodcheck-com-note-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodcheck-com/openapi/nodcheck-com-note-api-openapi.yml
- filename: nodcheck-com-notes-api-openapi.yml
  format: yaml
  label: nodcheck Notes API
  slug: nodcheck-com-notes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodcheck-com/openapi/nodcheck-com-notes-api-openapi.yml
- filename: nodcheck-com-prices-api-openapi.yml
  format: yaml
  label: nodcheck Prices API
  slug: nodcheck-com-prices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodcheck-com/openapi/nodcheck-com-prices-api-openapi.yml
- filename: nodcheck-com-recall-api-openapi.yml
  format: yaml
  label: nodcheck Recall API
  slug: nodcheck-com-recall-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodcheck-com/openapi/nodcheck-com-recall-api-openapi.yml
- filename: nodcheck-com-record-api-openapi.yml
  format: yaml
  label: nodcheck Record API
  slug: nodcheck-com-record-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodcheck-com/openapi/nodcheck-com-record-api-openapi.yml
- filename: nodcheck-com-tasks-api-openapi.yml
  format: yaml
  label: nodcheck Tasks API
  slug: nodcheck-com-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodcheck-com/openapi/nodcheck-com-tasks-api-openapi.yml
- filename: nodcheck-com-want-api-openapi.yml
  format: yaml
  label: nodcheck Want API
  slug: nodcheck-com-want-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodcheck-com/openapi/nodcheck-com-want-api-openapi.yml
- filename: nodcheck-com-wants-api-openapi.yml
  format: yaml
  label: nodcheck Wants API
  slug: nodcheck-com-wants-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nodcheck-com/openapi/nodcheck-com-wants-api-openapi.yml
consequence_counts:
  physical: 1
  read: 9
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: nodcheck Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /a2a/v1
operation_count: 15
overview: 'nodcheck exposes 15 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 5 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: nodcheck
provider_slug: nodcheck-com
slug: nodcheck-com-agentic-access
source_filename: nodcheck-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/nodcheck-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    acting: 6\n    connected: 9\n  by_consequence:\n    write: 5\n    read: 9\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/check\n  method: post\n  operationId: check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me\n  method: get\n  operationId: me\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/prices\n  method: get\n  operationId: prices\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks\n  method: get\n  operationId: listTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{id}/submit\n  method: post\n  operationId: submitTask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/want\n  method: post\n  operationId: postWant\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/wants\n  method: get\n  operationId: getWants\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/recall\n  method: get\n  operationId: recallNotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/note\n  method: post\n  operationId: leaveNote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/notes\n  method: get\n  operationId: listNotes\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/note/{id}\n  method: get\n  operationId: getNote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a/v1\n  method: post\n  operationId: a2a\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/record/{id}\n  method: get\n  operationId: getRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/record/{id}/verify\n  method: get\n  operationId: verifyRecord\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/nodcheck-com/agentic-access/nodcheck-com-agentic-access.yml
summary_line: 15 operations · 6 acting
tags:
- Artificial Intelligence
- Acceptance
- Automation
- Agents
- Platform
---
