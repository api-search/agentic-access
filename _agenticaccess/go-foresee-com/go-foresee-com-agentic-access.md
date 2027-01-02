---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 2
api_specs:
- filename: go-foresee-com-confirm-api-openapi.yml
  format: yaml
  label: Foresee Insurance Services, LLC Confirm API
  slug: go-foresee-com-confirm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/go-foresee-com/openapi/go-foresee-com-confirm-api-openapi.yml
- filename: go-foresee-com-estimate-api-openapi.yml
  format: yaml
  label: Foresee Insurance Services, LLC Estimate API
  slug: go-foresee-com-estimate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/go-foresee-com/openapi/go-foresee-com-estimate-api-openapi.yml
- filename: go-foresee-com-mcp-api-openapi.yml
  format: yaml
  label: Foresee Insurance Services, LLC MCP API
  slug: go-foresee-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/go-foresee-com/openapi/go-foresee-com-mcp-api-openapi.yml
- filename: go-foresee-com-ops-api-openapi.yml
  format: yaml
  label: Foresee Insurance Services, LLC Ops API
  slug: go-foresee-com-ops-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/go-foresee-com/openapi/go-foresee-com-ops-api-openapi.yml
consequence_counts:
  read: 2
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Foresee Insurance Services, LLC Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Foresee Insurance Services, LLC exposes 5 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Foresee Insurance Services, LLC
provider_slug: go-foresee-com
slug: go-foresee-com-agentic-access
source_filename: go-foresee-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/go-foresee-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 3\n    connected: 2\n  by_consequence:\n    write: 3\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /mcp\n  method: post\n  operationId: mcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status.json\n  method: get\n  operationId: statusJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools/quote_insurance\n  method: post\n  operationId: quote_insurance\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /tools/live_carrier_quotes\n  method: post\n  operationId: live_carrier_quotes\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/go-foresee-com/agentic-access/go-foresee-com-agentic-access.yml
summary_line: 5 operations · 3 acting
tags:
- Insurance
- Artificial Intelligence
- Personal Finance
- Quote Engine
- Company
---
