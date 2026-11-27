---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 9
api_specs:
- filename: machineeconomyobservatory-com-a2a-api-openapi.yml
  format: yaml
  label: Machine Economy Observatory A2a API
  slug: machineeconomyobservatory-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machineeconomyobservatory-com/openapi/machineeconomyobservatory-com-a2a-api-openapi.yml
- filename: machineeconomyobservatory-com-agent-declaration-api-openapi.yml
  format: yaml
  label: Machine Economy Observatory Agent Declaration API
  slug: machineeconomyobservatory-com-agent-declaration-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machineeconomyobservatory-com/openapi/machineeconomyobservatory-com-agent-declaration-api-openapi.yml
- filename: machineeconomyobservatory-com-health-api-openapi.yml
  format: yaml
  label: Machine Economy Observatory Health API
  slug: machineeconomyobservatory-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machineeconomyobservatory-com/openapi/machineeconomyobservatory-com-health-api-openapi.yml
- filename: machineeconomyobservatory-com-llms-txt-api-openapi.yml
  format: yaml
  label: Machine Economy Observatory Llms.txt API
  slug: machineeconomyobservatory-com-llms-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machineeconomyobservatory-com/openapi/machineeconomyobservatory-com-llms-txt-api-openapi.yml
- filename: machineeconomyobservatory-com-mcp-api-openapi.yml
  format: yaml
  label: Machine Economy Observatory MCP API
  slug: machineeconomyobservatory-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machineeconomyobservatory-com/openapi/machineeconomyobservatory-com-mcp-api-openapi.yml
- filename: machineeconomyobservatory-com-openapi-json-api-openapi.yml
  format: yaml
  label: Machine Economy Observatory Openapi.json API
  slug: machineeconomyobservatory-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machineeconomyobservatory-com/openapi/machineeconomyobservatory-com-openapi-json-api-openapi.yml
- filename: machineeconomyobservatory-com-preflight-api-openapi.yml
  format: yaml
  label: Machine Economy Observatory Preflight API
  slug: machineeconomyobservatory-com-preflight-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machineeconomyobservatory-com/openapi/machineeconomyobservatory-com-preflight-api-openapi.yml
- filename: machineeconomyobservatory-com-robots-txt-api-openapi.yml
  format: yaml
  label: Machine Economy Observatory Robots.txt API
  slug: machineeconomyobservatory-com-robots-txt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machineeconomyobservatory-com/openapi/machineeconomyobservatory-com-robots-txt-api-openapi.yml
- filename: machineeconomyobservatory-com-well-known-api-openapi.yml
  format: yaml
  label: Machine Economy Observatory .well Known API
  slug: machineeconomyobservatory-com-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/machineeconomyobservatory-com/openapi/machineeconomyobservatory-com-well-known-api-openapi.yml
consequence_counts:
  physical: 2
  read: 9
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Machine Economy Observatory Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /a2a
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/preflight
operation_count: 13
overview: 'Machine Economy Observatory exposes 13 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 2 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Machine Economy Observatory
provider_slug: machineeconomyobservatory-com
slug: machineeconomyobservatory-com-agentic-access
source_filename: machineeconomyobservatory-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/machineeconomyobservatory-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    acting: 4\n    connected: 9\n  by_consequence:\n    write: 2\n    read: 9\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/agent-declaration\n  method: post\n  operationId: declareSoftwareAgent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/agent-declaration\n  method: get\n  operationId: getAgentDeclarationTotals\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/ard.json\n  method: get\n  operationId: getArdManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/agent-card.json\n  method: get\n  operationId: getA2aAgentCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /v1/preflight\n  method: post\n  operationId: preflightPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /.well-known/ai-catalog.json\n  method: get\n  operationId: getArdCompatibilityManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/mcp-server-card.json\n  method: get\n  operationId: getMcpServerCard\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /robots.txt\n  method: get\n  operationId: getRobots\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /llms.txt\n  method: get\n  operationId: getLlms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcpRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a\n  method: post\n  operationId: a2aSendMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/machineeconomyobservatory-com/agentic-access/machineeconomyobservatory-com-agentic-access.yml
summary_line: 13 operations · 4 acting
tags:
- Company
- Machine Economy
- Data Platform
- OpenAPI
- Research
---
