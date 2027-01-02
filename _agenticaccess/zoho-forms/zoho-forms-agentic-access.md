---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 9
api_specs:
- filename: zoho-forms-forms-api-openapi.yml
  format: yaml
  label: Zoho Forms Forms API
  slug: zoho-forms-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-forms/openapi/zoho-forms-forms-api-openapi.yml
- filename: zoho-forms-records-api-openapi.yml
  format: yaml
  label: Zoho Forms Records API
  slug: zoho-forms-records-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-forms/openapi/zoho-forms-records-api-openapi.yml
- filename: zoho-forms-reports-api-openapi.yml
  format: yaml
  label: Zoho Forms Reports API
  slug: zoho-forms-reports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-forms/openapi/zoho-forms-reports-api-openapi.yml
- filename: zoho-forms-files-api-openapi.yml
  format: yaml
  label: Zoho Forms Files API
  slug: zoho-forms-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/zoho-forms/openapi/zoho-forms-files-api-openapi.yml
consequence_counts:
  read: 9
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Zoho Forms Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Zoho Forms exposes 11 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Zoho Forms
provider_slug: zoho-forms
slug: zoho-forms-agentic-access
source_filename: zoho-forms-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/zoho-forms-files-api-openapi.yml, openapi/zoho-forms-forms-api-openapi.yml,\n  openapi/zoho-forms-records-api-openapi.yml, openapi/zoho-forms-reports-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    acting: 2\n    connected: 9\n  by_consequence:\n    write: 2\n    read: 9\n  human_in_the_loop_required: 0\noperations:\n- path: /supload\n  method: post\n  operationId: Upload_File_Attachment\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ZohoFiles.files.WRITE\n    - ZohoForms.api.files.CREATE\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /download/{formId}\n  method: get\n  operationId: Download_File_Attachment\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ZohoFiles.files.READ\n    - ZohoForms.api.files.READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /forms\n  method: get\n  operationId: List_Forms\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ZohoForms.api.forms.READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /forms/{formId}\n  method: get\n  operationId: Get_Form_Metadata\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ZohoForms.api.forms.READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /forms/{formId}/records\n  method: get\n  operationId: List_Form_Records\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ZohoForms.api.records.READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /forms/{formId}/records\n  method: post\n  operationId: Submit_Form_Record\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - ZohoForms.api.records.CREATE\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /forms/{formId}/records/{recordId}\n  method: get\n  operationId: Get_Form_Record\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ZohoForms.api.records.READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /forms/{formId}/records/search\n  method: post\n  operationId: Search_Form_Records\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    scope:\n    - ZohoForms.api.records.READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /forms/{formId}/reports\n  method: get\n  operationId: List_Form_Reports\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ZohoForms.api.forms.READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /forms/{formId}/reports/{reportId}/records\n  method: get\n  operationId: List_Report_Records\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ZohoForms.api.records.READ\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /forms/{formId}/reports/{reportId}/records/search\n  method: post\n  operationId: Search_Report_Records\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - ZohoForms.api.records.READ\n    token:\n      max-ttl: 3600\n \
  \   audit: none\n"
source_yaml_url: https://artifacts.apis.io/zoho-forms/agentic-access/zoho-forms-agentic-access.yml
summary_line: 11 operations · 2 acting
tags:
- Forms
- Form Builder
- Surveys
- Data Collection
- Workflow Automation
- No-Code
- Zoho
---
