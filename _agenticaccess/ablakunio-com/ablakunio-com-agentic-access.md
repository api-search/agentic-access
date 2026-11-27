---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 2
api_specs:
- filename: ablakunio-com-inventory-api-openapi.yml
  format: yaml
  label: Ablakunio – SM-UNIO Nyílászáró Kft. Inventory API
  slug: ablakunio-com-inventory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ablakunio-com/openapi/ablakunio-com-inventory-api-openapi.yml
- filename: ablakunio-com-lead-api-openapi.yml
  format: yaml
  label: Ablakunio – SM-UNIO Nyílászáró Kft. Lead API
  slug: ablakunio-com-lead-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ablakunio-com/openapi/ablakunio-com-lead-api-openapi.yml
- filename: ablakunio-com-mcp-api-openapi.yml
  format: yaml
  label: Ablakunio – SM-UNIO Nyílászáró Kft. MCP API
  slug: ablakunio-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ablakunio-com/openapi/ablakunio-com-mcp-api-openapi.yml
- filename: ablakunio-com-pricing-api-openapi.yml
  format: yaml
  label: Ablakunio – SM-UNIO Nyílászáró Kft. Pricing API
  slug: ablakunio-com-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ablakunio-com/openapi/ablakunio-com-pricing-api-openapi.yml
consequence_counts:
  read: 2
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ablakunio – SM-UNIO Nyílászáró Kft. Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Ablakunio – SM-UNIO Nyílászáró Kft. exposes 5 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ablakunio – SM-UNIO Nyílászáró Kft.
provider_slug: ablakunio-com
slug: ablakunio-com-agentic-access
source_filename: ablakunio-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-10-31'\nmethod: generated\nsource: openapi/ablakunio-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 2\n    acting: 3\n  by_consequence:\n    read: 2\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/quote/custom-calculate\n  method: post\n  operationId: getCustomPriceEstimate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/quote/check-stock\n  method: post\n  operationId: checkStock\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/items\n  method: get\n  operationId: listInventory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/lp/lead\n  method: post\n  operationId: submitQuoteRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/mcp\n  method: post\n  operationId: mcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n"
source_yaml_url: https://artifacts.apis.io/ablakunio-com/agentic-access/ablakunio-com-agentic-access.yml
summary_line: 5 operations · 3 acting
tags:
- Windows
- Doors
- Construction
- Hungary
- Pricing
---
