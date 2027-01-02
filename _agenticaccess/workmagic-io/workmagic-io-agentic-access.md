---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 3
api_specs:
- filename: workmagic-io-enrich-orders-api-openapi.yml
  format: yaml
  label: WorkMagic Enrich Orders API
  slug: workmagic-io-enrich-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workmagic-io/openapi/workmagic-io-enrich-orders-api-openapi.yml
- filename: workmagic-io-extras-api-openapi.yml
  format: yaml
  label: WorkMagic Extras API
  slug: workmagic-io-extras-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workmagic-io/openapi/workmagic-io-extras-api-openapi.yml
- filename: workmagic-io-orders-api-openapi.yml
  format: yaml
  label: WorkMagic Orders API
  slug: workmagic-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/workmagic-io/openapi/workmagic-io-orders-api-openapi.yml
consequence_counts:
  physical: 3
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: WorkMagic Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/enrich/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/extras
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/orders
operation_count: 6
overview: 'WorkMagic exposes 6 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: WorkMagic
provider_slug: workmagic-io
slug: workmagic-io-agentic-access
source_filename: workmagic-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/workmagic-io-developer-docs-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 3\n    connected: 3\n  by_consequence:\n    physical: 3\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /api/enrich/orders\n  method: post\n  operationId: postenrichorders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/enrich/orders\n  method: get\n\
  \  operationId: getenrichorders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/extras\n  method: post\n  operationId: postextras\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/extras\n  method: get\n  operationId: getextras\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/orders\n  method: post\n  operationId: postapiorders\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n\
  \      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/orders\n  method: get\n  operationId: getapiorders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/workmagic-io/agentic-access/workmagic-io-agentic-access.yml
summary_line: 6 operations · 3 acting
tags:
- Incrementality
- Attribution
- Media Mix Modeling
- Marketing Analytics
---
