---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 5
api_specs:
- filename: slidedrift-com-discovery-api-openapi.yml
  format: yaml
  label: SlideDrift Discovery API
  slug: slidedrift-com-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidedrift-com/openapi/slidedrift-com-discovery-api-openapi.yml
- filename: slidedrift-com-mcp-api-openapi.yml
  format: yaml
  label: SlideDrift MCP API
  slug: slidedrift-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidedrift-com/openapi/slidedrift-com-mcp-api-openapi.yml
- filename: slidedrift-com-openapi-json-api-openapi.yml
  format: yaml
  label: SlideDrift Openapi.json API
  slug: slidedrift-com-openapi-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidedrift-com/openapi/slidedrift-com-openapi-json-api-openapi.yml
- filename: slidedrift-com-slidedrift-agent-api-api-openapi.yml
  format: yaml
  label: SlideDrift SlideDrift Agent API
  slug: slidedrift-com-slidedrift-agent-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/slidedrift-com/openapi/slidedrift-com-slidedrift-agent-api-api-openapi.yml
consequence_counts:
  physical: 1
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SlideDrift Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mcp
operation_count: 6
overview: 'SlideDrift exposes 6 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SlideDrift
provider_slug: slidedrift-com
slug: slidedrift-com-agentic-access
source_filename: slidedrift-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/slidedrift-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 5\n    acting: 1\n  by_consequence:\n    read: 5\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /server.json\n  method: get\n  operationId: getSlideDriftMcpServerManifest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getSlideDriftAgentOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /.well-known/oauth-protected-resource\n  method: get\n  operationId: getSlideDriftProtectedResourceMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: callSlideDriftMcp\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1\n  method: get\n  operationId: getSlideDriftApiMetadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/openapi.json\n  method: get\n  operationId: getSlideDriftApiOpenApi\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/slidedrift-com/agentic-access/slidedrift-com-agentic-access.yml
summary_line: 6 operations · 1 acting
tags:
- Company
- Software-as-a-Service
- LinkedIn
- Content Creation
- Automation
---
