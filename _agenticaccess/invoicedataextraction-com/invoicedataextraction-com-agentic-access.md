---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 6
api_specs:
- filename: invoicedataextraction-com-credits-api-openapi.yml
  format: yaml
  label: Invoice Data Extraction Credits API
  slug: invoicedataextraction-com-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicedataextraction-com/openapi/invoicedataextraction-com-credits-api-openapi.yml
- filename: invoicedataextraction-com-extractions-api-openapi.yml
  format: yaml
  label: Invoice Data Extraction Extractions API
  slug: invoicedataextraction-com-extractions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicedataextraction-com/openapi/invoicedataextraction-com-extractions-api-openapi.yml
- filename: invoicedataextraction-com-uploads-api-openapi.yml
  format: yaml
  label: Invoice Data Extraction Uploads API
  slug: invoicedataextraction-com-uploads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invoicedataextraction-com/openapi/invoicedataextraction-com-uploads-api-openapi.yml
consequence_counts:
  read: 6
  safety-critical: 1
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Invoice Data Extraction Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /extractions/{extraction_id}/answers
operation_count: 14
overview: 'Invoice Data Extraction exposes 14 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 7 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Invoice Data Extraction
provider_slug: invoicedataextraction-com
slug: invoicedataextraction-com-agentic-access
source_filename: invoicedataextraction-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/invoicedataextraction-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    acting: 8\n    connected: 6\n  by_consequence:\n    write: 7\n    read: 6\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /uploads/sessions\n  method: post\n  operationId: createUploadSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads/sessions/{upload_session_id}/parts\n  method: post\n  operationId:\
  \ getUploadPartUrls\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads/sessions/{upload_session_id}/complete\n  method: post\n  operationId: completeFileUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /uploads/import\n  method: post\n  operationId: importAttachedFiles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n    \
  \  - high-value\n    audit: required\n- path: /extractions\n  method: post\n  operationId: submitExtraction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extractions\n  method: get\n  operationId: listExtractions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extractions/{extraction_id}\n  method: get\n  operationId: getExtraction\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extractions/{extraction_id}\n  method: delete\n  operationId: deleteExtraction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extractions/{extraction_id}/results\n  method: get\n  operationId: getExtractionResults\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extractions/{extraction_id}/details\n  method: get\n  operationId: getExtractionDetails\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extractions/{extraction_id}/output\n  method: get\n  operationId: getOutputDownloadUrl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extractions/{extraction_id}/cancel\n  method: post\n  operationId:\
  \ cancelExtraction\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /extractions/{extraction_id}/answers\n  method: post\n  operationId: answerExtractionQuestions\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /credits/balance\n  method: get\n  operationId: getCreditsBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/invoicedataextraction-com/agentic-access/invoicedataextraction-com-agentic-access.yml
summary_line: 14 operations · 8 acting · 1 human-in-the-loop
tags:
- Finance
- Artificial Intelligence
- Data Extraction
- Invoicing
- Automation
---
