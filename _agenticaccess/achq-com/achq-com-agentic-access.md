---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 2
api_specs:
- filename: achq-com-onboarding-api-openapi.yml
  format: yaml
  label: ACHQ Onboarding API
  slug: achq-com-onboarding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/achq-com/openapi/achq-com-onboarding-api-openapi.yml
- filename: achq-com-platform-api-api-openapi.yml
  format: yaml
  label: ACHQ Platform API
  slug: achq-com-platform-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/achq-com/openapi/achq-com-platform-api-api-openapi.yml
consequence_counts:
  physical: 7
  read: 2
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ACHQ Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /?bankaccountpayment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /?cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /?events
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /?hold
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /?refund
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /?tokenpayment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /?update
operation_count: 14
overview: 'ACHQ exposes 14 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 5 write, and 7 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ACHQ
provider_slug: achq-com
slug: achq-com-agentic-access
source_filename: achq-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/achq-com-platform-api-openapi.yml, openapi/achq-com-speedchexonboarding-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    acting: 12\n    connected: 2\n  by_consequence:\n    write: 5\n    physical: 7\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /?bankID\n  method: post\n  operationId: bankaccountid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?bankaccountpayment\n  method: post\n\
  \  operationId: bankpayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?bankstatus\n  method: post\n  operationId: bank-account-status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?cancel\n  method: post\n  operationId: cancelpayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?createtoken\n  method: post\n  operationId: banktoken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?events\n  method: post\n  operationId: eventmonitor\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?hold\n  method: post\n  operationId: holdpayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?refund\n  method: post\n  operationId: refundpayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?settlementdetails\n  method: post\n  operationId: settlement-details\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /?settlements\n  method: post\n  operationId: get-settlements\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /?tokenpayment\n  method: post\n  operationId: tokenizedpayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /?update\n  method: post\n  operationId: updatepayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /onboarding\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /onboarding/fees\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/achq-com/agentic-access/achq-com-agentic-access.yml
summary_line: 14 operations · 12 acting
tags:
- ACH
- Payments
- eCheck
- Payment Gateway
- Bank Account Verification
- Tokenization
- Embedded Payments
- Merchant Onboarding
- Fintech
---
