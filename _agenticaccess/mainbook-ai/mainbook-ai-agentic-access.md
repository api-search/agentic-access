---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 6
api_specs:
- filename: mainbook-ai-developer-api-openapi.yml
  format: yaml
  label: MainBook Developer API
  slug: mainbook-ai-developer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mainbook-ai/openapi/mainbook-ai-developer-api-openapi.yml
- filename: mainbook-ai-device-authorization-api-openapi.yml
  format: yaml
  label: MainBook Device Authorization API
  slug: mainbook-ai-device-authorization-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/mainbook-ai/openapi/mainbook-ai-device-authorization-api-openapi.yml
consequence_counts:
  read: 6
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: MainBook Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'MainBook exposes 11 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 5 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: MainBook
provider_slug: mainbook-ai
slug: mainbook-ai-agentic-access
source_filename: mainbook-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-17'\nmethod: generated\nsource: openapi/mainbook-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 6\n    acting: 5\n  by_consequence:\n    read: 6\n    write: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/developer/balance\n  method: get\n  operationId: developer_balance_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/developer/jobs\n  method: get\n  operationId: developer_jobs_list\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n-\
  \ path: /api/v1/developer/jobs\n  method: post\n  operationId: developer_jobs_create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/jobs/{job_id}\n  method: get\n  operationId: developer_job_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/developer/jobs/{job_id}\n  method: delete\n  operationId: developer_job_delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/jobs/{job_id}/result\n\
  \  method: get\n  operationId: developer_job_result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/developer/jobs/{job_id}/result-ticket\n  method: post\n  operationId: developer_result_ticket_issue\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/jobs/{job_id}/start\n  method: post\n  operationId: developer_job_start\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/key\n\
  \  method: get\n  operationId: developer_key_retrieve\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/developer/key\n  method: delete\n  operationId: developer_key_destroy\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/developer/results/{ticket}\n  method: get\n  operationId: developer_result_ticket_redeem\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/mainbook-ai/agentic-access/mainbook-ai-agentic-access.yml
summary_line: 11 operations · 5 acting
tags:
- Bank Statement Conversion
- PDF to Excel
- Data Extraction
- Financial Data Processing
---
