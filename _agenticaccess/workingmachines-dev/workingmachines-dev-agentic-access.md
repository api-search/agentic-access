---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 5
api_specs:
- filename: workingmachines-dev-actions-api-openapi.yml
  format: yaml
  label: Working Machines Actions API
  slug: workingmachines-dev-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingmachines-dev/openapi/workingmachines-dev-actions-api-openapi.yml
- filename: workingmachines-dev-catalog-api-openapi.yml
  format: yaml
  label: Working Machines Catalog API
  slug: workingmachines-dev-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingmachines-dev/openapi/workingmachines-dev-catalog-api-openapi.yml
- filename: workingmachines-dev-health-api-openapi.yml
  format: yaml
  label: Working Machines Health API
  slug: workingmachines-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingmachines-dev/openapi/workingmachines-dev-health-api-openapi.yml
- filename: workingmachines-dev-mcp-api-openapi.yml
  format: yaml
  label: Working Machines MCP API
  slug: workingmachines-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workingmachines-dev/openapi/workingmachines-dev-mcp-api-openapi.yml
consequence_counts:
  physical: 1
  read: 5
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Working Machines Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /mcp
operation_count: 7
overview: 'Working Machines exposes 7 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 1 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Working Machines
provider_slug: workingmachines-dev
slug: workingmachines-dev-agentic-access
source_filename: workingmachines-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/workingmachines-dev-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 5\n    acting: 2\n  by_consequence:\n    read: 5\n    write: 1\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: getRuntimeHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/providers\n  method: get\n  operationId: listProviders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/actions\n\
  \  method: get\n  operationId: listActions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/actions/search\n  method: get\n  operationId: searchActions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/actions/{actionId}\n  method: get\n  operationId: getAction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/actions/{actionId}\n  method: post\n  operationId: executeAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method:\
  \ post\n  operationId: sendMcpMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - mcp:tools\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/workingmachines-dev/agentic-access/workingmachines-dev-agentic-access.yml
summary_line: 7 operations · 2 acting
tags:
- Artificial Intelligence
- Integration
- Platform
- Agents
- Automation
- Company
---
