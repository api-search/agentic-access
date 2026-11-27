---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 1
api_specs:
- filename: magicscreenshots-com-functions-api-openapi.yml
  format: yaml
  label: MagicScreenshots Functions API
  slug: magicscreenshots-com-functions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magicscreenshots-com/openapi/magicscreenshots-com-functions-api-openapi.yml
- filename: magicscreenshots-com-mcp-api-openapi.yml
  format: yaml
  label: MagicScreenshots MCP API
  slug: magicscreenshots-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/magicscreenshots-com/openapi/magicscreenshots-com-mcp-api-openapi.yml
consequence_counts:
  read: 1
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MagicScreenshots Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'MagicScreenshots exposes 5 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MagicScreenshots
provider_slug: magicscreenshots-com
slug: magicscreenshots-com-agentic-access
source_filename: magicscreenshots-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/magicscreenshots-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 1\n    acting: 4\n  by_consequence:\n    read: 1\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /functions/v1/get-app-screenshots\n  method: post\n  operationId: getAppScreenshots\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /functions/v1/agent-api\n  method: post\n  operationId: agentApi\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n \
  \   escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /functions/v1/process-restyle\n  method: post\n  operationId: processRestyle\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /functions/v1/process-translate\n  method: post\n  operationId: processTranslate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp\n  method: post\n  operationId: mcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/magicscreenshots-com/agentic-access/magicscreenshots-com-agentic-access.yml
summary_line: 5 operations · 4 acting
tags:
- Company
- App Store
- Screenshots
- Localization
- Artificial Intelligence
---
