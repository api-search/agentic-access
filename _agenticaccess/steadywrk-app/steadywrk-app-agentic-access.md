---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 3
api_specs:
- filename: steadywrk-app-agentic-commerce-api-openapi.yml
  format: yaml
  label: STEADYWRK Agentic Commerce API
  slug: steadywrk-app-agentic-commerce-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadywrk-app/openapi/steadywrk-app-agentic-commerce-api-openapi.yml
- filename: steadywrk-app-dispatch-public-api-openapi.yml
  format: yaml
  label: STEADYWRK Dispatch Public API
  slug: steadywrk-app-dispatch-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadywrk-app/openapi/steadywrk-app-dispatch-public-api-openapi.yml
- filename: steadywrk-app-dispatch-write-api-openapi.yml
  format: yaml
  label: STEADYWRK Dispatch Write API
  slug: steadywrk-app-dispatch-write-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/steadywrk-app/openapi/steadywrk-app-dispatch-write-api-openapi.yml
consequence_counts:
  read: 3
  safety-critical: 3
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 3
kind: agentic-access
layout: agentic-access
method: generated
name: STEADYWRK Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/dispatch/v1/estimate
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/dispatch/v1/order
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /api/dispatch/v1/quote
operation_count: 8
overview: 'STEADYWRK exposes 8 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 2 write, and 3 safety-critical.


  3 operations are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: STEADYWRK
provider_slug: steadywrk-app
slug: steadywrk-app-agentic-access
source_filename: steadywrk-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-26'\nmethod: generated\nsource: openapi/steadywrk-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 5\n    connected: 3\n  by_consequence:\n    write: 2\n    safety-critical: 3\n    read: 3\n  human_in_the_loop_required: 3\noperations:\n- path: /api/agentic-commerce/probe\n  method: post\n  operationId: agenticCommerceProbe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/dispatch/v1/quote\n  method: post\n  operationId: dispatchQuote\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/dispatch/v1/estimate\n  method: post\n  operationId: dispatchEstimate\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/dispatch/v1/order\n  method: post\n  operationId: dispatchOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n\
  \      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /api/dispatch/v1/orders/{order_id}\n  method: get\n  operationId: dispatchOrder_status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dispatch/analytics/evals\n  method: get\n  operationId: dispatchEvals\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/dispatch/index\n  method: get\n  operationId: dispatchIndex\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/agentic-commerce/validate\n  method: post\n  operationId: agenticCommerceValidate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/steadywrk-app/agentic-access/steadywrk-app-agentic-access.yml
summary_line: 8 operations · 5 acting · 3 human-in-the-loop
tags:
- Company
- Superintelligence
- Field Work
- Learning
---
