---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 4
api_specs:
- filename: medbillanalyzer-com-capabilities-api-openapi.yml
  format: yaml
  label: MedBill Analyzer Capabilities API
  slug: medbillanalyzer-com-capabilities-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medbillanalyzer-com/openapi/medbillanalyzer-com-capabilities-api-openapi.yml
- filename: medbillanalyzer-com-cases-api-openapi.yml
  format: yaml
  label: MedBill Analyzer Cases API
  slug: medbillanalyzer-com-cases-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medbillanalyzer-com/openapi/medbillanalyzer-com-cases-api-openapi.yml
- filename: medbillanalyzer-com-uploads-api-openapi.yml
  format: yaml
  label: MedBill Analyzer Uploads API
  slug: medbillanalyzer-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/medbillanalyzer-com/openapi/medbillanalyzer-com-uploads-api-openapi.yml
consequence_counts:
  read: 4
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MedBill Analyzer Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'MedBill Analyzer exposes 10 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MedBill Analyzer
provider_slug: medbillanalyzer-com
slug: medbillanalyzer-com-agentic-access
source_filename: medbillanalyzer-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-18'\nmethod: generated\nsource: openapi/medbillanalyzer-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 6\n    connected: 4\n  by_consequence:\n    write: 6\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/cases\n  method: post\n  operationId: check_medical_bill\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cases/{case_id}\n  method: get\n  operationId: get_case\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/cases/{case_id}\n  method: delete\n  operationId: delete_case\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cases/{case_id}/unlock\n  method: post\n  operationId: unlock_case\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cases/{case_id}/outputs\n  method: post\n  operationId: get_case_outputs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/cases/{case_id}/outcome\n  method: post\n  operationId: report_outcome\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/cases/{case_id}/export\n  method: get\n  operationId: export_case\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/uploads\n  method: post\n  operationId: create_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/uploads/{upload_id}\n\
  \  method: put\n  operationId: put_upload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/capabilities\n  method: get\n  operationId: get_capabilities\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/medbillanalyzer-com/agentic-access/medbillanalyzer-com-agentic-access.yml
summary_line: 10 operations · 6 acting
tags:
- Medical Billing
- Healthcare
- Fintech
- Transparency
- Consumer
---
