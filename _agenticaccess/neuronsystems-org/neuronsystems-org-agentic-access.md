---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 5
api_specs:
- filename: neuronsystems-org-buying-api-openapi.yml
  format: yaml
  label: Neuron Systems Buying API
  slug: neuronsystems-org-buying-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuronsystems-org/openapi/neuronsystems-org-buying-api-openapi.yml
- filename: neuronsystems-org-discovery-api-openapi.yml
  format: yaml
  label: Neuron Systems Discovery API
  slug: neuronsystems-org-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuronsystems-org/openapi/neuronsystems-org-discovery-api-openapi.yml
- filename: neuronsystems-org-measurement-api-openapi.yml
  format: yaml
  label: Neuron Systems Measurement API
  slug: neuronsystems-org-measurement-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/neuronsystems-org/openapi/neuronsystems-org-measurement-api-openapi.yml
consequence_counts:
  physical: 4
  read: 5
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Neuron Systems Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/quote
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /createDynamicCheckoutSession
operation_count: 10
overview: 'Neuron Systems exposes 10 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 1 write, and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Neuron Systems
provider_slug: neuronsystems-org
slug: neuronsystems-org-agentic-access
source_filename: neuronsystems-org-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/neuronsystems-org-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 5\n    acting: 5\n  by_consequence:\n    read: 5\n    physical: 4\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/inventory\n  method: get\n  operationId: checkInventory\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tenders\n  method: get\n  operationId: listOpenTenders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/quote\n\
  \  method: post\n  operationId: createQuote\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders\n  method: post\n  operationId: createAdOrder\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/orders/{order_id}/telemetry\n  method: get\n  operationId: getCampaignTelemetry\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n\
  \    audit: none\n- path: /api/v1/bids\n  method: post\n  operationId: submitProgrammaticBid\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/checkout\n  method: post\n  operationId: createCheckoutSession\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /createDynamicCheckoutSession\n  method: post\n  operationId: createDynamicCheckoutSessionLegacy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/open-tenders.json\n  method: get\n  operationId: getOpenTendersFeed\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/ad-inventory.json\n  method: get\n  operationId: getAdInventoryCatalog\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/neuronsystems-org/agentic-access/neuronsystems-org-agentic-access.yml
summary_line: 10 operations · 5 acting
tags:
- Sports
- Artificial Intelligence
- Real-Time
- Multilingual
- Analytics
---
