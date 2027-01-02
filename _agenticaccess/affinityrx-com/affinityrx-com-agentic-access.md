---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 9
api_specs:
- filename: affinityrx-com-account-api-openapi.yml
  format: yaml
  label: AffinityRx Account API
  slug: affinityrx-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinityrx-com/openapi/affinityrx-com-account-api-openapi.yml
- filename: affinityrx-com-feedback-api-openapi.yml
  format: yaml
  label: AffinityRx Feedback API
  slug: affinityrx-com-feedback-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinityrx-com/openapi/affinityrx-com-feedback-api-openapi.yml
- filename: affinityrx-com-medications-api-openapi.yml
  format: yaml
  label: AffinityRx Medications API
  slug: affinityrx-com-medications-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinityrx-com/openapi/affinityrx-com-medications-api-openapi.yml
- filename: affinityrx-com-orders-api-openapi.yml
  format: yaml
  label: AffinityRx Orders API
  slug: affinityrx-com-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinityrx-com/openapi/affinityrx-com-orders-api-openapi.yml
- filename: affinityrx-com-practices-api-openapi.yml
  format: yaml
  label: AffinityRx Practices API
  slug: affinityrx-com-practices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinityrx-com/openapi/affinityrx-com-practices-api-openapi.yml
- filename: affinityrx-com-webhooks-api-openapi.yml
  format: yaml
  label: AffinityRx Webhooks API
  slug: affinityrx-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/affinityrx-com/openapi/affinityrx-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 3
  read: 9
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: AffinityRx Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/feedback
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/orders/{orderId}/cancel
operation_count: 18
overview: 'AffinityRx exposes 18 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 6 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: AffinityRx
provider_slug: affinityrx-com
slug: affinityrx-com-agentic-access
source_filename: affinityrx-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-23'\nmethod: generated\nsource: openapi/affinityrx-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    connected: 9\n    acting: 9\n  by_consequence:\n    read: 9\n    physical: 3\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/account\n  method: get\n  operationId: account.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/feedback\n  method: post\n  operationId: feedback.create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n\
  \      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/medications\n  method: get\n  operationId: medications.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/medications/{medicationId}\n  method: get\n  operationId: medications.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orders\n  method: post\n  operationId: orders.create\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /v1/orders\n  method: get\n  operationId: orders.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orders/search\n  method: post\n  operationId: orders.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orders/{orderId}\n  method: get\n  operationId: orders.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/orders/{orderId}/cancel\n  method: post\n  operationId: orders.cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n  \
  \    triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/practices\n  method: post\n  operationId: practices.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/practices\n  method: get\n  operationId: practices.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/practices/{practiceId}\n  method: get\n  operationId: practices.get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/practices/{practiceId}\n  method: patch\n  operationId: practices.update\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-endpoints\n  method: get\n  operationId: webhooks.list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhook-endpoints\n  method: post\n  operationId: webhooks.create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-endpoints/{webhookEndpointId}\n  method: patch\n  operationId: webhooks.update\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-endpoints/{webhookEndpointId}\n  method: delete\n  operationId: webhooks.remove\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhook-endpoints/{webhookEndpointId}/resend-failed\n  method: post\n  operationId: webhooks.resendFailed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/affinityrx-com/agentic-access/affinityrx-com-agentic-access.yml
summary_line: 18 operations · 9 acting
tags:
- Company
- Pharmacy
- Health
- Compounding
- Telehealth
---
