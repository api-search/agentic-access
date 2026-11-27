---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 9
api_specs:
- filename: createprints-ai-account-api-openapi.yml
  format: yaml
  label: Create Prints Account API
  slug: createprints-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/createprints-ai/openapi/createprints-ai-account-api-openapi.yml
- filename: createprints-ai-artwork-api-openapi.yml
  format: yaml
  label: Create Prints Artwork API
  slug: createprints-ai-artwork-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/createprints-ai/openapi/createprints-ai-artwork-api-openapi.yml
- filename: createprints-ai-checkout-api-openapi.yml
  format: yaml
  label: Create Prints Checkout API
  slug: createprints-ai-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/createprints-ai/openapi/createprints-ai-checkout-api-openapi.yml
- filename: createprints-ai-orders-api-openapi.yml
  format: yaml
  label: Create Prints Orders API
  slug: createprints-ai-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/createprints-ai/openapi/createprints-ai-orders-api-openapi.yml
- filename: createprints-ai-product-discovery-api-openapi.yml
  format: yaml
  label: Create Prints Product discovery API
  slug: createprints-ai-product-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/createprints-ai/openapi/createprints-ai-product-discovery-api-openapi.yml
consequence_counts:
  physical: 2
  read: 9
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Create Prints Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/checkout-status
operation_count: 14
overview: 'Create Prints exposes 14 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 3 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Create Prints
provider_slug: createprints-ai
slug: createprints-ai-agentic-access
source_filename: createprints-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/createprints-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    acting: 5\n    connected: 9\n  by_consequence:\n    write: 3\n    read: 9\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/image-generations\n  method: post\n  operationId: createArtwork\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - artwork:create\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/image-generations\n  method: get\n  operationId:\
  \ getArtworkStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - artwork:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/image-generations/import\n  method: post\n  operationId: importArtwork\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - artwork:create\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/image-generations/list\n  method: get\n  operationId: listArtworks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - artwork:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/image-generations/retry\n  method: post\n  operationId: retryArtworkGeneration\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    scope:\n    - artwork:create\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/credits-balance\n  method: get\n  operationId: getCreditsBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - orders:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agent-print-options\n  method: get\n  operationId: listAgentPrintOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/prints\n  method: get\n  operationId: searchPrints\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/print-sizes\n  method: get\n  operationId:\
  \ listPrintSizes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/frame-options\n  method: get\n  operationId: listFrameOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/checkout\n  method: post\n  operationId: createAgentCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - checkout:create\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/checkout-status\n  method: get\n  operationId: getAgentCheckoutStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    scope:\n    - checkout:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/checkout-status\n  method: post\n  operationId: retryAgentFulfilment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - checkout:create\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orders/list\n  method: get\n  operationId: listOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - orders:read\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/createprints-ai/agentic-access/createprints-ai-agentic-access.yml
summary_line: 14 operations · 5 acting
tags:
- Company
- AI Art
- Generative AI
- Art Prints
- Print on Demand
- E-Commerce
- Interior Design
- MCP
---
