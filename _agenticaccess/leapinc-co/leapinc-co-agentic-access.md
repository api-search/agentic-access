---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 6
api_specs:
- filename: leapinc-co-openapi.json
  format: json
  label: Leap Public API
  slug: leap-public-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/leapinc-co/openapi/leapinc-co-openapi.json
consequence_counts:
  read: 6
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Leap Inc Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Leap Inc exposes 7 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Leap Inc
provider_slug: leapinc-co
slug: leapinc-co-agentic-access
source_filename: leapinc-co-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-20'\nmethod: generated\nsource: openapi/leapinc-co-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 6\n    acting: 1\n  by_consequence:\n    read: 6\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/store\n  method: get\n  operationId: get_store_v1_store_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/brand\n  method: get\n  operationId: get_brand_v1_brand_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/transactions\n  method:\
  \ get\n  operationId: get_transactions_v1_transactions_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/visits\n  method: get\n  operationId: get_visits_v1_visits_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inventory/receiving/{receiving_id}\n  method: get\n  operationId: get_inventory_receiving_details_v1_inventory_receiving__receiving_id__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/inventory/receiving\n  method: get\n  operationId: get_inventory_receiving_list_v1_inventory_receiving_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /v1/inventory/receiving/csv_upload\n  method: post\n  operationId: post_inventory_receiving_csv_upload_v1_inventory_receiving_csv_upload_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/leapinc-co/agentic-access/leapinc-co-agentic-access.yml
summary_line: 7 operations · 1 acting
tags:
- Company
- Retail
- Platform
- Omnichannel
- Inventory
---
