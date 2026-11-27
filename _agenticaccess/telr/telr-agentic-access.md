---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 1
api_specs:
- filename: telr-agreements-api-openapi.yml
  format: yaml
  label: Telr Agreements API
  slug: telr-agreements-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telr/openapi/telr-agreements-api-openapi.yml
- filename: telr-hosted-payment-page-api-openapi.yml
  format: yaml
  label: Telr Hosted Payment Page API
  slug: telr-hosted-payment-page-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telr/openapi/telr-hosted-payment-page-api-openapi.yml
- filename: telr-payments-api-api-openapi.yml
  format: yaml
  label: Telr Payments API
  slug: telr-payments-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telr/openapi/telr-payments-api-api-openapi.yml
- filename: telr-remote-api-openapi.yml
  format: yaml
  label: Telr Remote API
  slug: telr-remote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/telr/openapi/telr-remote-api-openapi.yml
consequence_counts:
  physical: 2
  read: 1
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Telr Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /gateway/order.json
operation_count: 5
overview: 'Telr exposes 5 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read, 2 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Telr
provider_slug: telr
slug: telr-agentic-access
source_filename: telr-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/telr-agreements-api-openapi.yml, openapi/telr-hosted-payment-page-api-openapi.yml,\n  openapi/telr-payments-api-api-openapi.yml, openapi/telr-remote-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 4\n    connected: 1\n  by_consequence:\n    write: 2\n    physical: 2\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /gateway/manageagreement.json\n  method: post\n  operationId: manageAgreement\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /gateway/order.json\n  method: post\n  operationId: createHostedOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders\n  method: post\n  operationId: createOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders/{ref}\n  method: get\n  operationId: getOrder\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /gateway/remote.json\n  method: post\n  operationId: createRemoteTransaction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/telr/agentic-access/telr-agentic-access.yml
summary_line: 5 operations · 4 acting
tags:
- Payments
- Payment Gateway
- Fintech
- MENA
- United Arab Emirates
---
