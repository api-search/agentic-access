---
acting_count: 19
action_class_counts:
  acting: 19
  connected: 8
api_specs:
- filename: webcite-check-quotes-api-openapi.yml
  format: yaml
  label: Webcite Check quotes API
  slug: webcite-check-quotes-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-check-quotes-api-openapi.yml
- filename: webcite-figures-and-conflicts-api-openapi.yml
  format: yaml
  label: Webcite Figures and conflicts API
  slug: webcite-figures-and-conflicts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-figures-and-conflicts-api-openapi.yml
- filename: webcite-parse-documents-api-openapi.yml
  format: yaml
  label: Webcite Parse documents API
  slug: webcite-parse-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-parse-documents-api-openapi.yml
- filename: webcite-retained-sources-api-openapi.yml
  format: yaml
  label: Webcite Retained sources API
  slug: webcite-retained-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-retained-sources-api-openapi.yml
- filename: webcite-saved-citations-api-openapi.yml
  format: yaml
  label: Webcite Saved citations API
  slug: webcite-saved-citations-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-saved-citations-api-openapi.yml
- filename: webcite-search-sources-api-openapi.yml
  format: yaml
  label: Webcite Search sources API
  slug: webcite-search-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-search-sources-api-openapi.yml
- filename: webcite-upload-api-openapi.yml
  format: yaml
  label: Webcite Upload API
  slug: webcite-upload-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-upload-api-openapi.yml
- filename: webcite-verify-claims-api-openapi.yml
  format: yaml
  label: Webcite Verify claims API
  slug: webcite-verify-claims-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/webcite/openapi/webcite-verify-claims-api-openapi.yml
consequence_counts:
  read: 8
  write: 19
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Webcite Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 27
overview: 'Webcite exposes 27 API operations that an AI agent could call, of which 19 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 19 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Webcite
provider_slug: webcite
slug: webcite-agentic-access
source_filename: webcite-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/webcite-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 27\n  by_action_class:\n    connected: 8\n    acting: 19\n  by_consequence:\n    read: 8\n    write: 19\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/accuracy\n  method: get\n  operationId: ApiV1Controller_accuracy\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/analyze/conflicts\n  method: post\n  operationId: ApiV1Controller_analyzeConflicts\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/analyze/document\n  method: post\n  operationId: ApiV1Controller_analyzeDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ask\n  method: post\n  operationId: ApiV1Controller_ask\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/ask/{id}\n  method: get\n  operationId: ApiV1Controller_askStatus\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/citations\n  method: get\n  operationId: ApiV1Controller_listCitations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/citations/source-preview\n  method: post\n  operationId: ApiV1Controller_sourcePreview\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/citations/{id}\n  method: get\n  operationId: ApiV1Controller_getCitation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/classify\n  method: post\n  operationId: ApiV1Controller_classify\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n\
  \    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/extract\n  method: post\n  operationId: ApiV1Controller_extract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/extract/figures\n  method: post\n  operationId: ApiV1Controller_extractFigures\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/extract/pages\n  method: post\n  operationId: ApiV1Controller_extractPages\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/extract/visual-rendition\n  method: post\n  operationId: ApiV1Controller_extractVisualRendition\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/gaps\n  method: post\n  operationId: ApiV1Controller_gaps\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n\
  - path: /api/v1/sources/search\n  method: post\n  operationId: ApiV1Controller_searchSources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/upload\n  method: post\n  operationId: ApiV1Controller_uploadFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/verify\n  method: post\n  operationId: ApiV1Controller_verifyClaim\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/verify/batch\n  method:\
  \ post\n  operationId: ApiV1Controller_verifyBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/verify/feedback\n  method: post\n  operationId: ApiV1Controller_verifyFeedback\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/verify/stream\n  method: post\n  operationId: ApiV1Controller_verifyClaimStream\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n\
  \      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/sources\n  method: post\n  operationId: SourceVersionController_register\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/sources/{versionId}/representations/latest\n  method: get\n  operationId: SourceVersionController_latestRepresentation\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/sources/{versionId}/representations/text\n  method: post\n  operationId: SourceVersionController_publishTextRepresentation\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/sources/{versionId}/representations/{representationId}/prepare-ocr-rescue\n  method: post\n  operationId: OcrRescueController_prepare\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v2/sources/{versionId}/representations/{representationId}/units/{unitId}\n  method: get\n  operationId: SourceVersionController_unit\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v2/verify/numeric\n  method: post\n  operationId: NumericClaimController_assess\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/upload/url\n  method: post\n  operationId: ApiV1Controller_uploadFromUrl\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/webcite/agentic-access/webcite-agentic-access.yml
summary_line: 27 operations · 19 acting
tags:
- Artificial Intelligence
- Fact Checking
- Document Parsing
- Evidence
---
