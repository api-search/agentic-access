---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 1
api_specs:
- filename: localrank42-dev-a2a-api-openapi.yml
  format: yaml
  label: localrank42 A2a API
  slug: localrank42-dev-a2a-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localrank42-dev/openapi/localrank42-dev-a2a-api-openapi.yml
- filename: localrank42-dev-account-api-openapi.yml
  format: yaml
  label: localrank42 Account API
  slug: localrank42-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localrank42-dev/openapi/localrank42-dev-account-api-openapi.yml
- filename: localrank42-dev-answers-api-openapi.yml
  format: yaml
  label: localrank42 Answers API
  slug: localrank42-dev-answers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localrank42-dev/openapi/localrank42-dev-answers-api-openapi.yml
- filename: localrank42-dev-pricing-api-openapi.yml
  format: yaml
  label: localrank42 Pricing API
  slug: localrank42-dev-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/localrank42-dev/openapi/localrank42-dev-pricing-api-openapi.yml
consequence_counts:
  physical: 3
  read: 1
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: localrank42 Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /a2a
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/billing/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/local-answer
operation_count: 6
overview: 'localrank42 exposes 6 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read, 2 write, and 3 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: localrank42
provider_slug: localrank42-dev
slug: localrank42-dev-agentic-access
source_filename: localrank42-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/localrank42-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 5\n    connected: 1\n  by_consequence:\n    physical: 3\n    write: 2\n    read: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /a2a\n  method: post\n  operationId: a2aMessageSend\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/auth/register\n  method: post\n  operationId:\
  \ register\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/billing/checkout\n  method: post\n  operationId: createCheckout\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/demo/local-answer\n  method: post\n  operationId: demoLocalAnswer\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /v1/local-answer\n  method: post\n  operationId: localAnswer\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/pricing\n  method: get\n  operationId: getPricing\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/localrank42-dev/agentic-access/localrank42-dev-agentic-access.yml
summary_line: 6 operations · 5 acting
tags:
- Company
- AI Visibility
- Generative Engine Optimization
- Local SEO
- Marketing
- Competitor Analysis
- MCP
- A2A
---
