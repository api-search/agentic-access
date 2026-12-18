---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 1
api_specs:
- filename: embercopilot-ai-eligibility-api-openapi.yml
  format: yaml
  label: Ember Eligibility API
  slug: eligibility-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embercopilot-ai/openapi/embercopilot-ai-eligibility-api-openapi.yml
- filename: embercopilot-ai-charge-capture-api-openapi.yml
  format: yaml
  label: Ember AI Charge Capture API
  slug: embercopilot-ai-charge-capture-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embercopilot-ai/openapi/embercopilot-ai-charge-capture-api-openapi.yml
- filename: embercopilot-ai-coding-audit-api-openapi.yml
  format: yaml
  label: Ember AI Coding Audit API
  slug: embercopilot-ai-coding-audit-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embercopilot-ai/openapi/embercopilot-ai-coding-audit-api-openapi.yml
- filename: embercopilot-ai-e-m-coding-api-openapi.yml
  format: yaml
  label: Ember AI E/M Coding API
  slug: embercopilot-ai-e-m-coding-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embercopilot-ai/openapi/embercopilot-ai-e-m-coding-api-openapi.yml
- filename: embercopilot-ai-edi-api-openapi.yml
  format: yaml
  label: Ember AI Edi API
  slug: embercopilot-ai-edi-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embercopilot-ai/openapi/embercopilot-ai-edi-api-openapi.yml
- filename: embercopilot-ai-medicare-discovery-api-openapi.yml
  format: yaml
  label: Ember AI Medicare Discovery API
  slug: embercopilot-ai-medicare-discovery-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embercopilot-ai/openapi/embercopilot-ai-medicare-discovery-api-openapi.yml
- filename: embercopilot-ai-payers-api-openapi.yml
  format: yaml
  label: Ember AI Payers API
  slug: embercopilot-ai-payers-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/embercopilot-ai/openapi/embercopilot-ai-payers-api-openapi.yml
consequence_counts:
  physical: 2
  read: 1
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Ember AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /coding/audit
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /coding/charges
operation_count: 7
overview: 'Ember AI exposes 7 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 1 read, 4 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Ember AI
provider_slug: embercopilot-ai
slug: embercopilot-ai-agentic-access
source_filename: embercopilot-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-15'\nmethod: generated\nsource: openapi/embercopilot-ai-edi-file-ingestion-api-openapi.yml, openapi/embercopilot-ai-eligibility-api-openapi.yml,\n  openapi/embercopilot-ai-medical-coding-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 6\n    connected: 1\n  by_consequence:\n    write: 4\n    read: 1\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /edi/files\n  method: post\n  operationId: submitEdiFiles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /eligibility\n  method: post\n  operationId: checkEligibility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /medicare-discovery\n  method: post\n  operationId: checkMedicareEligibility\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /payers\n  method: get\n  operationId: listPayers\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /coding/audit\n  method: post\n  operationId: auditCharges\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /coding/charges\n  method: post\n  operationId: evaluateCharges\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /coding/em\n  method: post\n  operationId: evaluateEM\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/embercopilot-ai/agentic-access/embercopilot-ai-agentic-access.yml
summary_line: 7 operations · 6 acting
tags:
- Company
- Healthcare
- Revenue Cycle Management
- Medical Coding
- Artificial Intelligence
- Insurance Eligibility
- EDI
- Prior Authorization
---
