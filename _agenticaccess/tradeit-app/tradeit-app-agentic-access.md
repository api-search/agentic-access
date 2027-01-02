---
acting_count: 3
action_class_counts:
  acting: 3
api_specs:
- filename: tradeit-app-brokerageconnection-api-openapi.yml
  format: yaml
  label: Trade It Brokerage Connection API
  slug: tradeit-app-brokerageconnection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeit-app/openapi/tradeit-app-brokerageconnection-api-openapi.yml
- filename: tradeit-app-partner-api-openapi.yml
  format: yaml
  label: Trade It Partner API
  slug: tradeit-app-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeit-app/openapi/tradeit-app-partner-api-openapi.yml
- filename: tradeit-app-tool-api-openapi.yml
  format: yaml
  label: Trade It Tool API
  slug: tradeit-app-tool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tradeit-app/openapi/tradeit-app-tool-api-openapi.yml
consequence_counts:
  physical: 1
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Trade It Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/tool/execute
operation_count: 3
overview: 'Trade It exposes 3 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 write and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Trade It
provider_slug: tradeit-app
slug: tradeit-app-agentic-access
source_filename: tradeit-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-27'\nmethod: generated\nsource: openapi/tradeit-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    acting: 3\n  by_consequence:\n    write: 2\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/brokerageConnection/{id}\n  method: delete\n  operationId: deleteConnection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - brokerage:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/partner/membership\n  method: delete\n  operationId: removeMembership\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/tool/execute\n  method: post\n  operationId: executeTool\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - tool:execute\n"
source_yaml_url: https://artifacts.apis.io/tradeit-app/agentic-access/tradeit-app-agentic-access.yml
summary_line: 3 operations · 3 acting
tags:
- Brokerage API
- Trading SDK
- AI Integration
- Embedded trading
- Discord Bot
- ChatGPT integration
- iOS App
---
