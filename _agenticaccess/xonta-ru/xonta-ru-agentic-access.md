---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 1
api_specs:
- filename: xonta-ru-calendar-api-openapi.yml
  format: yaml
  label: Xonta Calendar API
  slug: xonta-ru-calendar-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xonta-ru/openapi/xonta-ru-calendar-api-openapi.yml
- filename: xonta-ru-documents-api-openapi.yml
  format: yaml
  label: Xonta Documents API
  slug: xonta-ru-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xonta-ru/openapi/xonta-ru-documents-api-openapi.yml
- filename: xonta-ru-requisites-api-openapi.yml
  format: yaml
  label: Xonta Requisites API
  slug: xonta-ru-requisites-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xonta-ru/openapi/xonta-ru-requisites-api-openapi.yml
- filename: xonta-ru-text-api-openapi.yml
  format: yaml
  label: Xonta Text API
  slug: xonta-ru-text-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/xonta-ru/openapi/xonta-ru-text-api-openapi.yml
consequence_counts:
  physical: 1
  read: 1
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Xonta Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/documents/invoice
operation_count: 11
overview: 'Xonta exposes 11 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read, 9 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Xonta
provider_slug: xonta-ru
slug: xonta-ru-agentic-access
source_filename: xonta-ru-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-29'\nmethod: generated\nsource: openapi/xonta-ru-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 1\n    acting: 10\n  by_consequence:\n    read: 1\n    write: 9\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/requisites/validate\n  method: post\n  operationId: validate_requisites\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/text/amount-in-words\n  method: post\n  operationId: amount_in_words\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/text/decline\n  method: post\n  operationId: decline_name\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/calendar/working-days\n  method: post\n  operationId: working_days\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/documents/invoice\n  method: post\n  operationId: make_invoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/documents/act\n  method: post\n  operationId: make_act\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/text/foreign-words\n  method: post\n  operationId: check_foreign_words\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/text/typograph\n  method: post\n  operationId:\
  \ typograph\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/text/transliterate\n  method: post\n  operationId: transliterate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/documents/parse\n  method: post\n  operationId: parse_document\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n-\
  \ path: /v1/text/medical-check\n  method: post\n  operationId: check_medical_text\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/xonta-ru/agentic-access/xonta-ru-agentic-access.yml
summary_line: 11 operations · 10 acting
tags:
- Marketplace
- Artificial Intelligence
- Agents
- B2B
- Russian
---
