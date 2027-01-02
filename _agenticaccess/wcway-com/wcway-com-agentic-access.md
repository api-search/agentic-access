---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 3
api_specs:
- filename: wcway-com-billing-api-openapi.yml
  format: yaml
  label: wcway Billing API
  slug: wcway-com-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wcway-com/openapi/wcway-com-billing-api-openapi.yml
- filename: wcway-com-partner-api-openapi.yml
  format: yaml
  label: wcway Partner API
  slug: wcway-com-partner-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wcway-com/openapi/wcway-com-partner-api-openapi.yml
- filename: wcway-com-submissions-api-openapi.yml
  format: yaml
  label: wcway Submissions API
  slug: wcway-com-submissions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wcway-com/openapi/wcway-com-submissions-api-openapi.yml
- filename: wcway-com-toilets-api-openapi.yml
  format: yaml
  label: wcway Toilets API
  slug: wcway-com-toilets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/wcway-com/openapi/wcway-com-toilets-api-openapi.yml
consequence_counts:
  physical: 1
  read: 3
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: wcway Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/billing/checkout
operation_count: 13
overview: 'wcway exposes 13 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 9 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: wcway
provider_slug: wcway-com
slug: wcway-com-agentic-access
source_filename: wcway-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-28'\nmethod: generated\nsource: openapi/wcway-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    connected: 3\n    acting: 10\n  by_consequence:\n    read: 3\n    write: 9\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/toilets/nearest\n  method: get\n  operationId: findToiletsNear\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/toilets\n  method: get\n  operationId: listToiletsInArea\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /api/v1/submissions\n  method: post\n  operationId: submitToilet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/toilets/{id}/confirmations\n  method: post\n  operationId: confirmToilet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/toilets/{id}/ratings\n  method: post\n  operationId: rateToilet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n     \
  \ triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/toilets/{id}/reports\n  method: post\n  operationId: reportToilet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/toilets/{id}/claims\n  method: post\n  operationId: claimToilet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/partner/listings/{id}\n  method: patch\n  operationId: updatePartnerProfile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n  \
  \  token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/billing/checkout\n  method: post\n  operationId: startCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/billing/portal\n  method: post\n  operationId: openBillingPortal\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/billing/webhook\n  method: post\n  operationId: receiveStripeEvent\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/toilets/{id}/votes\n  method: post\n  operationId: correctToilet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/toilets/{id}\n  method: get\n  operationId: getToilet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/wcway-com/agentic-access/wcway-com-agentic-access.yml
summary_line: 13 operations · 10 acting
tags:
- Public Toilets
- Open Data
- Developer API
---
