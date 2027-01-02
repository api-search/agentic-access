---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 7
api_specs:
- filename: pdfshift-account-api-openapi.yml
  format: yaml
  label: PDFShift Account API
  slug: pdfshift-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-account-api-openapi.yml
- filename: pdfshift-convert-api-openapi.yml
  format: yaml
  label: PDFShift Convert API
  slug: pdfshift-convert-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-convert-api-openapi.yml
- filename: pdfshift-credits-api-openapi.yml
  format: yaml
  label: PDFShift Credits API
  slug: pdfshift-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-credits-api-openapi.yml
- filename: pdfshift-details-api-openapi.yml
  format: yaml
  label: PDFShift Details API
  slug: pdfshift-details-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-details-api-openapi.yml
- filename: pdfshift-invoices-api-openapi.yml
  format: yaml
  label: PDFShift Invoices API
  slug: pdfshift-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-invoices-api-openapi.yml
- filename: pdfshift-logs-api-openapi.yml
  format: yaml
  label: PDFShift Logs API
  slug: pdfshift-logs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-logs-api-openapi.yml
- filename: pdfshift-templates-api-openapi.yml
  format: yaml
  label: PDFShift Templates API
  slug: pdfshift-templates-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-templates-api-openapi.yml
- filename: pdfshift-usage-api-openapi.yml
  format: yaml
  label: PDFShift Usage API
  slug: pdfshift-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-usage-api-openapi.yml
- filename: pdfshift-api-keys-api-openapi.yml
  format: yaml
  label: PDFShift API Keys API
  slug: pdfshift-api-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-api-keys-api-openapi.yml
- filename: pdfshift-pricing-api-openapi.yml
  format: yaml
  label: PDFShift Pricing API
  slug: pdfshift-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pdfshift/openapi/pdfshift-pricing-api-openapi.yml
consequence_counts:
  read: 7
  write: 8
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: PDFShift Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 15
overview: 'PDFShift exposes 15 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read and 8 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: PDFShift
provider_slug: pdfshift
slug: pdfshift-agentic-access
source_filename: pdfshift-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-07-15'\nmethod: generated\nsource: openapi/pdfshift-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 15\n  by_action_class:\n    connected: 7\n    acting: 8\n  by_consequence:\n    read: 7\n    write: 8\n  human_in_the_loop_required: 0\noperations:\n- path: /account\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /credits/usage\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /invoices\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n\
  \    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /convert/pdf\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /convert/png\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /convert/jpeg\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /convert/webp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /logs\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /logs/{request_id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject:\
  \ required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{slug}.html\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /templates/{slug}\n  method: put\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /templates/{slug}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n\
  \    audit: required\n- path: /templates/{slug}.{ext}\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/pdfshift/agentic-access/pdfshift-agentic-access.yml
summary_line: 15 operations · 8 acting
tags:
- PDF
- HTML to PDF
- Document Conversion
- Screenshots
- Chromium
- REST API
---
