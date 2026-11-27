---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 3
api_specs:
- filename: ibouniverse-com-brief-api-openapi.yml
  format: yaml
  label: IBO AI Brief API
  slug: ibouniverse-com-brief-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibouniverse-com/openapi/ibouniverse-com-brief-api-openapi.yml
- filename: ibouniverse-com-checkout-api-openapi.yml
  format: yaml
  label: IBO AI Checkout API
  slug: ibouniverse-com-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibouniverse-com/openapi/ibouniverse-com-checkout-api-openapi.yml
- filename: ibouniverse-com-inquiry-api-openapi.yml
  format: yaml
  label: IBO AI Inquiry API
  slug: ibouniverse-com-inquiry-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibouniverse-com/openapi/ibouniverse-com-inquiry-api-openapi.yml
- filename: ibouniverse-com-oauth-api-openapi.yml
  format: yaml
  label: IBO AI OAuth API
  slug: ibouniverse-com-oauth-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibouniverse-com/openapi/ibouniverse-com-oauth-api-openapi.yml
- filename: ibouniverse-com-offers-api-openapi.yml
  format: yaml
  label: IBO AI Offers API
  slug: ibouniverse-com-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibouniverse-com/openapi/ibouniverse-com-offers-api-openapi.yml
- filename: ibouniverse-com-order-api-openapi.yml
  format: yaml
  label: IBO AI Order API
  slug: ibouniverse-com-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/ibouniverse-com/openapi/ibouniverse-com-order-api-openapi.yml
consequence_counts:
  physical: 6
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: IBO AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/brief
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/brief/upload-url
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/inquiry
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/order/token
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /oauth/token
operation_count: 9
overview: 'IBO AI exposes 9 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 6 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: IBO AI
provider_slug: ibouniverse-com
slug: ibouniverse-com-agentic-access
source_filename: ibouniverse-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/ibouniverse-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 3\n    acting: 6\n  by_consequence:\n    read: 3\n    physical: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /api/offers\n  method: get\n  operationId: listOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/checkout\n  method: post\n  operationId: createCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/order\n  method: get\n  operationId: getOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/brief\n  method: post\n  operationId: submitBrief\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/brief/upload-url\n  method: post\n  operationId: createUploadUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required:\
  \ true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/order/token\n  method: post\n  operationId: exchangeOrderToken\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/inquiry\n  method: post\n  operationId: submitCustomInquiry\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/inquiry/status\n  method: get\n \
  \ operationId: getInquiryStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /oauth/token\n  method: post\n  operationId: oauthTokenExchange\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/ibouniverse-com/agentic-access/ibouniverse-com-agentic-access.yml
summary_line: 9 operations · 6 acting
tags:
- Artificial Intelligence
- Film
- Production
- Creative
- Marketing
---
