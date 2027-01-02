---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 2
api_specs:
- filename: parcelsapp-webhooks-api-openapi.yml
  format: yaml
  label: Parcels App Webhooks API
  slug: parcelsapp-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcelsapp/openapi/parcelsapp-webhooks-api-openapi.yml
- filename: parcelsapp-account-api-openapi.yml
  format: yaml
  label: Parcels App Account API
  slug: parcelsapp-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcelsapp/openapi/parcelsapp-account-api-openapi.yml
- filename: parcelsapp-delivery-estimates-api-openapi.yml
  format: yaml
  label: Parcels App Delivery Estimates API
  slug: parcelsapp-delivery-estimates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcelsapp/openapi/parcelsapp-delivery-estimates-api-openapi.yml
- filename: parcelsapp-tracking-api-openapi.yml
  format: yaml
  label: Parcels App Tracking API
  slug: parcelsapp-tracking-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/parcelsapp/openapi/parcelsapp-tracking-api-openapi.yml
consequence_counts:
  physical: 1
  read: 2
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Parcels App Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shipments/tracking
operation_count: 4
overview: 'Parcels App exposes 4 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 1 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Parcels App
provider_slug: parcelsapp
slug: parcelsapp-agentic-access
source_filename: parcelsapp-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/parcelsapp-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 4\n  by_action_class:\n    connected: 2\n    acting: 2\n  by_consequence:\n    read: 2\n    physical: 1\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /account\n  method: get\n  operationId: getAccountUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipments/tracking\n  method: post\n  operationId: createTrackingRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipments/tracking\n  method: get\n  operationId: readTrackingResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /parcels-webhook\n  method: post\n  operationId: receiveTrackingWebhook\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/parcelsapp/agentic-access/parcelsapp-agentic-access.yml
summary_line: 4 operations · 2 acting
tags:
- Parcel Tracking
- Shipment Status
- Package Tracking
- Logistics
- Shipping
- Carrier
---
