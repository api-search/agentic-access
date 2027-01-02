---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 2
api_specs:
- filename: dcssquared-com-a2a-api-openapi.yml
  format: yaml
  label: Dunn Creative Services A2a API
  slug: dcssquared-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dcssquared-com/openapi/dcssquared-com-a2a-api-openapi.yml
- filename: dcssquared-com-catalog-api-openapi.yml
  format: yaml
  label: Dunn Creative Services Catalog API
  slug: dcssquared-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dcssquared-com/openapi/dcssquared-com-catalog-api-openapi.yml
- filename: dcssquared-com-health-api-openapi.yml
  format: yaml
  label: Dunn Creative Services Health API
  slug: dcssquared-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dcssquared-com/openapi/dcssquared-com-health-api-openapi.yml
- filename: dcssquared-com-intake-api-openapi.yml
  format: yaml
  label: Dunn Creative Services Intake API
  slug: dcssquared-com-intake-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dcssquared-com/openapi/dcssquared-com-intake-api-openapi.yml
- filename: dcssquared-com-mcp-api-openapi.yml
  format: yaml
  label: Dunn Creative Services MCP API
  slug: dcssquared-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dcssquared-com/openapi/dcssquared-com-mcp-api-openapi.yml
- filename: dcssquared-com-x402-api-openapi.yml
  format: yaml
  label: Dunn Creative Services X402 API
  slug: dcssquared-com-x402-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/dcssquared-com/openapi/dcssquared-com-x402-api-openapi.yml
consequence_counts:
  read: 2
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Dunn Creative Services Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Dunn Creative Services exposes 6 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Dunn Creative Services
provider_slug: dcssquared-com
slug: dcssquared-com-agentic-access
source_filename: dcssquared-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/dcssquared-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    connected: 2\n    acting: 4\n  by_consequence:\n    read: 2\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/catalog\n  method: get\n  operationId: getCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/intake\n  method: post\n  operationId:\
  \ submitScopeIntake\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/x402/audit-triage\n  method: post\n  operationId: postAuditTriage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  operationId: mcpRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a\n\
  \  method: post\n  operationId: a2aRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/dcssquared-com/agentic-access/dcssquared-com-agentic-access.yml
summary_line: 6 operations · 4 acting
tags:
- Company
- Systems Engineering
- Formal Verification
- Lean 4
- GPU
- Machine Learning
- MCP
- A2A
- x402
- Audit
---
