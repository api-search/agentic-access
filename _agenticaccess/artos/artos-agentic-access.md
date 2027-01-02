---
acting_count: 14
action_class_counts:
  acting: 14
  connected: 12
api_specs:
- filename: artos-document-details-api-openapi.yml
  format: yaml
  label: Artos Document Details API
  slug: artos-document-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artos/openapi/artos-document-details-api-openapi.yml
- filename: artos-document-sets-api-openapi.yml
  format: yaml
  label: Artos Document Sets API
  slug: artos-document-sets-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artos/openapi/artos-document-sets-api-openapi.yml
- filename: artos-documents-api-openapi.yml
  format: yaml
  label: Artos Documents API
  slug: artos-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artos/openapi/artos-documents-api-openapi.yml
- filename: artos-files-api-openapi.yml
  format: yaml
  label: Artos Files API
  slug: artos-files-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artos/openapi/artos-files-api-openapi.yml
- filename: artos-outlines-api-openapi.yml
  format: yaml
  label: Artos Outlines API
  slug: artos-outlines-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artos/openapi/artos-outlines-api-openapi.yml
- filename: artos-templates-api-openapi.yml
  format: yaml
  label: Artos Templates API
  slug: artos-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/artos/openapi/artos-templates-api-openapi.yml
consequence_counts:
  read: 12
  write: 14
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Artos Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 26
overview: 'Artos exposes 26 API operations that an AI agent could call, of which 14 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 12 read and 14 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Artos
provider_slug: artos
slug: artos-agentic-access
source_filename: artos-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-09'\nmethod: generated\nsource: openapi/artos-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 26\n  by_action_class:\n    acting: 14\n    connected: 12\n  by_consequence:\n    write: 14\n    read: 12\n  human_in_the_loop_required: 0\noperations:\n- path: /document-file-session\n  method: post\n  operationId: createDocumentFileSession\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /source-file\n  method: post\n  operationId: streamSourceFile\n  x-agentic-access:\n    action-class:\
  \ acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /generate-onlyoffice-config\n  method: post\n  operationId: generateOnlyOfficeConfig\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /open-document\n  method: get\n  operationId: openDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/files/{container}\n  method: get\n  operationId: listFiles\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n  \
  \  token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/files/upload\n  method: post\n  operationId: uploadFile\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/documents/\n  method: get\n  operationId: listDocuments\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/documents/generate\n  method: post\n  operationId: generateDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/documents/status/{document_id}\n\
  \  method: get\n  operationId: getDocumentStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/documents/{document_id}\n  method: get\n  operationId: getDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/document-sets/\n  method: get\n  operationId: listDocumentSets\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/document-sets/\n  method: post\n  operationId: createDocumentSet\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit:\
  \ required\n- path: /api/v1/document-sets/{document_set_id}\n  method: get\n  operationId: getDocumentSet\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/\n  method: get\n  operationId: listTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/\n  method: post\n  operationId: createTemplate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{template_id}\n  method: get\n  operationId: getTemplate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n\
  \    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/templates/{template_id}/sections\n  method: post\n  operationId: addTemplateSection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{template_id}/sections/{section_id}\n  method: delete\n  operationId: deleteTemplateSection\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{template_id}/sections/{section_id}/rename\n  method: put\n  operationId: renameTemplateSection\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{template_id}/sections/reorder\n  method: put\n  operationId: reorderTemplateSections\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/templates/{template_id}/rules/{rule_id}/styles\n  method: put\n  operationId: updateRuleStyles\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path:\
  \ /api/v1/mrt-outlines/{outline_id}\n  method: get\n  operationId: getOutline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/mrt-outlines/{outline_id}\n  method: put\n  operationId: updateOutline\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/document-mrt/{mrt_id}\n  method: put\n  operationId: updateDocumentDetails\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/document-mrt/by-document/{document_id}\n\
  \  method: get\n  operationId: getDocumentDetailsByDocumentId\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /get-sections-for-document\n  method: post\n  operationId: getSectionsForDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/artos/agentic-access/artos-agentic-access.yml
summary_line: 26 operations · 14 acting
tags:
- Company
- Life Sciences
- Regulatory Writing
- Medical Writing
- Document Generation
- Artificial Intelligence
- Templates
---
