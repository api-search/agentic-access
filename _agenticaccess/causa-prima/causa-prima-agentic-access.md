---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 5
api_specs:
- filename: causa-prima-invoices-api-openapi.yml
  format: yaml
  label: Causa Prima Invoices API
  slug: causa-prima-invoices-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/causa-prima/openapi/causa-prima-invoices-api-openapi.yml
- filename: causa-prima-jurisdictions-api-openapi.yml
  format: yaml
  label: Causa Prima Jurisdictions API
  slug: causa-prima-jurisdictions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/causa-prima/openapi/causa-prima-jurisdictions-api-openapi.yml
- filename: causa-prima-scribo-api-openapi.yml
  format: yaml
  label: Causa Prima Scribo API
  slug: causa-prima-scribo-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/causa-prima/openapi/causa-prima-scribo-api-openapi.yml
consequence_counts:
  physical: 1
  read: 5
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Causa Prima Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/v1/invoices
operation_count: 8
overview: 'Causa Prima exposes 8 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read, 2 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Causa Prima
provider_slug: causa-prima
slug: causa-prima-agentic-access
source_filename: causa-prima-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/causa-prima-invoices-api-openapi.yml, openapi/causa-prima-jurisdictions-api-openapi.yml,\n  openapi/causa-prima-scribo-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 3\n    connected: 5\n  by_consequence:\n    physical: 1\n    read: 5\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /api/v1/invoices\n  method: post\n  operationId: postApiV1Invoices\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n\
  \      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/invoices/{id}\n  method: get\n  operationId: getApiV1InvoicesById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/invoices/{id}/download\n  method: get\n  operationId: getApiV1InvoicesByIdDownload\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/jurisdictions\n  method: get\n  operationId: getApiV1Jurisdictions\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/scribo/email-verifications\n  method: post\n  operationId: postApiV1ScriboEmailVerifications\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n\
  \      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/scribo/email-verifications/{id}/redeem\n  method: post\n  operationId: postApiV1ScriboEmailVerificationsByIdRedeem\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/v1/scribo/email-verifications/{id}\n  method: get\n  operationId: getApiV1ScriboEmailVerificationsById\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/v1/scribo/email-verifications/{id}/events\n  method: get\n  operationId: getApiV1ScriboEmailVerificationsByIdEvents\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/causa-prima/agentic-access/causa-prima-agentic-access.yml
summary_line: 8 operations · 3 acting
tags:
- Company
- Artificial Intelligence
- Fintech
- E-Invoicing
- Invoicing
- Payments
- Compliance
- Germany
- EN 16931
- Agents
- MCP
---
