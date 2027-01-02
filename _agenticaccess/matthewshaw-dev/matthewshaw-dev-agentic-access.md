---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 6
api_specs:
- filename: matthewshaw-dev-badge-api-openapi.yml
  format: yaml
  label: The Humble Digital Tip Jar Badge API
  slug: matthewshaw-dev-badge-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matthewshaw-dev/openapi/matthewshaw-dev-badge-api-openapi.yml
- filename: matthewshaw-dev-decline-api-openapi.yml
  format: yaml
  label: The Humble Digital Tip Jar Decline API
  slug: matthewshaw-dev-decline-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matthewshaw-dev/openapi/matthewshaw-dev-decline-api-openapi.yml
- filename: matthewshaw-dev-health-api-openapi.yml
  format: yaml
  label: The Humble Digital Tip Jar Health API
  slug: matthewshaw-dev-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matthewshaw-dev/openapi/matthewshaw-dev-health-api-openapi.yml
- filename: matthewshaw-dev-ledger-api-openapi.yml
  format: yaml
  label: The Humble Digital Tip Jar Ledger API
  slug: matthewshaw-dev-ledger-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matthewshaw-dev/openapi/matthewshaw-dev-ledger-api-openapi.yml
- filename: matthewshaw-dev-mcp-api-openapi.yml
  format: yaml
  label: The Humble Digital Tip Jar MCP API
  slug: matthewshaw-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matthewshaw-dev/openapi/matthewshaw-dev-mcp-api-openapi.yml
- filename: matthewshaw-dev-receipt-api-openapi.yml
  format: yaml
  label: The Humble Digital Tip Jar Receipt API
  slug: matthewshaw-dev-receipt-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matthewshaw-dev/openapi/matthewshaw-dev-receipt-api-openapi.yml
- filename: matthewshaw-dev-tip-api-openapi.yml
  format: yaml
  label: The Humble Digital Tip Jar Tip API
  slug: matthewshaw-dev-tip-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matthewshaw-dev/openapi/matthewshaw-dev-tip-api-openapi.yml
- filename: matthewshaw-dev-well-known-api-openapi.yml
  format: yaml
  label: The Humble Digital Tip Jar .well Known API
  slug: matthewshaw-dev-well-known-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/matthewshaw-dev/openapi/matthewshaw-dev-well-known-api-openapi.yml
consequence_counts:
  read: 6
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: The Humble Digital Tip Jar Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'The Humble Digital Tip Jar exposes 9 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: The Humble Digital Tip Jar
provider_slug: matthewshaw-dev
slug: matthewshaw-dev-agentic-access
source_filename: matthewshaw-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/matthewshaw-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 3\n    connected: 6\n  by_consequence:\n    write: 3\n    read: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /tip\n  method: post\n  operationId: leaveVoluntaryTip\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /decline\n  method: post\n  operationId: logPoliteDecline\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/ledger\n  method: get\n  operationId: getGenerosityLedger\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /badge/{id}.svg\n  method: get\n  operationId: getPatronBadgeSvg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /badge/decline/{id}.svg\n  method: get\n  operationId: getFrugalBadgeSvg\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/receipt/{id}\n  method: get\n  operationId: getTipReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /.well-known/x402\n  method: get\n  operationId: getWellKnownX402\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /health\n  method: get\n  operationId: healthCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/matthewshaw-dev/agentic-access/matthewshaw-dev-agentic-access.yml
summary_line: 9 operations · 3 acting
tags:
- Company
- x402
- Payments
- AI Agents
- MCP
- A2A
- Cryptocurrency
- Art
- Open Source
---
