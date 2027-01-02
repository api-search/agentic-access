---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 5
api_specs:
- filename: payjn-com-account-api-openapi.yml
  format: yaml
  label: PAYJN Account API
  slug: payjn-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payjn-com/openapi/payjn-com-account-api-openapi.yml
- filename: payjn-com-collections-api-openapi.yml
  format: yaml
  label: PAYJN Collections API
  slug: payjn-com-collections-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payjn-com/openapi/payjn-com-collections-api-openapi.yml
- filename: payjn-com-payouts-api-openapi.yml
  format: yaml
  label: PAYJN Payouts API
  slug: payjn-com-payouts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/payjn-com/openapi/payjn-com-payouts-api-openapi.yml
consequence_counts:
  physical: 3
  read: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PAYJN Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api-pay/collection/order/create-api
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api-pay/collection/order/create-h5
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api-pay/payout/order/create
operation_count: 8
overview: 'PAYJN exposes 8 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PAYJN
provider_slug: payjn-com
slug: payjn-com-agentic-access
source_filename: payjn-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-02'\nmethod: generated\nsource: openapi/payjn-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 3\n    connected: 5\n  by_consequence:\n    physical: 3\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api-pay/collection/order/create-h5\n  method: post\n  operationId: collectionsCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-pay/collection/order/create-api\n\
  \  method: post\n  operationId: collectionsCreateApi\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-pay/collection/order/query\n  method: post\n  operationId: collectionsQuery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-pay/collection/merchant/paymentMethods\n  method: post\n  operationId: collectionsPaymentMethods\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-pay/collection/merchant/historySuccessOrder\n  method: post\n  operationId: collectionsDailySuccess\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-pay/payout/order/create\n  method: post\n  operationId: payoutsCreate\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api-pay/payout/order/query\n  method: post\n  operationId: payoutsQuery\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api-pay/balance/query\n  method: post\n  operationId: balance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/payjn-com/agentic-access/payjn-com-agentic-access.yml
summary_line: 8 operations · 3 acting
tags:
- Company
- Payments
- Asia
- Fintech
---
