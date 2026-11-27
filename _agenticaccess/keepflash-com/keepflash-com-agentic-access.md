---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 1
api_specs:
- filename: keepflash-com-agent-authorization-api-openapi.yml
  format: yaml
  label: KeepFlash Agent authorization API
  slug: keepflash-com-agent-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keepflash-com/openapi/keepflash-com-agent-authorization-api-openapi.yml
- filename: keepflash-com-mcp-api-openapi.yml
  format: yaml
  label: KeepFlash MCP API
  slug: keepflash-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/keepflash-com/openapi/keepflash-com-mcp-api-openapi.yml
consequence_counts:
  physical: 1
  read: 1
  safety-critical: 1
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: KeepFlash Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/agent-access/current
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/mcp
operation_count: 6
overview: 'KeepFlash exposes 6 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read, 3 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: KeepFlash
provider_slug: keepflash-com
slug: keepflash-com-agentic-access
source_filename: keepflash-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-13'\nmethod: generated\nsource: openapi/keepflash-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 5\n    connected: 1\n  by_consequence:\n    write: 3\n    safety-critical: 1\n    physical: 1\n    read: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/agent-access/device/code\n  method: post\n  operationId: createAgentDeviceCode\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent-access/device/token\n  method: post\n \
  \ operationId: pollAgentDeviceToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent-access/current\n  method: delete\n  operationId: revokeCurrentAgentToken\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/mcp\n  method: post\n  operationId: sendMcpMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp\n  method: get\n  operationId: openMcpTransport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: delete\n  operationId: closeMcpTransport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/keepflash-com/agentic-access/keepflash-com-agentic-access.yml
summary_line: 6 operations · 5 acting · 1 human-in-the-loop
tags:
- Artificial Intelligence
- Knowledge Management
- Personal Knowledge Library
- Productivity
- Search
---
