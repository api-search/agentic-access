---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 9
api_specs:
- filename: kovapdf-com-account-api-openapi.yml
  format: yaml
  label: KovaPDF Account API
  slug: kovapdf-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kovapdf-com/openapi/kovapdf-com-account-api-openapi.yml
- filename: kovapdf-com-files-and-jobs-api-openapi.yml
  format: yaml
  label: KovaPDF Files and jobs API
  slug: kovapdf-com-files-and-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kovapdf-com/openapi/kovapdf-com-files-and-jobs-api-openapi.yml
- filename: kovapdf-com-signature-requests-api-openapi.yml
  format: yaml
  label: KovaPDF Signature requests API
  slug: kovapdf-com-signature-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kovapdf-com/openapi/kovapdf-com-signature-requests-api-openapi.yml
- filename: kovapdf-com-signatures-api-openapi.yml
  format: yaml
  label: KovaPDF Signatures API
  slug: kovapdf-com-signatures-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/kovapdf-com/openapi/kovapdf-com-signatures-api-openapi.yml
consequence_counts:
  physical: 1
  read: 9
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: KovaPDF Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /sign-requests
operation_count: 16
overview: 'KovaPDF exposes 16 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 9 read, 6 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: KovaPDF
provider_slug: kovapdf-com
slug: kovapdf-com-agentic-access
source_filename: kovapdf-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/kovapdf-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 9\n    acting: 7\n  by_consequence:\n    read: 9\n    physical: 1\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /me\n  method: get\n  operationId: getMe\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sign-requests\n  method: post\n  operationId: createSignRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    scope:\n    - sign-requests:write\n    audience: null\n    token:\n      max-ttl:\
  \ 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sign-requests\n  method: get\n  operationId: listSignRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sign-requests:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sign-requests/{id}\n  method: get\n  operationId: getSignRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sign-requests:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /sign-requests/{id}/remind\n  method: post\n  operationId: remindSigners\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sign-requests:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sign-requests/{id}/cancel\n  method: post\n  operationId: cancelSignRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - sign-requests:write\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /sign-requests/{id}/document\n  method: get\n  operationId: getSignRequestDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - sign-requests:read\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /verify\n  method: post\n  operationId: verifyPdf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - verify\n    audience: null\n    token:\n      max-ttl: 900\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /digital-sign\n  method: post\n  operationId: digitalSign\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - digital-sign\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files\n  method: post\n  operationId: uploadFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - tools\n    - tools:run\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /files/{id}\n  method: get\n  operationId: getFile\n  x-agentic-access:\n    action-class: connected\n   \
  \ consequence: read\n    subject: optional\n    scope:\n    - tools\n    - tools:run\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /jobs\n  method: post\n  operationId: createJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    scope:\n    - tools\n    - tools:run\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /jobs/{id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    scope:\n    - tools\n    - tools:run\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools\n  method: get\n  operationId: listTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /downloads/{token}\n  method: get\n\
  \  operationId: downloadResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /openapi.json\n  method: get\n  operationId: getOpenApi\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/kovapdf-com/agentic-access/kovapdf-com-agentic-access.yml
summary_line: 16 operations · 7 acting
tags:
- Company
- PDF
- Tools
- Signature
- Documents
---
