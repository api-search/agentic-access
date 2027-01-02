---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 7
api_specs:
- filename: frameanyphoto-com-a2a-api-openapi.yml
  format: yaml
  label: FrameAnyPhoto A2a API
  slug: frameanyphoto-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameanyphoto-com/openapi/frameanyphoto-com-a2a-api-openapi.yml
- filename: frameanyphoto-com-agent-api-openapi.yml
  format: yaml
  label: FrameAnyPhoto Agent API
  slug: frameanyphoto-com-agent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameanyphoto-com/openapi/frameanyphoto-com-agent-api-openapi.yml
- filename: frameanyphoto-com-catalog-api-openapi.yml
  format: yaml
  label: FrameAnyPhoto Catalog API
  slug: frameanyphoto-com-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameanyphoto-com/openapi/frameanyphoto-com-catalog-api-openapi.yml
- filename: frameanyphoto-com-collection-api-openapi.yml
  format: yaml
  label: FrameAnyPhoto Collection API
  slug: frameanyphoto-com-collection-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameanyphoto-com/openapi/frameanyphoto-com-collection-api-openapi.yml
- filename: frameanyphoto-com-mcp-api-openapi.yml
  format: yaml
  label: FrameAnyPhoto MCP API
  slug: frameanyphoto-com-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameanyphoto-com/openapi/frameanyphoto-com-mcp-api-openapi.yml
- filename: frameanyphoto-com-policies-api-openapi.yml
  format: yaml
  label: FrameAnyPhoto Policies API
  slug: frameanyphoto-com-policies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/frameanyphoto-com/openapi/frameanyphoto-com-policies-api-openapi.yml
consequence_counts:
  physical: 2
  read: 7
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FrameAnyPhoto Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agent/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agent/quote
operation_count: 11
overview: 'FrameAnyPhoto exposes 11 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 2 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FrameAnyPhoto
provider_slug: frameanyphoto-com
slug: frameanyphoto-com-agentic-access
source_filename: frameanyphoto-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-08'\nmethod: generated\nsource: openapi/frameanyphoto-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 7\n    acting: 4\n  by_consequence:\n    read: 7\n    physical: 2\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/catalog\n  method: get\n  operationId: listCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/catalog/{slug}\n  method: get\n  operationId: getCatalogWork\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/catalog/categories\n\
  \  method: get\n  operationId: listCatalogCategories\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/collection\n  method: get\n  operationId: getCollection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/print-options\n  method: get\n  operationId: getPrintOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent/quote\n  method: post\n  operationId: quoteOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /api/agent/checkout\n  method: post\n  operationId: createCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent/orders/{order_ref}\n  method: get\n  operationId: getOrderStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/policies\n  method: get\n  operationId: getPolicies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: mcp\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /a2a\n  method: post\n  operationId: a2a\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/frameanyphoto-com/agentic-access/frameanyphoto-com-agentic-access.yml
summary_line: 11 operations · 4 acting
tags:
- Company
- Art
- Print
- Photography
- E-Commerce
- Fine Art
---
