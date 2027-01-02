---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 4
api_specs:
- filename: prosights-enterprise-api-api-openapi.yml
  format: yaml
  label: ProSights Enterprise API
  slug: prosights-enterprise-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/prosights/openapi/prosights-enterprise-api-api-openapi.yml
consequence_counts:
  read: 4
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ProSights Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'ProSights exposes 10 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ProSights
provider_slug: prosights
slug: prosights-agentic-access
source_filename: prosights-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/prosights-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 6\n    connected: 4\n  by_consequence:\n    write: 6\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /enterprise-api/validate-token\n  method: post\n  operationId: validate_token_endpoint_enterprise_api_validate_token_post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /enterprise-api/recreate/\n  method: post\n  operationId:\
  \ enterprise_create_recreate_enterprise_api_recreate__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /enterprise-api/recreate/status/\n  method: get\n  operationId: enterprise_fetch_recreate_status_enterprise_api_recreate_status__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enterprise-api/recreate/{recreate_id}/to_json\n  method: get\n  operationId: enterprise_recreate_to_json_enterprise_api_recreate__recreate_id__to_json_get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enterprise-api/formats/\n  method: get\n  operationId:\
  \ enterprise_get_formats_enterprise_api_formats__get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /enterprise-api/unprotect-pdf/\n  method: post\n  operationId: enterprise_unprotect_pdf_enterprise_api_unprotect_pdf__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /enterprise-api/recreate/hide/\n  method: post\n  operationId: enterprise_hide_recreate_enterprise_api_recreate_hide__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n  \
  \  audit: required\n- path: /enterprise-api/templates/1d/process_pdf/\n  method: post\n  operationId: enterprise_templates_1d_process_pdf_enterprise_api_templates_1d_process_pdf__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /enterprise-api/templates/1d/process_xlsx/\n  method: post\n  operationId: enterprise_templates_1d_process_xlsx_enterprise_api_templates_1d_process_xlsx__post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /enterprise-api/templates/1d/jobs/status/\n  method: get\n  operationId: enterprise_templates_1d_get_job_status_enterprise_api_templates_1d_jobs_status__get\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/prosights/agentic-access/prosights-agentic-access.yml
summary_line: 10 operations · 6 acting
tags:
- Company
- Data Extraction
- Document AI
- Financial Data
- PDF
- OCR
- Private Equity
- Artificial Intelligence
---
