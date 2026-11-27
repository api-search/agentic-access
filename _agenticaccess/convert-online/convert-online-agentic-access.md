---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 5
api_specs:
- filename: convert-online-catalogue-api-openapi.yml
  format: yaml
  label: Convert.Online Catalogue API
  slug: convert-online-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convert-online/openapi/convert-online-catalogue-api-openapi.yml
- filename: convert-online-downloads-api-openapi.yml
  format: yaml
  label: Convert.Online Downloads API
  slug: convert-online-downloads-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convert-online/openapi/convert-online-downloads-api-openapi.yml
- filename: convert-online-imports-api-openapi.yml
  format: yaml
  label: Convert.Online Imports API
  slug: convert-online-imports-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convert-online/openapi/convert-online-imports-api-openapi.yml
- filename: convert-online-jobs-api-openapi.yml
  format: yaml
  label: Convert.Online Jobs API
  slug: convert-online-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/convert-online/openapi/convert-online-jobs-api-openapi.yml
consequence_counts:
  physical: 1
  read: 5
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Convert.Online Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: PUT
  path: /v1/imports/{importId}/content
operation_count: 9
overview: 'Convert.Online exposes 9 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 3 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Convert.Online
provider_slug: convert-online
slug: convert-online-agentic-access
source_filename: convert-online-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-04'\nmethod: generated\nsource: openapi/convert-online-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 5\n    acting: 4\n  by_consequence:\n    read: 5\n    write: 3\n    physical: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/formats\n  method: get\n  operationId: listFormats\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/options\n  method: get\n  operationId: listOptions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/process/jobs\n  method:\
  \ post\n  operationId: createJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/process/jobs/{jobId}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/process/jobs/{jobId}/complete-upload\n  method: post\n  operationId: completeUpload\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/process/jobs/{jobId}/events\n  method: get\n  operationId: streamJobEvents\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/imports\n  method: post\n  operationId: createImport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/imports/{importId}/content\n  method: put\n  operationId: uploadImportContent\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/download/{token}\n  method: get\n  operationId: downloadResult\n  x-agentic-access:\n    action-class:\
  \ connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/convert-online/agentic-access/convert-online-agentic-access.yml
summary_line: 9 operations · 4 acting
tags:
- Company
- File Conversion
- Document Conversion
- Image Conversion
- Video Conversion
- Audio Conversion
- OCR
- MCP
---
