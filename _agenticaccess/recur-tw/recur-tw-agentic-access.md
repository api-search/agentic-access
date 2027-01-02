---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 5
api_specs:
- filename: recur-tw-checkout-sessions-api-openapi.yml
  format: yaml
  label: Recur Checkout Sessions API
  slug: recur-tw-checkout-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recur-tw/openapi/recur-tw-checkout-sessions-api-openapi.yml
- filename: recur-tw-products-api-openapi.yml
  format: yaml
  label: Recur Products API
  slug: recur-tw-products-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recur-tw/openapi/recur-tw-products-api-openapi.yml
- filename: recur-tw-subscription-schedules-api-openapi.yml
  format: yaml
  label: Recur Subscription Schedules API
  slug: recur-tw-subscription-schedules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recur-tw/openapi/recur-tw-subscription-schedules-api-openapi.yml
- filename: recur-tw-subscription-switching-api-openapi.yml
  format: yaml
  label: Recur Subscription Switching API
  slug: recur-tw-subscription-switching-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recur-tw/openapi/recur-tw-subscription-switching-api-openapi.yml
- filename: recur-tw-subscriptions-api-openapi.yml
  format: yaml
  label: Recur Subscriptions API
  slug: recur-tw-subscriptions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/recur-tw/openapi/recur-tw-subscriptions-api-openapi.yml
consequence_counts:
  physical: 2
  read: 5
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Recur Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout/sessions
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /checkout/sessions/{id}/expire
operation_count: 10
overview: 'Recur exposes 10 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 3 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Recur
provider_slug: recur-tw
slug: recur-tw-agentic-access
source_filename: recur-tw-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/recur-tw-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 5\n    connected: 5\n  by_consequence:\n    physical: 2\n    read: 5\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /checkout/sessions\n  method: post\n  operationId: createCheckoutSession\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checkout/sessions/{id}\n  method:\
  \ get\n  operationId: getCheckoutSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkout/sessions/{id}/expire\n  method: post\n  operationId: expireCheckoutSession\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /products\n  method: get\n  operationId: listProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /products/by-slug/{slug}\n  method: get\n  operationId: getProductBySlug\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/{subscriptionId}/switch-preview\n  method: get\n  operationId: getSwitchPreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/{subscriptionId}/switch\n  method: post\n  operationId: executeSwitch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /subscriptions/{subscriptionId}/cancel\n  method: post\n  operationId: cancelSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /subscriptions/{subscriptionId}/schedule\n  method: get\n  operationId: getSchedule\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /subscriptions/{subscriptionId}/schedule\n  method: delete\n  operationId: cancelSchedule\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/recur-tw/agentic-access/recur-tw-agentic-access.yml
summary_line: 10 operations · 5 acting
tags:
- Subscription
- Payments
- Creator Economy
- Taiwan
- Software-as-a-Service
---
