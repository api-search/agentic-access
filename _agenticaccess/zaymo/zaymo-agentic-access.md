---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 4
api_specs:
- filename: zaymo-custom-actions-api-openapi.yml
  format: yaml
  label: Zaymo Custom Actions API
  slug: zaymo-custom-actions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaymo/openapi/zaymo-custom-actions-api-openapi.yml
- filename: zaymo-customer-portal-api-openapi.yml
  format: yaml
  label: Zaymo Customer Portal API
  slug: zaymo-customer-portal-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaymo/openapi/zaymo-customer-portal-api-openapi.yml
- filename: zaymo-discounts-api-openapi.yml
  format: yaml
  label: Zaymo Discounts API
  slug: zaymo-discounts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaymo/openapi/zaymo-discounts-api-openapi.yml
- filename: zaymo-reactivate-api-openapi.yml
  format: yaml
  label: Zaymo Reactivate API
  slug: zaymo-reactivate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaymo/openapi/zaymo-reactivate-api-openapi.yml
- filename: zaymo-swap-up-api-openapi.yml
  format: yaml
  label: Zaymo Swap Up API
  slug: zaymo-swap-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaymo/openapi/zaymo-swap-up-api-openapi.yml
- filename: zaymo-upsells-api-openapi.yml
  format: yaml
  label: Zaymo Upsells API
  slug: zaymo-upsells-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zaymo/openapi/zaymo-upsells-api-openapi.yml
consequence_counts:
  physical: 1
  read: 4
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Zaymo Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /zaymo/customer-portal/send-now
operation_count: 11
overview: 'Zaymo exposes 11 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 6 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Zaymo
provider_slug: zaymo
slug: zaymo-agentic-access
source_filename: zaymo-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/zaymo-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 4\n    acting: 7\n  by_consequence:\n    read: 4\n    write: 6\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /zaymo/upsells/products\n  method: get\n  operationId: getProducts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /zaymo/upsells/add-product\n  method: post\n  operationId: addProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /zaymo/upsells/undo-add-product\n  method: post\n  operationId: undoAddProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /zaymo/customer-portal/subscription\n  method: get\n  operationId: getCurrentSubscription\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /zaymo/customer-portal/send-now\n  method: post\n  operationId: sendSubscriptionNow\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /zaymo/customer-portal/delay\n  method: post\n  operationId: delaySubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /zaymo/reactivate/cancelled-subscriptions\n  method: get\n  operationId: getCancelledSubscriptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /zaymo/reactivate/subscription\n  method: post\n  operationId: reactivateCancelledSubscription\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /zaymo/customer-portal/swap-product\n  method: post\n  operationId: swapSubscriptionProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /zaymo/custom-action\n  method: post\n  operationId: executeCustomAction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /zaymo/discounts/get-discount\n  method: get\n  operationId: getDiscount\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/zaymo/agentic-access/zaymo-agentic-access.yml
summary_line: 11 operations · 7 acting
tags:
- Interactive Email
- Subscription
- E-Commerce
- Marketing
- AMP Email
- Email
- Shopify
- Klaviyo
- MCP
- Upsells
---
