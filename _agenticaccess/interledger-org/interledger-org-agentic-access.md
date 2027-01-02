---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 8
api_specs:
- filename: interledger-org-grant-api-openapi.yml
  format: yaml
  label: Interledger Foundation Grant API
  slug: interledger-org-grant-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interledger-org/openapi/interledger-org-grant-api-openapi.yml
- filename: interledger-org-incoming-payment-api-openapi.yml
  format: yaml
  label: Interledger Foundation Incoming Payment API
  slug: interledger-org-incoming-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interledger-org/openapi/interledger-org-incoming-payment-api-openapi.yml
- filename: interledger-org-outgoing-payment-api-openapi.yml
  format: yaml
  label: Interledger Foundation Outgoing Payment API
  slug: interledger-org-outgoing-payment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interledger-org/openapi/interledger-org-outgoing-payment-api-openapi.yml
- filename: interledger-org-quote-api-openapi.yml
  format: yaml
  label: Interledger Foundation Quote API
  slug: interledger-org-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interledger-org/openapi/interledger-org-quote-api-openapi.yml
- filename: interledger-org-token-api-openapi.yml
  format: yaml
  label: Interledger Foundation Token API
  slug: interledger-org-token-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interledger-org/openapi/interledger-org-token-api-openapi.yml
- filename: interledger-org-wallet-address-api-openapi.yml
  format: yaml
  label: Interledger Foundation Wallet Address API
  slug: interledger-org-wallet-address-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/interledger-org/openapi/interledger-org-wallet-address-api-openapi.yml
consequence_counts:
  physical: 3
  read: 8
  safety-critical: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Interledger Foundation Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /token/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /incoming-payments
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /incoming-payments/{id}/complete
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /outgoing-payments
operation_count: 17
overview: 'Interledger Foundation exposes 17 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 5 write, 3 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Interledger Foundation
provider_slug: interledger-org
slug: interledger-org-agentic-access
source_filename: interledger-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/interledger-org-open-payments-auth-server-openapi.yml, openapi/interledger-org-open-payments-resource-server-openapi.yml,\n  openapi/interledger-org-open-payments-wallet-address-server-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 17\n  by_action_class:\n    acting: 9\n    connected: 8\n  by_consequence:\n    write: 5\n    safety-critical: 1\n    physical: 3\n    read: 8\n  human_in_the_loop_required: 1\noperations:\n- path: /\n  method: post\n  operationId: post-request\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /continue/{id}\n  method: post\n  operationId: post-continue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /continue/{id}\n  method: delete\n  operationId: delete-continue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /token/{id}\n  method: post\n  operationId: post-token\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /token/{id}\n  method: delete\n  operationId: delete-token\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /incoming-payments\n  method: post\n  operationId: create-incoming-payment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /incoming-payments\n  method: get\n  operationId: list-incoming-payments\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outgoing-payments\n  method: post\n  operationId: create-outgoing-payment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outgoing-payments\n  method: get\n  operationId: list-outgoing-payments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /quotes\n  method: post\n  operationId: create-quote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n    \
  \  human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /incoming-payments/{id}\n  method: get\n  operationId: get-incoming-payment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /incoming-payments/{id}/complete\n  method: post\n  operationId: complete-incoming-payment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outgoing-payments/{id}\n  method: get\n  operationId: get-outgoing-payment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /quotes/{id}\n  method: get\n  operationId: get-quote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /outgoing-payment-grant\n  method: get\n  operationId: get-outgoing-payment-grant\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /\n  method: get\n  operationId: get-wallet-address\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jwks.json\n  method: get\n  operationId: get-wallet-address-keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/interledger-org/agentic-access/interledger-org-agentic-access.yml
summary_line: 17 operations · 9 acting · 1 human-in-the-loop
tags:
- Company
- Payments
- Interledger
- Open Payments
- Open Source
- Non-Profit
- Interoperability
- Web Monetization
---
