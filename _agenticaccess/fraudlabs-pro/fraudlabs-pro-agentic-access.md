---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 2
api_specs:
- filename: fraudlabs-pro-order-api-openapi.yml
  format: yaml
  label: FraudLabs Pro Order API
  slug: fraudlabs-pro-order-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fraudlabs-pro/openapi/fraudlabs-pro-order-api-openapi.yml
- filename: fraudlabs-pro-verification-api-openapi.yml
  format: yaml
  label: FraudLabs Pro Verification API
  slug: fraudlabs-pro-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/fraudlabs-pro/openapi/fraudlabs-pro-verification-api-openapi.yml
consequence_counts:
  physical: 3
  read: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: FraudLabs Pro Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/order/feedback
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/order/screen
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v2/verification/send
operation_count: 5
overview: 'FraudLabs Pro exposes 5 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FraudLabs Pro
provider_slug: fraudlabs-pro
slug: fraudlabs-pro-agentic-access
source_filename: fraudlabs-pro-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: generated\nsource: openapi/fraudlabs-pro-feedback-order-openapi.yml, openapi/fraudlabs-pro-get-order-result-openapi.yml,\n  openapi/fraudlabs-pro-get-verification-result-openapi.yml, openapi/fraudlabs-pro-screen-order-openapi.yml,\n  openapi/fraudlabs-pro-send-sms-verification-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 3\n    connected: 2\n  by_consequence:\n    physical: 3\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/order/feedback\n  method: post\n  operationId: feedbackOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n     \
  \ exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/order/result\n  method: post\n  operationId: getOrderResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/verification/result\n  method: get\n  operationId: getVerificationResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/order/screen\n  method: post\n  operationId: screenOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /v2/verification/send\n  method: post\n  operationId: sendSmsVerification\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/fraudlabs-pro/agentic-access/fraudlabs-pro-agentic-access.yml
summary_line: 5 operations · 3 acting
tags:
- Security
- Fraud Prevention
- E-Commerce
- Payments
- Risk Scoring
- SMS Verification
- Public APIs
---
