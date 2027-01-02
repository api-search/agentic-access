---
acting_count: 18
action_class_counts:
  acting: 18
  connected: 14
api_specs:
- filename: tenet-industries-openapi.yml
  format: yaml
  label: TenetOS API
  slug: tenetos-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tenet-industries/openapi/tenet-industries-openapi.yml
consequence_counts:
  physical: 11
  read: 14
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Tenet Industries Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /sourcing/orders
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /sourcing/orders/{number}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /sourcing/orders/{number}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /sourcing/orders/{number}/bom
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /sourcing/orders/{number}/bom/rows/{refs}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /sourcing/orders/{number}/gerbers
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /sourcing/orders/{number}/line-options/{refs}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /sourcing/orders/{number}/lines/{refs}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: DELETE
  path: /sourcing/orders/{number}/lines/{refs}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /sourcing/orders/{number}/pay
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /sourcing/orders/{number}/pnp
operation_count: 32
overview: 'Tenet Industries exposes 32 API operations that an AI agent could call, of which 18 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 14 read, 7 write, and 11 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tenet Industries
provider_slug: tenet-industries
slug: tenet-industries-agentic-access
source_filename: tenet-industries-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-04'\nmethod: generated\nsource: openapi/tenet-industries-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 32\n  by_action_class:\n    connected: 14\n    acting: 18\n  by_consequence:\n    read: 14\n    write: 7\n    physical: 11\n  human_in_the_loop_required: 0\noperations:\n- path: /auth/api-keys\n  method: get\n  operationId: tenetos_api_http_api_keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/api-keys\n  method: post\n  operationId: tenetos_api_http_new_api_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/api-keys/{key_id}\n  method: delete\n  operationId: tenetos_api_http_remove_api_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/members\n  method: get\n  operationId: tenetos_api_http_members\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/addresses\n  method: get\n  operationId: tenetos_api_http_addresses\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /auth/addresses\n\
  \  method: post\n  operationId: tenetos_api_http_add_address\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/addresses/{pk}/primary\n  method: put\n  operationId: tenetos_api_http_set_primary\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /auth/addresses/{pk}\n  method: delete\n  operationId: tenetos_api_http_remove_address\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sourcing/bom/template\n  method: get\n  operationId: tenetos_api_http_bom_template\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sourcing/bom/format\n  method: post\n  operationId: tenetos_api_http_bom_format\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sourcing/bom/columns\n  method: post\n  operationId: tenetos_api_http_bom_columns\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /sourcing/orders\n  method: post\n  operationId: tenetos_api_http_create_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sourcing/orders\n  method: get\n  operationId: tenetos_api_http_orders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sourcing/orders/{number}\n  method: delete\n  operationId: tenetos_api_http_delete_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sourcing/orders/{number}\n  method: put\n  operationId: tenetos_api_http_set_order\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sourcing/orders/{number}\n  method: get\n  operationId: tenetos_api_http_get_order\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sourcing/orders/{number}/files/{kind}\n  method: get\n  operationId: tenetos_api_http_download\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /sourcing/orders/{number}/pay\n  method: post\n  operationId: tenetos_api_http_pay\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sourcing/orders/{number}/line-options/{refs}\n  method: post\n  operationId: tenetos_api_http_line_options\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sourcing/orders/{number}/lines/{refs}\n  method: put\n  operationId:\
  \ tenetos_api_http_set_line\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sourcing/orders/{number}/lines/{refs}\n  method: delete\n  operationId: tenetos_api_http_drop_line\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sourcing/orders/{number}/bom\n  method: put\n  operationId: tenetos_api_http_set_bom\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sourcing/orders/{number}/bom\n  method: get\n  operationId: tenetos_api_http_get_bom\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sourcing/orders/{number}/bom/rows/{refs}\n  method: put\n  operationId: tenetos_api_http_set_bom_row\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sourcing/pcb/options\n  method: get\n  operationId: tenetos_api_http_pcb_options\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sourcing/orders/{number}/gerbers\n  method: put\n  operationId: tenetos_api_http_set_gerbers\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sourcing/orders/{number}/render/{side}\n  method: get\n  operationId: tenetos_api_http_render\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sourcing/orders/{number}/pnp\n  method: put\n  operationId: tenetos_api_http_set_pnp\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sourcing/orders/{number}/purchase\n  method: get\n  operationId: tenetos_api_http_purchase\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sourcing/orders/{number}/tracking\n  method: get\n  operationId: tenetos_api_http_tracking\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sourcing/stock\n  method: get\n  operationId: tenetos_api_http_own_stock\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sourcing/partners\n\
  \  method: get\n  operationId: tenetos_api_http_partner_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/tenet-industries/agentic-access/tenet-industries-agentic-access.yml
summary_line: 32 operations · 18 acting
tags:
- Company
- PCB Assembly
- Electronics Manufacturing
- Hardware
- Manufacturing
- Automation
- MCP
- Y Combinator
- Germany
---
