---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 4
api_specs:
- filename: chinakit-io-me-api-openapi.yml
  format: yaml
  label: ChinaKit Me API
  slug: chinakit-io-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinakit-io/openapi/chinakit-io-me-api-openapi.yml
- filename: chinakit-io-tools-api-openapi.yml
  format: yaml
  label: ChinaKit Tools API
  slug: chinakit-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chinakit-io/openapi/chinakit-io-tools-api-openapi.yml
consequence_counts:
  physical: 1
  read: 4
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ChinaKit Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/tools/recommend_china_essential_apps_and_payment
operation_count: 9
overview: 'ChinaKit exposes 9 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read, 4 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ChinaKit
provider_slug: chinakit-io
slug: chinakit-io-agentic-access
source_filename: chinakit-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/chinakit-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 4\n    acting: 5\n  by_consequence:\n    read: 4\n    write: 4\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/me\n  method: get\n  operationId: verifyApiConnection\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/calculate_china_work_permit_points\n  method: post\n  operationId: calculate_china_work_permit_points\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n   \
  \   max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/check_china_customs_medication_legality\n  method: post\n  operationId: check_china_customs_medication_legality\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/calculate_china_expat_iit_and_bonus\n  method: post\n  operationId: calculate_china_expat_iit_and_bonus\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/validate_china_transit_and_visa_free_entry\n  method: post\n  operationId: validate_china_transit_and_visa_free_entry\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/tools/query_china_document_apostille_steps\n  method: post\n  operationId: query_china_document_apostille_steps\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/recommend_china_essential_apps_and_payment\n  method: post\n  operationId: recommend_china_essential_apps_and_payment\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/tools/lookup_china_destination_foreigner_guide\n  method: post\n  operationId: lookup_china_destination_foreigner_guide\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/tools/calculate_caac_powerbank_and_alipay_split\n  method: post\n  operationId: calculate_caac_powerbank_and_alipay_split\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/chinakit-io/agentic-access/chinakit-io-agentic-access.yml
summary_line: 9 operations · 5 acting
tags:
- Company
- Travel
- Visa
- Immigration
- Compliance
- Tax
- Payments
- China
- MCP
---
