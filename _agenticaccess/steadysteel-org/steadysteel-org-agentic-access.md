---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 8
api_specs:
- filename: steadysteel-org-catalog-api-openapi.yml
  format: yaml
  label: Steady Steel Catalog API
  slug: steadysteel-org-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadysteel-org/openapi/steadysteel-org-catalog-api-openapi.yml
- filename: steadysteel-org-handoffs-api-openapi.yml
  format: yaml
  label: Steady Steel Handoffs API
  slug: steadysteel-org-handoffs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadysteel-org/openapi/steadysteel-org-handoffs-api-openapi.yml
- filename: steadysteel-org-meta-api-openapi.yml
  format: yaml
  label: Steady Steel Meta API
  slug: steadysteel-org-meta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadysteel-org/openapi/steadysteel-org-meta-api-openapi.yml
- filename: steadysteel-org-quotes-api-openapi.yml
  format: yaml
  label: Steady Steel Quotes API
  slug: steadysteel-org-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadysteel-org/openapi/steadysteel-org-quotes-api-openapi.yml
consequence_counts:
  physical: 1
  read: 8
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Steady Steel Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /handoffs
operation_count: 11
overview: 'Steady Steel exposes 11 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Steady Steel
provider_slug: steadysteel-org
slug: steadysteel-org-agentic-access
source_filename: steadysteel-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/steadysteel-org-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    acting: 3\n    connected: 8\n  by_consequence:\n    physical: 1\n    read: 8\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /handoffs\n  method: post\n  operationId: create_handoff\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /materials\n  method: get\n  operationId: list_materials\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: openapi_document\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products\n  method: get\n  operationId: list_products\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/{slug}\n  method: get\n  operationId: get_product\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /profiles\n  method: get\n  operationId: list_profiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /quotes\n  method: post\n  operationId: create_quote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /quotes/{public_id}\n  method: get\n  operationId: get_quote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes/{public_id}/items/{index}/preview.svg\n  method: get\n  operationId: get_quote_preview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /rfq-links\n  method: post\n  operationId: create_rfq_link\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /status\n  method: get\n  operationId: status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/steadysteel-org/agentic-access/steadysteel-org-agentic-access.yml
summary_line: 11 operations · 3 acting
tags:
- Steel
- Fabrication
- Manufacturing
- Newmarket
- Ontario
---
