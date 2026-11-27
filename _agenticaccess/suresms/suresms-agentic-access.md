---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 4
api_specs:
- filename: suresms-authenticate-api-openapi.yml
  format: yaml
  label: SureSMS Authenticate API
  slug: suresms-authenticate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suresms/openapi/suresms-authenticate-api-openapi.yml
- filename: suresms-coverage-api-openapi.yml
  format: yaml
  label: SureSMS Coverage API
  slug: suresms-coverage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suresms/openapi/suresms-coverage-api-openapi.yml
- filename: suresms-message-api-openapi.yml
  format: yaml
  label: SureSMS Message API
  slug: suresms-message-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suresms/openapi/suresms-message-api-openapi.yml
- filename: suresms-messagestatus-api-openapi.yml
  format: yaml
  label: SureSMS Message Status API
  slug: suresms-messagestatus-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suresms/openapi/suresms-messagestatus-api-openapi.yml
- filename: suresms-price-api-openapi.yml
  format: yaml
  label: SureSMS Price API
  slug: suresms-price-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/suresms/openapi/suresms-price-api-openapi.yml
consequence_counts:
  physical: 1
  read: 4
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SureSMS Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/Message
operation_count: 7
overview: 'SureSMS exposes 7 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SureSMS
provider_slug: suresms
slug: suresms-agentic-access
source_filename: suresms-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-16'\nmethod: generated\nsource: openapi/suresms-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 4\n    acting: 3\n  by_consequence:\n    read: 4\n    write: 2\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/Message/{id}\n  method: get\n  operationId: Message_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ''\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Message/{id}\n  method: delete\n  operationId: Message_Delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ''\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/Message\n  method: post\n  operationId: Message_Post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - ''\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/MessageStatus/{id}\n  method: get\n  operationId: MessageStatus_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ''\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Coverage\n  method: get\n  operationId: Coverage_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n \
  \   - ''\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/Price/{query}\n  method: get\n  operationId: Price_Get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ''\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /token\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/suresms/agentic-access/suresms-agentic-access.yml
summary_line: 7 operations · 3 acting
tags:
- SMS Gateway
- Communications Platform
- Industry Solutions
- Integration Services
---
