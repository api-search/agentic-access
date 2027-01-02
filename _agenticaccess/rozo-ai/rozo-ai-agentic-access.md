---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 8
api_specs:
- filename: rozo-ai-discovery-api-openapi.yml
  format: yaml
  label: ROZO Discovery API
  slug: rozo-ai-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rozo-ai/openapi/rozo-ai-discovery-api-openapi.yml
- filename: rozo-ai-orders-api-openapi.yml
  format: yaml
  label: ROZO Orders API
  slug: rozo-ai-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rozo-ai/openapi/rozo-ai-orders-api-openapi.yml
- filename: rozo-ai-ownership-api-openapi.yml
  format: yaml
  label: ROZO Ownership API
  slug: rozo-ai-ownership-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rozo-ai/openapi/rozo-ai-ownership-api-openapi.yml
- filename: rozo-ai-payments-api-openapi.yml
  format: yaml
  label: ROZO Payments API
  slug: rozo-ai-payments-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rozo-ai/openapi/rozo-ai-payments-api-openapi.yml
- filename: rozo-ai-quotes-api-openapi.yml
  format: yaml
  label: ROZO Quotes API
  slug: rozo-ai-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rozo-ai/openapi/rozo-ai-quotes-api-openapi.yml
- filename: rozo-ai-stellar-signing-api-openapi.yml
  format: yaml
  label: ROZO Stellar signing API
  slug: rozo-ai-stellar-signing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rozo-ai/openapi/rozo-ai-stellar-signing-api-openapi.yml
consequence_counts:
  physical: 4
  read: 8
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ROZO Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /funding/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /funding/orders/{fundingId}/signing-requests
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /payments/{paymentId}/payin
operation_count: 16
overview: 'ROZO exposes 16 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read, 4 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ROZO
provider_slug: rozo-ai
slug: rozo-ai-agentic-access
source_filename: rozo-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/rozo-ai-openapi-funding-v1.2.0.yaml, openapi/rozo-ai-openapi-v2.0.0.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 8\n    acting: 8\n  by_consequence:\n    read: 8\n    write: 4\n    physical: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /funding/capabilities\n  method: get\n  operationId: getFundingCapabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funding/ownership/challenges\n  method: post\n  operationId: createOwnershipChallenge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /funding/ownership/verify\n  method: post\n  operationId: verifyOwnershipChallenge\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /funding/quotes\n  method: post\n  operationId: createFundingQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /funding/quotes/{quoteId}\n  method: get\n  operationId: getFundingQuote\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funding/orders\n  method: get\n  operationId: getFundingOrderByOrderId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funding/orders\n  method: post\n  operationId: createFundingOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /funding/orders/{fundingId}\n  method: get\n  operationId: getFundingOrder\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /funding/orders/{fundingId}/signing-requests\n  method: post\n  operationId: createStellarSigningRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /funding/signing-requests/{signingRequestId}\n  method: get\n  operationId: getStellarSigningRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /funding/signing-requests/{signingRequestId}/submit\n  method: post\n  operationId: submitStellarSigningRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n     \
  \ human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /\n  method: post\n  operationId: createPayment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payments\n  method: get\n  operationId: listPayments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/{paymentId}\n  method: get\n  operationId: getPayment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/order/{appId}/{orderId}\n  method: get\n  operationId:\
  \ getPaymentByOrderId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /payments/{paymentId}/payin\n  method: post\n  operationId: registerPayin\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/rozo-ai/agentic-access/rozo-ai-agentic-access.yml
summary_line: 16 operations · 8 acting
tags:
- Fintech
- Crypto Payments
- AI Marketplace
- Stablecoins
- Payments Platform
---
