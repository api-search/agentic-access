---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 6
api_specs:
- filename: maketa-pro-agent-api-openapi.yml
  format: yaml
  label: Maketa Agent API
  slug: maketa-pro-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maketa-pro/openapi/maketa-pro-agent-api-openapi.yml
- filename: maketa-pro-boards-api-openapi.yml
  format: yaml
  label: Maketa Boards API
  slug: maketa-pro-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maketa-pro/openapi/maketa-pro-boards-api-openapi.yml
- filename: maketa-pro-keys-api-openapi.yml
  format: yaml
  label: Maketa Keys API
  slug: maketa-pro-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maketa-pro/openapi/maketa-pro-keys-api-openapi.yml
- filename: maketa-pro-misc-api-openapi.yml
  format: yaml
  label: Maketa Misc API
  slug: maketa-pro-misc-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maketa-pro/openapi/maketa-pro-misc-api-openapi.yml
- filename: maketa-pro-screens-api-openapi.yml
  format: yaml
  label: Maketa Screens API
  slug: maketa-pro-screens-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/maketa-pro/openapi/maketa-pro-screens-api-openapi.yml
consequence_counts:
  read: 6
  safety-critical: 1
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Maketa Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /project/key/revoke
operation_count: 16
overview: 'Maketa exposes 16 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 9 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Maketa
provider_slug: maketa-pro
slug: maketa-pro-agentic-access
source_filename: maketa-pro-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/maketa-pro-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    acting: 10\n    connected: 6\n  by_consequence:\n    write: 9\n    read: 6\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /agent/register\n  method: post\n  operationId: agentRegister\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /agent/boards\n  method: get\n  operationId: agentBoards\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /create\n  method: post\n  operationId: createBoard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /save\n  method: post\n  operationId: saveBoard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /save/patch\n  method: post\n  operationId: patchBoard\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /load\n  method: get\n  operationId: loadBoard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rev\n  method: get\n  operationId: boardRev\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /screen/push\n  method: post\n  operationId: pushCodeScreen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /screen/branch\n  method: post\n  operationId: branchScreen\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /project/key\n  method: post\n  operationId: createProjectKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /project/keys\n  method: get\n  operationId: listProjectKeys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /project/key/revoke\n  method: post\n  operationId: revokeProjectKey\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /plans\n  method: get\n  operationId: plans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /board/flex-used\n  method: post\n  operationId: boardFlexUsed\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/maketa-pro/agentic-access/maketa-pro-agentic-access.yml
summary_line: 16 operations · 10 acting · 1 human-in-the-loop
tags:
- No-Code
- Prototyping
- Screen-Constructor
- AI-assisted
- Mockup
---
