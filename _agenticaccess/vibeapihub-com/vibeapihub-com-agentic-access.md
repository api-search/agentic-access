---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 2
api_specs:
- filename: vibeapihub-com-a2a-api-openapi.yml
  format: yaml
  label: Vibe API Hub A2a API
  slug: vibeapihub-com-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibeapihub-com/openapi/vibeapihub-com-a2a-api-openapi.yml
- filename: vibeapihub-com-catalog-json-api-openapi.yml
  format: yaml
  label: Vibe API Hub Catalog.json API
  slug: vibeapihub-com-catalog-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibeapihub-com/openapi/vibeapihub-com-catalog-json-api-openapi.yml
- filename: vibeapihub-com-quote-api-openapi.yml
  format: yaml
  label: Vibe API Hub Quote API
  slug: vibeapihub-com-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vibeapihub-com/openapi/vibeapihub-com-quote-api-openapi.yml
consequence_counts:
  physical: 1
  read: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vibe API Hub Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /a2a
operation_count: 3
overview: 'Vibe API Hub exposes 3 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vibe API Hub
provider_slug: vibeapihub-com
slug: vibeapihub-com-agentic-access
source_filename: vibeapihub-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/vibeapihub-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 3\n  by_action_class:\n    connected: 2\n    acting: 1\n  by_consequence:\n    read: 2\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /catalog.json\n  method: get\n  operationId: getCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/quote\n  method: get\n  operationId: getQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /a2a\n  method: post\n  operationId:\
  \ a2aMessageSend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/vibeapihub-com/agentic-access/vibeapihub-com-agentic-access.yml
summary_line: 3 operations · 1 acting
tags:
- Company
- Agentic Commerce
- A2A
- Wellness
- E-Commerce
- Checkout
- Leadership Training
---
