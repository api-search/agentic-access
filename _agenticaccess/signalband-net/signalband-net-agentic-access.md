---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 10
api_specs:
- filename: signalband-net-account-api-openapi.yml
  format: yaml
  label: Signal Band Account API
  slug: signalband-net-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalband-net/openapi/signalband-net-account-api-openapi.yml
- filename: signalband-net-checkout-api-openapi.yml
  format: yaml
  label: Signal Band Checkout API
  slug: signalband-net-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalband-net/openapi/signalband-net-checkout-api-openapi.yml
- filename: signalband-net-engines-api-openapi.yml
  format: yaml
  label: Signal Band Engines API
  slug: signalband-net-engines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalband-net/openapi/signalband-net-engines-api-openapi.yml
- filename: signalband-net-offers-api-openapi.yml
  format: yaml
  label: Signal Band Offers API
  slug: signalband-net-offers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/signalband-net/openapi/signalband-net-offers-api-openapi.yml
consequence_counts:
  physical: 1
  read: 10
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Signal Band Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/checkout
operation_count: 16
overview: 'Signal Band exposes 16 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read, 5 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Signal Band
provider_slug: signalband-net
slug: signalband-net-agentic-access
source_filename: signalband-net-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-24'\nmethod: generated\nsource: openapi/signalband-net-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 10\n    acting: 6\n  by_consequence:\n    read: 10\n    physical: 1\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/engines\n  method: get\n  operationId: listEngines\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/offers\n  method: get\n  operationId: listOffers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/checkout\n\
  \  method: post\n  operationId: createCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/checkout/{sessionId}/claim\n  method: get\n  operationId: claimPurchase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account/receipt\n  method: get\n  operationId: getReceipt\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/engines/startup-soundcheck\n  method: get\n  operationId: get_startup_soundcheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/engines/startup-soundcheck/run\n  method: post\n  operationId: run_startup_soundcheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/engines/business-soundcheck\n  method: get\n  operationId: get_business_soundcheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/engines/business-soundcheck/run\n  method: post\n  operationId:\
  \ run_business_soundcheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/engines/agent-soundcheck\n  method: get\n  operationId: get_agent_soundcheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/engines/agent-soundcheck/run\n  method: post\n  operationId: run_agent_soundcheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/engines/venture-readiness\n  method: get\n  operationId: get_venture_readiness\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/engines/venture-readiness/run\n  method: post\n  operationId: run_venture_readiness\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/engines/ai-business-case\n  method: get\n  operationId: get_ai_business_case\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/engines/ai-business-case/run\n  method: post\n  operationId: run_ai_business_case\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/signalband-net/agentic-access/signalband-net-agentic-access.yml
summary_line: 16 operations · 6 acting
tags:
- Decision Intelligence
- Software-as-a-Service
- Cybersecurity
- Data Analytics
- Australia
---
