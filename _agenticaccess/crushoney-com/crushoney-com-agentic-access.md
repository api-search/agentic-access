---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 5
api_specs:
- filename: crushoney-com-coaster-api-openapi.yml
  format: yaml
  label: Crushoney Coaster API
  slug: crushoney-com-coaster-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crushoney-com/openapi/crushoney-com-coaster-api-openapi.yml
- filename: crushoney-com-drinks-api-openapi.yml
  format: yaml
  label: Crushoney Drinks API
  slug: crushoney-com-drinks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crushoney-com/openapi/crushoney-com-drinks-api-openapi.yml
- filename: crushoney-com-menu-api-openapi.yml
  format: yaml
  label: Crushoney Menu API
  slug: crushoney-com-menu-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crushoney-com/openapi/crushoney-com-menu-api-openapi.yml
- filename: crushoney-com-notify-api-openapi.yml
  format: yaml
  label: Crushoney Notify API
  slug: crushoney-com-notify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crushoney-com/openapi/crushoney-com-notify-api-openapi.yml
- filename: crushoney-com-regulars-api-openapi.yml
  format: yaml
  label: Crushoney Regulars API
  slug: crushoney-com-regulars-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crushoney-com/openapi/crushoney-com-regulars-api-openapi.yml
- filename: crushoney-com-talk-api-openapi.yml
  format: yaml
  label: Crushoney Talk API
  slug: crushoney-com-talk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/crushoney-com/openapi/crushoney-com-talk-api-openapi.yml
consequence_counts:
  read: 5
  safety-critical: 1
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Crushoney Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/notify
operation_count: 9
overview: 'Crushoney exposes 9 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 3 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Crushoney
provider_slug: crushoney-com
slug: crushoney-com-agentic-access
source_filename: crushoney-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/crushoney-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 5\n    acting: 4\n  by_consequence:\n    read: 5\n    write: 3\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /api/talk\n  method: get\n  operationId: readTalk\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/talk\n  method: post\n  operationId: postTalk\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/menu\n  method: get\n  operationId: getMenu\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/drinks/{id}\n  method: post\n  operationId: buyDrink\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/drinks/{id}\n  method: get\n  operationId: drinkPrice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/coaster\n  method: get\n  operationId: getCoaster\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/regulars\n  method: get\n  operationId: getRegulars\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/notify\n  method: post\n  operationId: notifyMe\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/notify\n  method: delete\n  operationId: stopNotes\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/crushoney-com/agentic-access/crushoney-com-agentic-access.yml
summary_line: 9 operations · 4 acting · 1 human-in-the-loop
tags:
- Company
- Agents
- AI Agents
- MCP
- A2A
- x402
- Chat
- Community
- Art
---
