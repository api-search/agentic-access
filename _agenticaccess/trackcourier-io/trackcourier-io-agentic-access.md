---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 7
api_specs:
- filename: trackcourier-io-couriers-api-openapi.yml
  format: yaml
  label: TrackCourier.io Couriers API
  slug: trackcourier-io-couriers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackcourier-io/openapi/trackcourier-io-couriers-api-openapi.yml
- filename: trackcourier-io-tracking-api-openapi.yml
  format: yaml
  label: TrackCourier.io Tracking API
  slug: trackcourier-io-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackcourier-io/openapi/trackcourier-io-tracking-api-openapi.yml
- filename: trackcourier-io-webhooks-api-openapi.yml
  format: yaml
  label: TrackCourier.io Webhooks API
  slug: trackcourier-io-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/trackcourier-io/openapi/trackcourier-io-webhooks-api-openapi.yml
consequence_counts:
  read: 7
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: TrackCourier.io Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'TrackCourier.io exposes 12 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: TrackCourier.io
provider_slug: trackcourier-io
slug: trackcourier-io-agentic-access
source_filename: trackcourier-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/trackcourier-io-couriers-api-openapi.yml, openapi/trackcourier-io-tracking-api-openapi.yml,\n  openapi/trackcourier-io-webhooks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 7\n    acting: 5\n  by_consequence:\n    read: 7\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/couriers\n  method: get\n  operationId: listCouriers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/couriers/{slug}\n  method: get\n  operationId: getCourier\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/courier-page-screenshots/{sealed_token}\n  method: get\n  operationId: getCourierPageScreenshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/delivery-images/{sealed_token}\n  method: get\n  operationId: getProofOfDeliveryFile\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/track\n  method: get\n  operationId: trackShipment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks\n  method: get\n  operationId: listWebhooks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n\
  - path: /v1/webhooks\n  method: post\n  operationId: createWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/rotate-secret\n  method: post\n  operationId: rotateWebhookSigningSecret\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{webhook_id}\n  method: delete\n  operationId: deleteWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{webhook_id}\n  method: get\n  operationId: getWebhook\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/webhooks/{webhook_id}\n  method: put\n  operationId: updateWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/webhooks/{webhook_id}/test\n  method: post\n  operationId: fireTestWebhookEvent\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n"
source_yaml_url: https://artifacts.apis.io/trackcourier-io/agentic-access/trackcourier-io-agentic-access.yml
summary_line: 12 operations · 5 acting
tags:
- Shipment Tracking
- Tracking API
- Logistics
- Tracking History
- Couriers
- Proof of Delivery
- Webhook
- India
---
