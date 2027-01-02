---
acting_count: 12
action_class_counts:
  acting: 12
  connected: 12
api_specs:
- filename: unsiloed-ai-authentication-api-openapi.yml
  format: yaml
  label: Unsiloed AI Authentication API
  slug: unsiloed-ai-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-authentication-api-openapi.yml
- filename: unsiloed-ai-batch-api-openapi.yml
  format: yaml
  label: Unsiloed AI Batch API
  slug: unsiloed-ai-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-batch-api-openapi.yml
- filename: unsiloed-ai-classify-api-openapi.yml
  format: yaml
  label: Unsiloed AI Classify API
  slug: unsiloed-ai-classify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-classify-api-openapi.yml
- filename: unsiloed-ai-extract-api-openapi.yml
  format: yaml
  label: Unsiloed AI Extract API
  slug: unsiloed-ai-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-extract-api-openapi.yml
- filename: unsiloed-ai-health-api-openapi.yml
  format: yaml
  label: Unsiloed AI Health API
  slug: unsiloed-ai-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-health-api-openapi.yml
- filename: unsiloed-ai-jobs-api-openapi.yml
  format: yaml
  label: Unsiloed AI Jobs API
  slug: unsiloed-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-jobs-api-openapi.yml
- filename: unsiloed-ai-org-api-openapi.yml
  format: yaml
  label: Unsiloed AI Org API
  slug: unsiloed-ai-org-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-org-api-openapi.yml
- filename: unsiloed-ai-parse-api-openapi.yml
  format: yaml
  label: Unsiloed AI Parse API
  slug: unsiloed-ai-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-parse-api-openapi.yml
- filename: unsiloed-ai-parse-v2-presigned-upload-api-openapi.yml
  format: yaml
  label: Unsiloed AI Parse v2 (Presigned Upload) API
  slug: unsiloed-ai-parse-v2-presigned-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-parse-v2-presigned-upload-api-openapi.yml
- filename: unsiloed-ai-parse-vision-api-compatible-api-openapi.yml
  format: yaml
  label: Unsiloed AI Parse (Vision-API Compatible) API
  slug: unsiloed-ai-parse-vision-api-compatible-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-parse-vision-api-compatible-api-openapi.yml
- filename: unsiloed-ai-pdf-editor-api-openapi.yml
  format: yaml
  label: Unsiloed AI Pdf Editor API
  slug: unsiloed-ai-pdf-editor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-pdf-editor-api-openapi.yml
- filename: unsiloed-ai-splitter-api-openapi.yml
  format: yaml
  label: Unsiloed AI Splitter API
  slug: unsiloed-ai-splitter-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-splitter-api-openapi.yml
- filename: unsiloed-ai-suggest-schema-api-openapi.yml
  format: yaml
  label: Unsiloed AI Suggest Schema API
  slug: unsiloed-ai-suggest-schema-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unsiloed-ai/openapi/unsiloed-ai-suggest-schema-api-openapi.yml
consequence_counts:
  read: 12
  safety-critical: 1
  write: 11
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Unsiloed AI Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /api/v1/auth/api-keys
operation_count: 24
overview: 'Unsiloed AI exposes 24 API operations that an AI agent could call, of which 12 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read, 11 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Unsiloed AI
provider_slug: unsiloed-ai
slug: unsiloed-ai-agentic-access
source_filename: unsiloed-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/unsiloed-ai-openapi.yml, openapi/unsiloed-ai-parser-v1-openapi.yml, openapi/unsiloed-ai-parser-v2-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 24\n  by_action_class:\n    acting: 12\n    connected: 12\n  by_consequence:\n    write: 11\n    read: 12\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v2/extract\n  method: post\n  operationId: postV2Extract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /batch/cite\n\
  \  method: post\n  operationId: postBatchCite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parse\n  method: post\n  operationId: postParse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /classify\n  method: post\n  operationId: postClassify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /pdf-editor/edit/reparse\n  method: post\n  operationId: postPdfEditorEditReparse\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parse/{job_id}\n  method: get\n  operationId: getParseJobId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{job_id}\n  method: get\n  operationId: getJobsJobId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs/{job_id}/result\n  method: get\n  operationId: getJobsJobIdResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /classify/{job_id}\n  method: get\n  operationId: getClassifyJobId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /org/get_usage\n  method: get\n  operationId: getOrgGetUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /extract/{job_id}\n  method: get\n  operationId: getExtractJobId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /suggest-schema\n  method: post\n  operationId: postSuggestSchema\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n     \
  \ - high-value\n    audit: required\n- path: /suggest-schema/{job_id}\n  method: get\n  operationId: getSuggestSchemaJobId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /splitter\n  method: post\n  operationId: postSplitter\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /splitter/{job_id}\n  method: get\n  operationId: getSplitterJobId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/api-keys\n  method: get\n  operationId: list_api_keys\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/auth/api-keys\n  method: post\n  operationId: create_api_key\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/auth/api-keys\n  method: delete\n  operationId: revoke_api_key\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /health\n  method: get\n  operationId: health_check\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit:\
  \ none\n- path: /parse\n  method: post\n  operationId: create_parse_task\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parse/excel\n  method: post\n  operationId: create_parse_task_excel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /parse/{job_id}\n  method: get\n  operationId: get_parse_task\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/parse/upload\n  method: post\n  operationId: create_presigned_upload\n\
  \  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/parse/{job_id}\n  method: get\n  operationId: get_parse_task_v2\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/unsiloed-ai/agentic-access/unsiloed-ai-agentic-access.yml
summary_line: 24 operations · 12 acting · 1 human-in-the-loop
tags:
- Company
- Document Processing
- Document AI
- OCR
- PDF Parsing
- Data Extraction
- Artificial Intelligence
- RAG
- MCP
---
