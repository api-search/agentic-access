---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 5
api_specs:
- filename: axal-account-api-openapi.yml
  format: yaml
  label: Axal Account API
  slug: axal-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axal/openapi/axal-account-api-openapi.yml
- filename: axal-boards-api-openapi.yml
  format: yaml
  label: Axal Boards API
  slug: axal-boards-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axal/openapi/axal-boards-api-openapi.yml
- filename: axal-orders-api-openapi.yml
  format: yaml
  label: Axal Orders API
  slug: axal-orders-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axal/openapi/axal-orders-api-openapi.yml
- filename: axal-quotes-api-openapi.yml
  format: yaml
  label: Axal Quotes API
  slug: axal-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axal/openapi/axal-quotes-api-openapi.yml
- filename: axal-substitutions-api-openapi.yml
  format: yaml
  label: Axal Substitutions API
  slug: axal-substitutions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/axal/openapi/axal-substitutions-api-openapi.yml
consequence_counts:
  physical: 1
  read: 5
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Axal Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/quotes/{quote_id}/order
operation_count: 10
overview: 'Axal exposes 10 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 4 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Axal
provider_slug: axal
slug: axal-agentic-access
source_filename: axal-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-10'\nmethod: generated\nsource: openapi/axal-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    connected: 5\n    acting: 5\n  by_consequence:\n    read: 5\n    write: 4\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/account\n  method: get\n  operationId: get_account_api_account_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account\n  method: post\n  operationId: set_up_api_account_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/boards\n  method: post\n  operationId: create_board_api_boards_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/boards\n  method: patch\n  operationId: update_board_api_boards_patch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/boards\n  method: get\n  operationId: list_boards_api_boards_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/boards/{board_id}\n  method: get\n  operationId: get_board_api_boards__board_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/boards/{board_id}/quotes\n  method: post\n  operationId: create_quote_api_boards__board_id__quotes_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/quotes/{quote_id}\n  method: get\n  operationId: get_quote_api_quotes__quote_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/quotes/{quote_id}/order\n  method: post\n\
  \  operationId: order_quote_api_quotes__quote_id__order_post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/substitutions\n  method: get\n  operationId: list_substitutions_api_substitutions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/axal/agentic-access/axal-agentic-access.yml
summary_line: 10 operations · 5 acting
tags:
- Company
- PCB
- Assembly
- Manufacturing
- Rapid-Prototype
---
