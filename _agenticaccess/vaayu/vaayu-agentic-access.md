---
acting_count: 9
action_class_counts:
  acting: 9
  connected: 3
api_specs:
- filename: vaayu-beta-api-openapi.yml
  format: yaml
  label: Vaayu Beta API
  slug: vaayu-beta-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaayu/openapi/vaayu-beta-api-openapi.yml
- filename: vaayu-product-carbon-footprint-api-openapi.yml
  format: yaml
  label: Vaayu Product Carbon Footprint API
  slug: vaayu-product-carbon-footprint-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaayu/openapi/vaayu-product-carbon-footprint-api-openapi.yml
- filename: vaayu-shipment-api-openapi.yml
  format: yaml
  label: Vaayu Shipment API
  slug: vaayu-shipment-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/vaayu/openapi/vaayu-shipment-api-openapi.yml
consequence_counts:
  physical: 6
  read: 3
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Vaayu Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /account/{account}/shipment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PATCH
  path: /account/{account}/shipment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shipment/v2/account/{account}/shipment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /shipment/v2/account/{account}/shipment
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shipment/v2/account/{account}/shipment/emissions/checkout
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /shipment/v2/account/{account}/shipment/emissions/predict
operation_count: 12
overview: 'Vaayu exposes 12 API operations that an AI agent could call, of which 9 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 3 write, and 6 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Vaayu
provider_slug: vaayu
slug: vaayu-agentic-access
source_filename: vaayu-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/vaayu-product-carbon-footprint-openapi.yml, openapi/vaayu-shipment-v1-openapi.yml,\n  openapi/vaayu-shipment-v2-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    connected: 3\n    acting: 9\n  by_consequence:\n    read: 3\n    write: 3\n    physical: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /health\n  method: get\n  operationId: getHealth\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/{accountID}/product/estimate\n  method: post\n  operationId: newProduct\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/{accountID}/product/estimate\n  method: patch\n  operationId: updateProduct\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/{accountID}/product/estimate/sync\n  method: post\n  operationId: immediateEstimate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/{accountID}/product/{productID}/version/{versionID}/summary\n\
  \  method: get\n  operationId: getEstimateSummary\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /account/{account}/shipment\n  method: put\n  operationId: put-account-account-shipment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /account/{account}/shipment\n  method: patch\n  operationId: patch-account-account-shipment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /shipment/v2/account/{account}/shipment\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipment/v2/account/{account}/shipment\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipment/v2/account/{account}/shipment/{foreign_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /shipment/v2/account/{account}/shipment/emissions/checkout\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /shipment/v2/account/{account}/shipment/emissions/predict\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/vaayu/agentic-access/vaayu-agentic-access.yml
summary_line: 12 operations · 9 acting
tags:
- Company
- Carbon Accounting
- Sustainability
- Retail
- Fashion
- Life Cycle Assessment
- Emissions
- Climate
---
