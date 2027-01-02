---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 3
api_specs:
- filename: nyria-io-alerts-api-openapi.yml
  format: yaml
  label: Nyria Alerts API
  slug: nyria-io-alerts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyria-io/openapi/nyria-io-alerts-api-openapi.yml
- filename: nyria-io-orders-api-openapi.yml
  format: yaml
  label: Nyria Orders API
  slug: nyria-io-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyria-io/openapi/nyria-io-orders-api-openapi.yml
- filename: nyria-io-positions-api-openapi.yml
  format: yaml
  label: Nyria Positions API
  slug: nyria-io-positions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyria-io/openapi/nyria-io-positions-api-openapi.yml
- filename: nyria-io-webhook-api-openapi.yml
  format: yaml
  label: Nyria Webhook API
  slug: nyria-io-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/nyria-io/openapi/nyria-io-webhook-api-openapi.yml
consequence_counts:
  physical: 2
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Nyria Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /alerts
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /webhooks/{token}
operation_count: 5
overview: 'Nyria exposes 5 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Nyria
provider_slug: nyria-io
slug: nyria-io-agentic-access
source_filename: nyria-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/nyria-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 2\n    connected: 3\n  by_consequence:\n    physical: 2\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /alerts\n  method: post\n  operationId: sendAlert\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /positions\n  method: get\n  operationId: listPositions\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders\n  method: get\n  operationId: listOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{order_id}\n  method: get\n  operationId: getOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhooks/{token}\n  method: post\n  operationId: receiveWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/nyria-io/agentic-access/nyria-io-agentic-access.yml
summary_line: 5 operations · 2 acting
tags:
- Company
- Trading
- Automation
- Alerts
- Brokerage
---
