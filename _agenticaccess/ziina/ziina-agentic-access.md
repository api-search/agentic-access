---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 5
api_specs:
- filename: ziina-account-api-openapi.yml
  format: yaml
  label: Ziina Account API
  slug: ziina-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ziina/openapi/ziina-account-api-openapi.yml
- filename: ziina-log-api-openapi.yml
  format: yaml
  label: Ziina Log API
  slug: ziina-log-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ziina/openapi/ziina-log-api-openapi.yml
- filename: ziina-paymentintent-api-openapi.yml
  format: yaml
  label: Ziina PaymentIntent API
  slug: ziina-paymentintent-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ziina/openapi/ziina-paymentintent-api-openapi.yml
- filename: ziina-refund-api-openapi.yml
  format: yaml
  label: Ziina Refund API
  slug: ziina-refund-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ziina/openapi/ziina-refund-api-openapi.yml
- filename: ziina-transfer-api-openapi.yml
  format: yaml
  label: Ziina Transfer API
  slug: ziina-transfer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ziina/openapi/ziina-transfer-api-openapi.yml
- filename: ziina-webhook-api-openapi.yml
  format: yaml
  label: Ziina Webhook API
  slug: ziina-webhook-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ziina/openapi/ziina-webhook-api-openapi.yml
- filename: ziina-health-check-api-openapi.yml
  format: yaml
  label: Ziina Health Check API
  slug: ziina-health-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ziina/openapi/ziina-health-check-api-openapi.yml
consequence_counts:
  physical: 3
  read: 5
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ziina Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment_intent
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /refund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /transfer
operation_count: 11
overview: 'Ziina exposes 11 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 3 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ziina
provider_slug: ziina
slug: ziina-agentic-access
source_filename: ziina-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/ziina-account-api-openapi.yml, openapi/ziina-health-check-api-openapi.yml, openapi/ziina-log-api-openapi.yml,\n  openapi/ziina-paymentintent-api-openapi.yml, openapi/ziina-refund-api-openapi.yml, openapi/ziina-transfer-api-openapi.yml,\n  openapi/ziina-webhook-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 5\n    acting: 6\n  by_consequence:\n    read: 5\n    write: 3\n    physical: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /account\n  method: get\n  operationId: AccountController_getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: HealthCheckController_getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /log\n  method: post\n  operationId: LogController_processLog\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment_intent/{id}\n  method: get\n  operationId: PaymentIntentController_getPaymentIntent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment_intent\n  method: post\n  operationId: PaymentIntentController_createPaymentIntent\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /refund\n  method: post\n  operationId: RefundController_initiateRefund\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /refund/{id}\n  method: get\n  operationId: RefundController_getRefund\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /transfer\n  method: post\n  operationId: TransferController_initiateTransfer\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /transfer/{id}\n  method: get\n  operationId: TransferController_getTransfer\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /webhook\n  method: post\n  operationId: WebhookController_createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /webhook\n  method: delete\n  operationId: WebhookController_deleteWebhook\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/ziina/agentic-access/ziina-agentic-access.yml
summary_line: 11 operations · 6 acting
tags:
- Payments
- Fintech
- United Arab Emirates
- MENA
- Money Transfer
- Wallets
---
