---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 9
api_specs:
- filename: cyberforward-us-account-api-openapi.yml
  format: yaml
  label: CyberForward Account API
  slug: cyberforward-us-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberforward-us/openapi/cyberforward-us-account-api-openapi.yml
- filename: cyberforward-us-receipts-api-openapi.yml
  format: yaml
  label: CyberForward Receipts API
  slug: cyberforward-us-receipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberforward-us/openapi/cyberforward-us-receipts-api-openapi.yml
- filename: cyberforward-us-tools-api-openapi.yml
  format: yaml
  label: CyberForward Tools API
  slug: cyberforward-us-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberforward-us/openapi/cyberforward-us-tools-api-openapi.yml
- filename: cyberforward-us-top-up-api-openapi.yml
  format: yaml
  label: CyberForward Top Up API
  slug: cyberforward-us-top-up-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/cyberforward-us/openapi/cyberforward-us-top-up-api-openapi.yml
consequence_counts:
  physical: 5
  read: 9
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: CyberForward Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/tools/buy_shipping_label
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/tools/capacitysim_buy
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/tools/track_shipment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/tools/void_shipping_label
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/topup
operation_count: 23
overview: 'CyberForward exposes 23 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 9 write, and 5 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: CyberForward
provider_slug: cyberforward-us
slug: cyberforward-us-agentic-access
source_filename: cyberforward-us-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/cyberforward-us-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 23\n  by_action_class:\n    acting: 14\n    connected: 9\n  by_consequence:\n    write: 9\n    read: 9\n    physical: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/tools/account_status\n  method: post\n  operationId: account_status\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/get_shipping_rates\n  method: post\n  operationId: get_shipping_rates\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/buy_shipping_label\n  method: post\n  operationId: buy_shipping_label\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/void_shipping_label\n  method: post\n  operationId: void_shipping_label\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/track_shipment\n\
  \  method: post\n  operationId: track_shipment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/screen_denied_party\n  method: post\n  operationId: screen_denied_party\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/request_freight_quote\n  method: post\n  operationId: request_freight_quote\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/capacity_quick_check\n  method: post\n  operationId: capacity_quick_check\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/capacitysim_buy\n  method: post\n  operationId: capacitysim_buy\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/cyberforward_start_trial\n  method: post\n  operationId: cyberforward_start_trial\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/cyberforward_erp_bookkeeping\n  method: post\n  operationId: cyberforward_erp_bookkeeping\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/cyberforward_cartage_coordinator\n  method: post\n  operationId: cyberforward_cartage_coordinator\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/cyberforward_integrations\n  method: post\n  operationId:\
  \ cyberforward_integrations\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/cyberforward_transition\n  method: post\n  operationId: cyberforward_transition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tools/cf_list_shipments\n  method: post\n  operationId: cf_list_shipments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/cf_get_tracking\n  method: post\n  operationId: cf_get_tracking\n \
  \ x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/cf_list_quotes\n  method: post\n  operationId: cf_list_quotes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/cf_get_quote_request\n  method: post\n  operationId: cf_get_quote_request\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/cf_list_documents\n  method: post\n  operationId: cf_list_documents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tools/cf_create_quote_request\n  method: post\n  operationId: cf_create_quote_request\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/receipts\n  method: get\n  operationId: listReceipts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/topup\n  method: post\n  operationId: createTopup\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n"
source_yaml_url: https://artifacts.apis.io/cyberforward-us/agentic-access/cyberforward-us-agentic-access.yml
summary_line: 23 operations · 14 acting
tags:
- Company
- Freight Forwarding
- Logistics
- Shipping
- Sanctions Screening
- MCP
- AI Agents
- Warehousing
---
