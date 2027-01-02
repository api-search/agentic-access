---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 4
api_specs:
- filename: pricemoved-com-health-api-openapi.yml
  format: yaml
  label: PriceMoved Health API
  slug: pricemoved-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pricemoved-com/openapi/pricemoved-com-health-api-openapi.yml
- filename: pricemoved-com-mcp-api-openapi.yml
  format: yaml
  label: PriceMoved MCP API
  slug: pricemoved-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pricemoved-com/openapi/pricemoved-com-mcp-api-openapi.yml
- filename: pricemoved-com-product-api-openapi.yml
  format: yaml
  label: PriceMoved Product API
  slug: pricemoved-com-product-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pricemoved-com/openapi/pricemoved-com-product-api-openapi.yml
- filename: pricemoved-com-robots-check-api-openapi.yml
  format: yaml
  label: PriceMoved Robots Check API
  slug: pricemoved-com-robots-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pricemoved-com/openapi/pricemoved-com-robots-check-api-openapi.yml
consequence_counts:
  read: 4
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PriceMoved Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'PriceMoved exposes 8 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PriceMoved
provider_slug: pricemoved-com
slug: pricemoved-com-agentic-access
source_filename: pricemoved-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/pricemoved-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 4\n    acting: 4\n  by_consequence:\n    read: 4\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/product\n  method: get\n  operationId: getProduct\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/product\n  method: post\n  operationId: productPostNotAllowed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/robots-check\n  method: get\n  operationId: robotsCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/robots-check\n  method: post\n  operationId: robotsCheckPostNotAllowed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: health\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  operationId: mcpGet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: delete\n  operationId: mcpDelete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/pricemoved-com/agentic-access/pricemoved-com-agentic-access.yml
summary_line: 8 operations · 4 acting
tags:
- Pricing
- Monitoring
- Software-as-a-Service
- Competitor Analysis
- Automation
---
