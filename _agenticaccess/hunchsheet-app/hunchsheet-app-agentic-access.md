---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 3
api_specs:
- filename: hunchsheet-app-ask-api-openapi.yml
  format: yaml
  label: Hunch Ask API
  slug: hunchsheet-app-ask-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunchsheet-app/openapi/hunchsheet-app-ask-api-openapi.yml
- filename: hunchsheet-app-balance-api-openapi.yml
  format: yaml
  label: Hunch Balance API
  slug: hunchsheet-app-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunchsheet-app/openapi/hunchsheet-app-balance-api-openapi.yml
- filename: hunchsheet-app-checkout-api-openapi.yml
  format: yaml
  label: Hunch Checkout API
  slug: hunchsheet-app-checkout-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunchsheet-app/openapi/hunchsheet-app-checkout-api-openapi.yml
- filename: hunchsheet-app-quote-api-openapi.yml
  format: yaml
  label: Hunch Quote API
  slug: hunchsheet-app-quote-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunchsheet-app/openapi/hunchsheet-app-quote-api-openapi.yml
- filename: hunchsheet-app-trial-api-openapi.yml
  format: yaml
  label: Hunch Trial API
  slug: hunchsheet-app-trial-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/hunchsheet-app/openapi/hunchsheet-app-trial-api-openapi.yml
consequence_counts:
  physical: 1
  read: 3
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Hunch Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/checkout
operation_count: 5
overview: 'Hunch exposes 5 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 1 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Hunch
provider_slug: hunchsheet-app
slug: hunchsheet-app-agentic-access
source_filename: hunchsheet-app-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-11'\nmethod: generated\nsource: openapi/hunchsheet-app-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    connected: 3\n    acting: 2\n  by_consequence:\n    read: 3\n    write: 1\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /trial\n  method: post\n  operationId: getFreeAgentKey\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/quote\n  method: get\n  operationId: quoteJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/ask\n  method: post\n \
  \ operationId: askHunch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/balance\n  method: get\n  operationId: getHunchBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/checkout\n  method: post\n  operationId: getCheckoutLink\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/hunchsheet-app/agentic-access/hunchsheet-app-agentic-access.yml
summary_line: 5 operations · 2 acting
tags:
- Artificial Intelligence
- Spreadsheets
- Productivity
- Software-as-a-Service
- Automation
- Company
---
