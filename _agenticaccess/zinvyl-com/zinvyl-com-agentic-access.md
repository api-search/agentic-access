---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 1
api_specs:
- filename: zinvyl-com-agent-machine-payment-api-openapi.yml
  format: yaml
  label: Zinvyl Agent Machine Payment API
  slug: zinvyl-com-agent-machine-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinvyl-com/openapi/zinvyl-com-agent-machine-payment-api-openapi.yml
- filename: zinvyl-com-agent-payment-route-api-openapi.yml
  format: yaml
  label: Zinvyl Agent Payment Route API
  slug: zinvyl-com-agent-payment-route-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinvyl-com/openapi/zinvyl-com-agent-payment-route-api-openapi.yml
- filename: zinvyl-com-network-api-openapi.yml
  format: yaml
  label: Zinvyl Network API
  slug: zinvyl-com-network-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinvyl-com/openapi/zinvyl-com-network-api-openapi.yml
- filename: zinvyl-com-order-acceptance-api-openapi.yml
  format: yaml
  label: Zinvyl Order Acceptance API
  slug: zinvyl-com-order-acceptance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinvyl-com/openapi/zinvyl-com-order-acceptance-api-openapi.yml
- filename: zinvyl-com-order-file-api-openapi.yml
  format: yaml
  label: Zinvyl Order File API
  slug: zinvyl-com-order-file-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinvyl-com/openapi/zinvyl-com-order-file-api-openapi.yml
- filename: zinvyl-com-order-files-api-openapi.yml
  format: yaml
  label: Zinvyl Order Files API
  slug: zinvyl-com-order-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinvyl-com/openapi/zinvyl-com-order-files-api-openapi.yml
- filename: zinvyl-com-order-status-api-openapi.yml
  format: yaml
  label: Zinvyl Order Status API
  slug: zinvyl-com-order-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zinvyl-com/openapi/zinvyl-com-order-status-api-openapi.yml
consequence_counts:
  physical: 5
  read: 1
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Zinvyl Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agent-machine-payment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/agent-payment-route
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/order-acceptance
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/order-file
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/order-files
operation_count: 7
overview: 'Zinvyl exposes 7 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read, 1 write, and 5 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Zinvyl
provider_slug: zinvyl-com
slug: zinvyl-com-agentic-access
source_filename: zinvyl-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/zinvyl-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 6\n    connected: 1\n  by_consequence:\n    physical: 5\n    write: 1\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/agent-machine-payment\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/agent-payment-route\n  method: post\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/network/request\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/order-status\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/order-files\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/order-file\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/order-acceptance\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/zinvyl-com/agentic-access/zinvyl-com-agentic-access.yml
summary_line: 7 operations · 6 acting
tags:
- Venture Building
- Business Systems
- Marketplace
- Workflows
- Innovation
---
