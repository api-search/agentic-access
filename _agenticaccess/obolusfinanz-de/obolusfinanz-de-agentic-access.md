---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 4
api_specs:
- filename: obolusfinanz-de-mcp-api-openapi.yml
  format: yaml
  label: Obolus MCP API
  slug: obolusfinanz-de-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obolusfinanz-de/openapi/obolusfinanz-de-mcp-api-openapi.yml
- filename: obolusfinanz-de-resources-api-openapi.yml
  format: yaml
  label: Obolus Resources API
  slug: obolusfinanz-de-resources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obolusfinanz-de/openapi/obolusfinanz-de-resources-api-openapi.yml
- filename: obolusfinanz-de-tools-api-openapi.yml
  format: yaml
  label: Obolus Tools API
  slug: obolusfinanz-de-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obolusfinanz-de/openapi/obolusfinanz-de-tools-api-openapi.yml
- filename: obolusfinanz-de-open-api-api-openapi.yml
  format: yaml
  label: Obolus Open API
  slug: obolusfinanz-de-open-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/obolusfinanz-de/openapi/obolusfinanz-de-open-api-api-openapi.yml
consequence_counts:
  physical: 1
  read: 4
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Obolus Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/mcp
operation_count: 7
overview: 'Obolus exposes 7 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Obolus
provider_slug: obolusfinanz-de
slug: obolusfinanz-de-agentic-access
source_filename: obolusfinanz-de-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/obolusfinanz-de-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 4\n    acting: 3\n  by_consequence:\n    read: 4\n    physical: 1\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/mcp-discovery\n  method: get\n  operationId: getMcpDiscoveryDescriptor\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/openapi\n  method: get\n  operationId: getOpenApiSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/mcp\n  method: get\n  operationId: openMcpTransportStream\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: post\n  operationId: postMcpTransportMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/berechne\n  method: post\n  operationId: postBerechne\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/taxcompare\n  method: post\n\
  \  operationId: postTaxcompare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/obolusfinanz-de/agentic-access/obolusfinanz-de-agentic-access.yml
summary_line: 7 operations · 3 acting
tags:
- Company
- Finance
- Relocation
- Tools
- Salary
---
