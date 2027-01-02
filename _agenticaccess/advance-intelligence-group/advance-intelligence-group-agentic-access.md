---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 2
api_specs:
- filename: advance-intelligence-group-authentication-api-openapi.yml
  format: yaml
  label: Advance Intelligence Group Authentication API
  slug: advance-intelligence-group-authentication-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advance-intelligence-group/openapi/advance-intelligence-group-authentication-api-openapi.yml
- filename: advance-intelligence-group-document-verification-api-openapi.yml
  format: yaml
  label: Advance Intelligence Group Document Verification API
  slug: advance-intelligence-group-document-verification-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advance-intelligence-group/openapi/advance-intelligence-group-document-verification-api-openapi.yml
- filename: advance-intelligence-group-face-recognition-api-openapi.yml
  format: yaml
  label: Advance Intelligence Group Face Recognition API
  slug: advance-intelligence-group-face-recognition-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advance-intelligence-group/openapi/advance-intelligence-group-face-recognition-api-openapi.yml
- filename: advance-intelligence-group-ocr-api-openapi.yml
  format: yaml
  label: Advance Intelligence Group OCR API
  slug: advance-intelligence-group-ocr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/advance-intelligence-group/openapi/advance-intelligence-group-ocr-api-openapi.yml
consequence_counts:
  read: 2
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Advance Intelligence Group Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 5
overview: 'Advance Intelligence Group exposes 5 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Advance Intelligence Group
provider_slug: advance-intelligence-group
slug: advance-intelligence-group-agentic-access
source_filename: advance-intelligence-group-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: generated\nsource: openapi/advance-intelligence-group-authentication-api-openapi.yml, openapi/advance-intelligence-group-document-verification-api-openapi.yml,\n  openapi/advance-intelligence-group-face-recognition-api-openapi.yml, openapi/advance-intelligence-group-ocr-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 3\n    connected: 2\n  by_consequence:\n    write: 3\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /openapi/auth/ticket/v1/generate-token\n  method: post\n  operationId: generateToken\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /intl/openapi/face-identity/document-verification/v1/auth-license\n  method: post\n  operationId: getDocumentVerificationAuthLicense\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /intl/openapi/face-identity/document-verification/v1/query\n  method: post\n  operationId: queryDocumentVerification\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi/face-recognition/v4/check\n  method: post\n  operationId: faceComparison\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /openapi/face-recognition/v3/ocr-ktp-check\n  method: post\n  operationId: ocrKtpCheck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/advance-intelligence-group/agentic-access/advance-intelligence-group-agentic-access.yml
summary_line: 5 operations · 3 acting
tags:
- Company
- Fintech
- Identity Verification
- KYC
- AML
- Face Recognition
- OCR
- Artificial Intelligence
- Risk Management
- Singapore
---
