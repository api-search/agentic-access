---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 3
api_specs:
- filename: siima-online-checkout-api-openapi.yml
  format: yaml
  label: Siima Checkout API
  slug: siima-online-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siima-online/openapi/siima-online-checkout-api-openapi.yml
- filename: siima-online-health-api-openapi.yml
  format: yaml
  label: Siima Health API
  slug: siima-online-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siima-online/openapi/siima-online-health-api-openapi.yml
- filename: siima-online-plans-api-openapi.yml
  format: yaml
  label: Siima Plans API
  slug: siima-online-plans-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/siima-online/openapi/siima-online-plans-api-openapi.yml
consequence_counts:
  physical: 1
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Siima Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/checkout/links
operation_count: 4
overview: 'Siima exposes 4 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Siima
provider_slug: siima-online
slug: siima-online-agentic-access
source_filename: siima-online-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/siima-online-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 3\n    acting: 1\n  by_consequence:\n    read: 3\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/plans\n  method: get\n  operationId: searchEsimPlans\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/plans/{id}\n  method: get\n  operationId: getEsimPlan\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/checkout/links\n\
  \  method: post\n  operationId: createCheckoutLink\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/siima-online/agentic-access/siima-online-agentic-access.yml
summary_line: 4 operations · 1 acting
tags:
- Travel
- eSIM
- Mobile
- Connectivity
- Marketplace
- Company
---
