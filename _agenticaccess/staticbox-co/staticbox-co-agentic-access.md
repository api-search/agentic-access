---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 2
api_specs:
- filename: staticbox-co-billing-api-openapi.yml
  format: yaml
  label: StaticBox Billing API
  slug: staticbox-co-billing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staticbox-co/openapi/staticbox-co-billing-api-openapi.yml
- filename: staticbox-co-browser-api-openapi.yml
  format: yaml
  label: StaticBox Browser API
  slug: staticbox-co-browser-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staticbox-co/openapi/staticbox-co-browser-api-openapi.yml
- filename: staticbox-co-start-api-openapi.yml
  format: yaml
  label: StaticBox Start API
  slug: staticbox-co-start-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/staticbox-co/openapi/staticbox-co-start-api-openapi.yml
consequence_counts:
  physical: 1
  read: 2
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: StaticBox Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/billing/checkout
operation_count: 5
overview: 'StaticBox exposes 5 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: StaticBox
provider_slug: staticbox-co
slug: staticbox-co-agentic-access
source_filename: staticbox-co-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-11'\nmethod: generated\nsource: openapi/staticbox-co-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 3\n    connected: 2\n  by_consequence:\n    write: 2\n    physical: 1\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/start\n  method: post\n  operationId: start\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/checkout\n  method: post\n  operationId: getCardCheckout\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/billing/topup\n  method: get\n  operationId: buyBox\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/billing/pass\n  method: get\n  operationId: buySixDayPass\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/browser/navigate\n  method: post\n  operationId: navigate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n \
  \     triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/staticbox-co/agentic-access/staticbox-co-agentic-access.yml
summary_line: 5 operations · 3 acting
tags:
- Company
- Browser
- Automation
- AI Agents
- Cloud
---
