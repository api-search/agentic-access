---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 2
api_specs:
- filename: safetydatasheetapi-v1-api-openapi.yml
  format: yaml
  label: SafetyDataSheetAPI v1 API
  slug: safetydatasheetapi-v1-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetydatasheetapi/openapi/safetydatasheetapi-v1-api-openapi.yml
- filename: safetydatasheetapi-account-api-openapi.yml
  format: yaml
  label: SafetyDataSheetAPI Account API
  slug: safetydatasheetapi-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetydatasheetapi/openapi/safetydatasheetapi-account-api-openapi.yml
- filename: safetydatasheetapi-bulk-api-openapi.yml
  format: yaml
  label: SafetyDataSheetAPI Bulk API
  slug: safetydatasheetapi-bulk-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetydatasheetapi/openapi/safetydatasheetapi-bulk-api-openapi.yml
- filename: safetydatasheetapi-extraction-api-openapi.yml
  format: yaml
  label: SafetyDataSheetAPI Extraction API
  slug: safetydatasheetapi-extraction-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetydatasheetapi/openapi/safetydatasheetapi-extraction-api-openapi.yml
- filename: safetydatasheetapi-website-api-openapi.yml
  format: yaml
  label: SafetyDataSheetAPI Website API
  slug: safetydatasheetapi-website-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/safetydatasheetapi/openapi/safetydatasheetapi-website-api-openapi.yml
consequence_counts:
  read: 2
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: SafetyDataSheetAPI Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'SafetyDataSheetAPI exposes 6 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: SafetyDataSheetAPI
provider_slug: safetydatasheetapi
slug: safetydatasheetapi-agentic-access
source_filename: safetydatasheetapi-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-10-25'\nmethod: generated\nsource: openapi/safetydatasheetapi-openapi.yaml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 4\n    connected: 2\n  by_consequence:\n    write: 4\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /extract-sds\n  method: post\n  operationId: extractSds\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extract-sds/bulk\n  method: post\n  operationId: extractSdsBulk\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extract-sds/bulk/{jobId}\n  method: get\n  operationId: getBulkJobStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/account\n  method: get\n  operationId: getAccount\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/sample-upload\n  method: post\n  operationId: sampleUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /api/contact\n  method: post\n  operationId: contactSubmission\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/safetydatasheetapi/agentic-access/safetydatasheetapi-agentic-access.yml
summary_line: 6 operations · 4 acting
tags:
- Safety Data Sheets
- msds
- Ghs Classification
- Chemical Compliance
- EHS
- Regulatory Compliance
- Document Extraction
- OCR
- Pdf to Json
- Data Normalization
- ERP Integration
- PLM
- Supply Chain
- Chemicals
---
