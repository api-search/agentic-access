---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 1
api_specs:
- filename: promptswing-com-assess-api-openapi.yml
  format: yaml
  label: PromptSwing Assess API
  slug: promptswing-com-assess-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptswing-com/openapi/promptswing-com-assess-api-openapi.yml
- filename: promptswing-com-buy-api-openapi.yml
  format: yaml
  label: PromptSwing Buy API
  slug: promptswing-com-buy-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptswing-com/openapi/promptswing-com-buy-api-openapi.yml
- filename: promptswing-com-shelf-api-openapi.yml
  format: yaml
  label: PromptSwing Shelf API
  slug: promptswing-com-shelf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/promptswing-com/openapi/promptswing-com-shelf-api-openapi.yml
consequence_counts:
  physical: 2
  read: 1
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PromptSwing Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/buy/complete
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/buy/quote
operation_count: 4
overview: 'PromptSwing exposes 4 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read, 1 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PromptSwing
provider_slug: promptswing-com
slug: promptswing-com-agentic-access
source_filename: promptswing-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/promptswing-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    acting: 3\n    connected: 1\n  by_consequence:\n    write: 1\n    read: 1\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/assess\n  method: post\n  operationId: assessSite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/shelf\n  method: get\n  operationId: searchShelf\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/buy/quote\n  method: post\n  operationId: quoteOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/buy/complete\n  method: post\n  operationId: completeOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/promptswing-com/agentic-access/promptswing-com-agentic-access.yml
summary_line: 4 operations · 3 acting
tags:
- Artificial Intelligence
- Website Builder
- Hosting
- Business Assistant
- E-Commerce
---
