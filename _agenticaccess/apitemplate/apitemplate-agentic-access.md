---
acting_count: 7
action_class_counts:
  acting: 7
  connected: 5
api_specs:
- filename: apitemplate-create-api-openapi.yml
  format: yaml
  label: APITemplate.io Create API
  slug: apitemplate-create-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-create-api-openapi.yml
- filename: apitemplate-create-image-api-openapi.yml
  format: yaml
  label: APITemplate.io Create Image API
  slug: apitemplate-create-image-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-create-image-api-openapi.yml
- filename: apitemplate-create-pdf-api-openapi.yml
  format: yaml
  label: APITemplate.io Create Pdf API
  slug: apitemplate-create-pdf-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-create-pdf-api-openapi.yml
- filename: apitemplate-create-pdf-from-html-api-openapi.yml
  format: yaml
  label: APITemplate.io Create Pdf From Html API
  slug: apitemplate-create-pdf-from-html-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-create-pdf-from-html-api-openapi.yml
- filename: apitemplate-create-pdf-from-url-api-openapi.yml
  format: yaml
  label: APITemplate.io Create Pdf From Url API
  slug: apitemplate-create-pdf-from-url-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-create-pdf-from-url-api-openapi.yml
- filename: apitemplate-create-template-id-template-id-api-openapi.yml
  format: yaml
  label: APITemplate.io Create Template Id Template Id API
  slug: apitemplate-create-template-id-template-id-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-create-template-id-template-id-api-openapi.yml
- filename: apitemplate-create-template-id-template-id-export-type-export-type-output-html-either-0-or-1-filename-filename-api-openapi.yml
  format: yaml
  label: APITemplate.io Create Template Id Template Id Export Type Export Type Output Html Either 0 Or 1 Filename Filename API
  slug: apitemplate-create-template-id-template-id-export-type-export-type-output-html-either-0-or-1-filename-filename-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-create-template-id-template-id-export-type-export-type-output-html-either-0-or-1-filename-filename-api-openapi.yml
- filename: apitemplate-create-template-id-template-id-webhook-1-webhook-url-call-back-url-output-html-either-0-or-1-filename-filename-api-openapi.yml
  format: yaml
  label: APITemplate.io Create Template Id Template Id Webhook 1 Webhook Url Call Back Url Output Html Either 0 Or 1 Filename Filename API
  slug: apitemplate-create-template-id-template-id-webhook-1-webhook-url-call-back-url-output-html-either-0-or-1-filename-filename-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-create-template-id-template-id-webhook-1-webhook-url-call-back-url-output-html-either-0-or-1-filename-filename-api-openapi.yml
- filename: apitemplate-delete-object-api-openapi.yml
  format: yaml
  label: APITemplate.io Delete Object API
  slug: apitemplate-delete-object-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-delete-object-api-openapi.yml
- filename: apitemplate-list-objects-api-openapi.yml
  format: yaml
  label: APITemplate.io List Objects API
  slug: apitemplate-list-objects-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-list-objects-api-openapi.yml
- filename: apitemplate-list-templates-api-openapi.yml
  format: yaml
  label: APITemplate.io List Templates API
  slug: apitemplate-list-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/apitemplate/openapi/apitemplate-list-templates-api-openapi.yml
consequence_counts:
  read: 5
  write: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: APITemplate.io Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 12
overview: 'APITemplate.io exposes 12 API operations that an AI agent could call, of which 7 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 7 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: APITemplate.io
provider_slug: apitemplate
slug: apitemplate-agentic-access
source_filename: apitemplate-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-07'\nmethod: generated\nsource: openapi/apitemplate-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 12\n  by_action_class:\n    acting: 7\n    connected: 5\n  by_consequence:\n    write: 7\n    read: 5\n  human_in_the_loop_required: 0\noperations:\n- path: /v2/create-pdf\n  method: post\n  operationId: create-pdf\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/create-image\n  method: post\n  operationId: create-image\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/create-pdf-from-html\n  method: post\n  operationId: create-pdf-from-html\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/create-pdf-from-url\n  method: post\n  operationId: create-pdf-from-url\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/create-pdf-from-markdown\n  method: post\n  operationId:\
  \ create-pdf-from-markdown\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/list-objects\n  method: get\n  operationId: list-objects\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/delete-object\n  method: get\n  operationId: delete-object\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/account-information\n  method: get\n  operationId: account-information\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/list-templates\n  method:\
  \ get\n  operationId: list-templates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/get-template\n  method: get\n  operationId: get-template\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v2/update-template\n  method: post\n  operationId: update-template\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v2/merge-pdfs\n  method: post\n  operationId: merge-pdfs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/apitemplate/agentic-access/apitemplate-agentic-access.yml
summary_line: 12 operations · 7 acting
tags:
- Document Generation
- PDF
- Image
- Templates
- Jinja2
---
