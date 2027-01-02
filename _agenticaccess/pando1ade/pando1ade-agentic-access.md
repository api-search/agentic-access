---
acting_count: 14
action_class_counts:
  acting: 14
api_specs:
- filename: pando1ade-authentication-api-openapi.yml
  format: yaml
  label: Pando Authentication API
  slug: pando1ade-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pando1ade/openapi/pando1ade-authentication-api-openapi.yml
- filename: pando1ade-inbound-apis-api-openapi.yml
  format: yaml
  label: Pando Inbound APIs API
  slug: pando1ade-inbound-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pando1ade/openapi/pando1ade-inbound-apis-api-openapi.yml
- filename: pando1ade-outbound-apis-api-openapi.yml
  format: yaml
  label: Pando Outbound APIs API
  slug: pando1ade-outbound-apis-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pando1ade/openapi/pando1ade-outbound-apis-api-openapi.yml
consequence_counts:
  physical: 8
  safety-critical: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Pando Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /inbound/api/transactions/optima/delivery-picklist
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /inbound/api/transactions/invoice/multi-erp-status
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /inbound/api/transactions/order/invoice-epod
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /inbound/api/transactions/order/material-invoice
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /inbound/api/transactions/order/truck-out
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /inbound/api/transactions/order/truck_in
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /outbound/api/order/freight-invoices
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /outbound/api/order/freight-provision
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /outbound/api/order/modified-picklist
operation_count: 14
overview: 'Pando exposes 14 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 write, 8 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pando
provider_slug: pando1ade
slug: pando1ade-agentic-access
source_filename: pando1ade-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-18'\nmethod: generated\nsource: openapi/pando1ade-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    acting: 14\n  by_consequence:\n    write: 5\n    safety-critical: 1\n    physical: 8\n  human_in_the_loop_required: 1\noperations:\n- path: /api/login\n  method: put\n  operationId: Login\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /inbound/api/masters/consignee\n  method: post\n  operationId: Customer Master\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /inbound/api/masters/material\n  method: post\n  operationId: Material Master\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /inbound/api/masters/transporter\n  method: post\n  operationId: Transporter Master\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /inbound/api/transactions/optima/delivery-picklist\n\
  \  method: post\n  operationId: Dispatch Data\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /inbound/api/transactions/order/material-invoice\n  method: post\n  operationId: Final Load\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /inbound/api/transactions/order/invoice-epod\n  method: post\n  operationId: GRN Proof of Delivery\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n\
  \    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /inbound/api/transactions/order/truck_in\n  method: post\n  operationId: Truck In\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /inbound/api/transactions/order/truck-out\n  method: post\n  operationId: Truck Out\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /inbound/api/transactions/invoice/multi-erp-status\n  method: post\n  operationId: Vendor Payment Status\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outbound/api/order/modified-picklist\n  method: post\n  operationId: Shipment Details\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outbound/api/proof-of-delivery-pando\n \
  \ method: post\n  operationId: POD\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outbound/api/order/freight-provision\n  method: post\n  operationId: Freight Provision\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /outbound/api/order/freight-invoices\n  method: post\n  operationId: Freight Invoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange:\
  \ true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/pando1ade/agentic-access/pando1ade-agentic-access.yml
summary_line: 14 operations · 14 acting · 1 human-in-the-loop
tags:
- Transportation
- Artificial Intelligence
- Logistics
- Enterprise
- TMS
---
