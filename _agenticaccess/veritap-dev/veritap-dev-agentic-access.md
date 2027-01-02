---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 3
api_specs:
- filename: veritap-dev-e2e-api-openapi.yml
  format: yaml
  label: Veritap E2e API
  slug: veritap-dev-e2e-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritap-dev/openapi/veritap-dev-e2e-api-openapi.yml
- filename: veritap-dev-health-api-openapi.yml
  format: yaml
  label: Veritap Health API
  slug: veritap-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritap-dev/openapi/veritap-dev-health-api-openapi.yml
- filename: veritap-dev-mailbox-api-openapi.yml
  format: yaml
  label: Veritap Mailbox API
  slug: veritap-dev-mailbox-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritap-dev/openapi/veritap-dev-mailbox-api-openapi.yml
- filename: veritap-dev-mcp-api-openapi.yml
  format: yaml
  label: Veritap MCP API
  slug: veritap-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritap-dev/openapi/veritap-dev-mcp-api-openapi.yml
- filename: veritap-dev-storage-api-openapi.yml
  format: yaml
  label: Veritap Storage API
  slug: veritap-dev-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/veritap-dev/openapi/veritap-dev-storage-api-openapi.yml
consequence_counts:
  physical: 1
  read: 3
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Veritap Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/mb/{address}/messages
operation_count: 6
overview: 'Veritap exposes 6 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Veritap
provider_slug: veritap-dev
slug: veritap-dev-agentic-access
source_filename: veritap-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/veritap-dev-locker-api-openapi.yml, openapi/veritap-dev-verify-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 3\n    connected: 3\n  by_consequence:\n    physical: 1\n    write: 2\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/mb/{address}/messages\n  method: post\n  operationId: sendMessage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/mb/{address}/credit\n  method: post\n  operationId: creditTopUp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/mb/{address}/count\n  method: get\n  operationId: countUnacked\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/directory/{address}\n  method: get\n  operationId: lookupDirectory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/veritap-dev/agentic-access/veritap-dev-agentic-access.yml
summary_line: 6 operations · 3 acting
tags:
- Company
- MCP
- AI Agents
- Verification
- Agent Memory
- x402
- Payments
- Open Source
---
