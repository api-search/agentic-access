---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 11
api_specs:
- filename: orboni-com-checkout-sessions-api-openapi.yml
  format: yaml
  label: Orboni Checkout Sessions API
  slug: orboni-com-checkout-sessions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orboni-com/openapi/orboni-com-checkout-sessions-api-openapi.yml
- filename: orboni-com-currencies-api-openapi.yml
  format: yaml
  label: Orboni Currencies API
  slug: orboni-com-currencies-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orboni-com/openapi/orboni-com-currencies-api-openapi.yml
- filename: orboni-com-events-api-openapi.yml
  format: yaml
  label: Orboni Events API
  slug: orboni-com-events-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orboni-com/openapi/orboni-com-events-api-openapi.yml
- filename: orboni-com-payment-links-api-openapi.yml
  format: yaml
  label: Orboni Payment Links API
  slug: orboni-com-payment-links-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orboni-com/openapi/orboni-com-payment-links-api-openapi.yml
- filename: orboni-com-payment-methods-api-openapi.yml
  format: yaml
  label: Orboni Payment Methods API
  slug: orboni-com-payment-methods-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orboni-com/openapi/orboni-com-payment-methods-api-openapi.yml
- filename: orboni-com-refunds-api-openapi.yml
  format: yaml
  label: Orboni Refunds API
  slug: orboni-com-refunds-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orboni-com/openapi/orboni-com-refunds-api-openapi.yml
- filename: orboni-com-webhooks-api-openapi.yml
  format: yaml
  label: Orboni Webhooks API
  slug: orboni-com-webhooks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/orboni-com/openapi/orboni-com-webhooks-api-openapi.yml
consequence_counts:
  physical: 7
  read: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Orboni Agentic Access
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
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /events/{id}/resend
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment_links
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payment_links/{id}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /refunds
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /refunds/{id}/void
operation_count: 18
overview: 'Orboni exposes 18 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read and 7 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Orboni
provider_slug: orboni-com
slug: orboni-com-agentic-access
source_filename: orboni-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/orboni-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 18\n  by_action_class:\n    acting: 7\n    connected: 11\n  by_consequence:\n    physical: 7\n    read: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /checkout/sessions\n  method: post\n  operationId: createCheckoutSession\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /checkout/sessions\n  method: get\n  operationId:\
  \ listCheckoutSessions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkout/sessions/{id}\n  method: get\n  operationId: retrieveCheckoutSession\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /checkout/sessions/{id}/expire\n  method: post\n  operationId: expireCheckoutSession\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment_methods\n  method: get\n  operationId: listPaymentMethods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /public/payment_methods\n  method: get\n  operationId: listPublicPaymentMethods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /currencies\n  method: get\n  operationId: listCurrencies\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events\n  method: get\n  operationId: listEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/{id}\n  method: get\n  operationId: retrieveEvent\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /events/{id}/resend\n  method: post\n  operationId: resendEvent\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /refunds\n  method: post\n  operationId: createRefund\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /refunds\n  method: get\n  operationId: listRefunds\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /refunds/{id}\n  method: get\n  operationId: retrieveRefund\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /refunds/{id}/void\n  method: post\n  operationId: voidRefund\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment_links\n  method: post\n  operationId: createPaymentLink\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payment_links\n  method: get\n  operationId: listPaymentLinks\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment_links/{id}\n  method: get\n  operationId: retrievePaymentLink\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payment_links/{id}\n  method: post\n  operationId: updatePaymentLink\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/orboni-com/agentic-access/orboni-com-agentic-access.yml
summary_line: 18 operations · 7 acting
tags:
- Checkout
- Crypto Payments
- Non-Custodial
- Online Payments
- Payment Gateway
- Webhook
---
