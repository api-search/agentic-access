---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 4
api_specs:
- filename: carbone-render-api-openapi.yml
  format: yaml
  label: Carbone Render API
  slug: carbone-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbone/openapi/carbone-render-api-openapi.yml
- filename: carbone-status-api-openapi.yml
  format: yaml
  label: Carbone Status API
  slug: carbone-status-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbone/openapi/carbone-status-api-openapi.yml
- filename: carbone-template-api-openapi.yml
  format: yaml
  label: Carbone Template API
  slug: carbone-template-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbone/openapi/carbone-template-api-openapi.yml
- filename: carbone-document-api-openapi.yml
  format: yaml
  label: Carbone Document API
  slug: carbone-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbone/openapi/carbone-document-api-openapi.yml
- filename: carbone-convert-api-openapi.yml
  format: yaml
  label: Carbone Convert API
  slug: carbone-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/carbone/openapi/carbone-convert-api-openapi.yml
consequence_counts:
  read: 4
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Carbone Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 10
overview: 'Carbone exposes 10 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Carbone
provider_slug: carbone
slug: carbone-agentic-access
source_filename: carbone-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/carbone-convert-api-openapi.yml, openapi/carbone-document-api-openapi.yml, openapi/carbone-render-api-openapi.yml,\n  openapi/carbone-status-api-openapi.yml, openapi/carbone-template-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 10\n  by_action_class:\n    acting: 6\n    connected: 4\n  by_consequence:\n    write: 6\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /render/template\n  method: post\n  operationId: postRenderTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /render/{templateId-or-versionId}\n  method: post\n  operationId: postRenderByTemplateIdOrVersionId\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /render/{renderId}\n  method: get\n  operationId: getRenderByRenderId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /render/{templateId}\n  method: post\n  operationId: renderTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /render/template\n  method: post\n  operationId: renderInline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /render/{renderId}\n  method: get\n  operationId: downloadRender\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /status\n  method: get\n  operationId: getStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /template\n  method: post\n  operationId: uploadTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl:\
  \ 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /template/{templateId}\n  method: get\n  operationId: getTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /template/{templateId}\n  method: delete\n  operationId: deleteTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/carbone/agentic-access/carbone-agentic-access.yml
summary_line: 10 operations · 6 acting
tags:
- Document Generation
- PDF
- Templates
- Open Source
- Office
- DOCX
- XLSX
---
