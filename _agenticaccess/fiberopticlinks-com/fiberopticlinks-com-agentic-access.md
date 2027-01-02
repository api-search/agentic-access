---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 12
api_specs:
- filename: fiberopticlinks-com-calculators-api-openapi.yml
  format: yaml
  label: OPTYRON Fiber Tether Calculators Calculators API
  slug: fiberopticlinks-com-calculators-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiberopticlinks-com/openapi/fiberopticlinks-com-calculators-api-openapi.yml
- filename: fiberopticlinks-com-fiber-spec-json-api-openapi.yml
  format: yaml
  label: OPTYRON Fiber Tether Calculators Fiber Spec.json API
  slug: fiberopticlinks-com-fiber-spec-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiberopticlinks-com/openapi/fiberopticlinks-com-fiber-spec-json-api-openapi.yml
- filename: fiberopticlinks-com-markdown-api-openapi.yml
  format: yaml
  label: OPTYRON Fiber Tether Calculators Markdown API
  slug: fiberopticlinks-com-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiberopticlinks-com/openapi/fiberopticlinks-com-markdown-api-openapi.yml
- filename: fiberopticlinks-com-mcp-api-openapi.yml
  format: yaml
  label: OPTYRON Fiber Tether Calculators MCP API
  slug: fiberopticlinks-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiberopticlinks-com/openapi/fiberopticlinks-com-mcp-api-openapi.yml
- filename: fiberopticlinks-com-otdr-verification-json-api-openapi.yml
  format: yaml
  label: OPTYRON Fiber Tether Calculators Otdr Verification.json API
  slug: fiberopticlinks-com-otdr-verification-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiberopticlinks-com/openapi/fiberopticlinks-com-otdr-verification-json-api-openapi.yml
- filename: fiberopticlinks-com-products-json-api-openapi.yml
  format: yaml
  label: OPTYRON Fiber Tether Calculators Products.json API
  slug: fiberopticlinks-com-products-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiberopticlinks-com/openapi/fiberopticlinks-com-products-json-api-openapi.yml
- filename: fiberopticlinks-com-quote-options-json-api-openapi.yml
  format: yaml
  label: OPTYRON Fiber Tether Calculators Quote Options.json API
  slug: fiberopticlinks-com-quote-options-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiberopticlinks-com/openapi/fiberopticlinks-com-quote-options-json-api-openapi.yml
- filename: fiberopticlinks-com-rfq-api-openapi.yml
  format: yaml
  label: OPTYRON Fiber Tether Calculators Rfq API
  slug: fiberopticlinks-com-rfq-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fiberopticlinks-com/openapi/fiberopticlinks-com-rfq-api-openapi.yml
consequence_counts:
  physical: 1
  read: 12
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: OPTYRON Fiber Tether Calculators Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/rfq
operation_count: 14
overview: 'OPTYRON Fiber Tether Calculators exposes 14 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 1 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: OPTYRON Fiber Tether Calculators
provider_slug: fiberopticlinks-com
slug: fiberopticlinks-com-agentic-access
source_filename: fiberopticlinks-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/fiberopticlinks-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 12\n    acting: 2\n  by_consequence:\n    read: 12\n    physical: 1\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/calc/fiber-loss\n  method: get\n  operationId: calc_fiber_loss\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/calc/cable-pull\n  method: get\n  operationId: calc_cable_pull\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /api/calc/fiber-length\n  method: get\n  operationId: calc_fiber_length\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/calc/battery-range\n  method: get\n  operationId: calc_battery_range\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/calc/tether-weight\n  method: get\n  operationId: calc_tether_weight\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/calc/loss-reading\n  method: get\n  operationId: calc_loss_reading\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/calc/patch-cord\n  method: get\n  operationId: calc_patch_cord\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/rfq\n  method: post\n  operationId: submitQuoteRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/quote-options.json\n  method: get\n  operationId: getQuoteOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/mcp\n  method: post\n  operationId: mcpAndA2aJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/markdown\n  method: get\n  operationId: getPageMarkdown\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/products.json\n  method: get\n  operationId: getProductsCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/otdr-verification.json\n  method: get\n  operationId: getOtdrVerification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/fiber-spec.json\n  method: get\n  operationId: getFiberSpec\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/fiberopticlinks-com/agentic-access/fiberopticlinks-com-agentic-access.yml
summary_line: 14 operations · 2 acting
tags:
- Company
- Fiber Optics
- Calculators
- Robotics
- ROV
- Engineering
- Telecommunications
- MCP
---
