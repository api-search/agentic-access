---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 11
api_specs:
- filename: flexfiles-io-auth-check-api-openapi.yml
  format: yaml
  label: FlexFiles Auth Check API
  slug: flexfiles-io-auth-check-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexfiles-io/openapi/flexfiles-io-auth-check-api-openapi.yml
- filename: flexfiles-io-contacts-api-openapi.yml
  format: yaml
  label: FlexFiles Contacts API
  slug: flexfiles-io-contacts-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexfiles-io/openapi/flexfiles-io-contacts-api-openapi.yml
- filename: flexfiles-io-conversions-api-openapi.yml
  format: yaml
  label: FlexFiles Conversions API
  slug: flexfiles-io-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexfiles-io/openapi/flexfiles-io-conversions-api-openapi.yml
- filename: flexfiles-io-document-requests-api-openapi.yml
  format: yaml
  label: FlexFiles Document requests API
  slug: flexfiles-io-document-requests-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexfiles-io/openapi/flexfiles-io-document-requests-api-openapi.yml
- filename: flexfiles-io-tools-api-openapi.yml
  format: yaml
  label: FlexFiles Tools API
  slug: flexfiles-io-tools-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/flexfiles-io/openapi/flexfiles-io-tools-api-openapi.yml
consequence_counts:
  physical: 1
  read: 11
  safety-critical: 1
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: FlexFiles Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: POST
  path: /document-requests/{requestId}/cancel
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /document-requests
operation_count: 16
overview: 'FlexFiles exposes 16 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 11 read, 3 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: FlexFiles
provider_slug: flexfiles-io
slug: flexfiles-io-agentic-access
source_filename: flexfiles-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-21'\nmethod: generated\nsource: openapi/flexfiles-io-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 16\n  by_action_class:\n    connected: 11\n    acting: 5\n  by_consequence:\n    read: 11\n    write: 3\n    physical: 1\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /auth-check\n  method: get\n  operationId: authCheck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /contacts\n  method: get\n  operationId: listContacts\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path:\
  \ /contacts\n  method: post\n  operationId: createContact\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversions\n  method: get\n  operationId: listConversions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversions\n  method: post\n  operationId: createConversion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /conversions/{conversionId}\n  method: get\n  operationId: getConversion\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /conversions/{conversionId}/result\n  method: get\n  operationId: getConversionResult\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /document-request-events\n  method: get\n  operationId: listDocumentRequestEvents\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /document-request-templates\n  method: get\n  operationId: listDocumentRequestTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /document-requests\n  method: get\n  operationId: listDocumentRequests\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /document-requests\n  method: post\n  operationId: createDocumentRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /document-requests/{requestId}\n  method: get\n  operationId: getDocumentRequest\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /document-requests/{requestId}/cancel\n  method: post\n  operationId: cancelDocumentRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n\
  \      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n- path: /document-requests/{requestId}/remind\n  method: post\n  operationId: remindDocumentRequest\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /folders\n  method: get\n  operationId: listFolders\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /tools\n  method: get\n  operationId: listTools\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/flexfiles-io/agentic-access/flexfiles-io-agentic-access.yml
summary_line: 16 operations · 5 acting · 1 human-in-the-loop
tags:
- Document Conversion
- AI Document Assistant
- E-Signature
---
