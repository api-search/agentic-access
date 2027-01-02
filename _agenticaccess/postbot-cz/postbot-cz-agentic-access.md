---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 5
api_specs:
- filename: postbot-cz-balance-api-openapi.yml
  format: yaml
  label: Postbot Balance API
  slug: postbot-cz-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-balance-api-openapi.yml
- filename: postbot-cz-keys-api-openapi.yml
  format: yaml
  label: Postbot Keys API
  slug: postbot-cz-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-keys-api-openapi.yml
- filename: postbot-cz-oneoff-api-openapi.yml
  format: yaml
  label: Postbot Oneoff API
  slug: postbot-cz-oneoff-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-oneoff-api-openapi.yml
- filename: postbot-cz-order-status-api-openapi.yml
  format: yaml
  label: Postbot Order Status API
  slug: postbot-cz-order-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-order-status-api-openapi.yml
- filename: postbot-cz-orders-api-openapi.yml
  format: yaml
  label: Postbot Orders API
  slug: postbot-cz-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-orders-api-openapi.yml
- filename: postbot-cz-preview-api-openapi.yml
  format: yaml
  label: Postbot Preview API
  slug: postbot-cz-preview-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-preview-api-openapi.yml
- filename: postbot-cz-send-api-openapi.yml
  format: yaml
  label: Postbot Send API
  slug: postbot-cz-send-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-send-api-openapi.yml
- filename: postbot-cz-top-up-api-openapi.yml
  format: yaml
  label: Postbot Top Up API
  slug: postbot-cz-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/postbot-cz/openapi/postbot-cz-top-up-api-openapi.yml
consequence_counts:
  physical: 1
  read: 5
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Postbot Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /send
operation_count: 9
overview: 'Postbot exposes 9 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 3 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Postbot
provider_slug: postbot-cz
slug: postbot-cz-agentic-access
source_filename: postbot-cz-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-21'\nmethod: generated\nsource: openapi/postbot-cz-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    acting: 4\n    connected: 5\n  by_consequence:\n    physical: 1\n    write: 3\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /send\n  method: post\n  operationId: sendLetter\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /topup\n  method: post\n  operationId: topUp\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /preview\n  method: post\n  operationId: previewLetter\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oneoff\n  method: post\n  operationId: oneOff\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /orders\n  method: get\n  operationId: listOrders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /orders/{orderId}\n  method: get\n  operationId: getOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /order-status\n  method: get\n  operationId: getOrderStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /keys\n  method: post\n  operationId: mintApiKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - letters:send\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/postbot-cz/agentic-access/postbot-cz-agentic-access.yml
summary_line: 9 operations · 4 acting
tags:
- Company
- Mail
- Czech Republic
- CLI
---
