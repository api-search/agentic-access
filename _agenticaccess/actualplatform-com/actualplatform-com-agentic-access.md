---
acting_count: 10
action_class_counts:
  acting: 10
  connected: 5
api_specs:
- filename: actualplatform-com-api-scan-api-openapi.yml
  format: yaml
  label: Actual Api Scan API
  slug: actualplatform-com-api-scan-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actualplatform-com/openapi/actualplatform-com-api-scan-api-openapi.yml
- filename: actualplatform-com-ereceipts-api-openapi.yml
  format: yaml
  label: Actual Ereceipts API
  slug: actualplatform-com-ereceipts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actualplatform-com/openapi/actualplatform-com-ereceipts-api-openapi.yml
- filename: actualplatform-com-health-api-openapi.yml
  format: yaml
  label: Actual Health API
  slug: actualplatform-com-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actualplatform-com/openapi/actualplatform-com-health-api-openapi.yml
- filename: actualplatform-com-monetization-api-openapi.yml
  format: yaml
  label: Actual Monetization API
  slug: actualplatform-com-monetization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actualplatform-com/openapi/actualplatform-com-monetization-api-openapi.yml
- filename: actualplatform-com-process-api-openapi.yml
  format: yaml
  label: Actual Process API
  slug: actualplatform-com-process-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actualplatform-com/openapi/actualplatform-com-process-api-openapi.yml
- filename: actualplatform-com-product-lookup-api-openapi.yml
  format: yaml
  label: Actual Product Lookup API
  slug: actualplatform-com-product-lookup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actualplatform-com/openapi/actualplatform-com-product-lookup-api-openapi.yml
- filename: actualplatform-com-purchase-validation-api-openapi.yml
  format: yaml
  label: Actual Purchase Validation API
  slug: actualplatform-com-purchase-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/actualplatform-com/openapi/actualplatform-com-purchase-validation-api-openapi.yml
consequence_counts:
  physical: 1
  read: 5
  write: 9
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Actual Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /purchase_validation/v14
operation_count: 15
overview: 'Actual exposes 15 API operations that an AI agent could call, of which 10 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 9 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Actual
provider_slug: actualplatform-com
slug: actualplatform-com-agentic-access
source_filename: actualplatform-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-30'\nmethod: generated\nsource: openapi/actualplatform-com-e-receipt-openapi.yml, openapi/actualplatform-com-product-intelligence-openapi.yml,\n  openapi/actualplatform-com-purchase-validation-openapi.yml, openapi/actualplatform-com-scan-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    acting: 10\n    connected: 5\n  by_consequence:\n    write: 9\n    read: 5\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /ereceipts/config\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n    \
  \  - abnormal\n      - high-value\n    audit: required\n- path: /ereceipts/config\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ereceipts/retailers\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ereceipts/retailers\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ereceipts/create_job\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ereceipts/reprocess_job\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ereceipts/status\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ereceipts/health_check\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /ereceipts/clear_history\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /product_lookup\n  method: post\n  operationId: product_lookup_product_lookup_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /process\n  method: post\n  operationId: process_process_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /monetization/upc_lookup\n  method: post\n  operationId: monetization_upc_lookup_monetization_upc_lookup_post\n  x-agentic-access:\n    action-class: acting\n \
  \   consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  operationId: read_health_health_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /purchase_validation/v14\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api_scan/v14\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n     \
  \ max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/actualplatform-com/agentic-access/actualplatform-com-agentic-access.yml
summary_line: 15 operations · 10 acting
tags:
- Company
- Receipts
- Receipt Scanning
- OCR
- Purchase Data
- Product Intelligence
- Promotions
- Loyalty
- E-Receipts
- Consumer Data
---
