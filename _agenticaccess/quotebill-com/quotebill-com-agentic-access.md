---
acting_count: 1
action_class_counts:
  acting: 1
  connected: 6
api_specs:
- filename: quotebill-com-account-api-openapi.yml
  format: yaml
  label: QuoteBill Account API
  slug: quotebill-com-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotebill-com/openapi/quotebill-com-account-api-openapi.yml
- filename: quotebill-com-calculation-api-openapi.yml
  format: yaml
  label: QuoteBill Calculation API
  slug: quotebill-com-calculation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotebill-com/openapi/quotebill-com-calculation-api-openapi.yml
- filename: quotebill-com-catalogue-api-openapi.yml
  format: yaml
  label: QuoteBill Catalogue API
  slug: quotebill-com-catalogue-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotebill-com/openapi/quotebill-com-catalogue-api-openapi.yml
- filename: quotebill-com-documents-api-openapi.yml
  format: yaml
  label: QuoteBill Documents API
  slug: quotebill-com-documents-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/quotebill-com/openapi/quotebill-com-documents-api-openapi.yml
consequence_counts:
  read: 6
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: QuoteBill Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'QuoteBill exposes 7 API operations that an AI agent could call, of which 1 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 1 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: QuoteBill
provider_slug: quotebill-com
slug: quotebill-com-agentic-access
source_filename: quotebill-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-22'\nmethod: generated\nsource: openapi/quotebill-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 6\n    acting: 1\n  by_consequence:\n    read: 6\n    write: 1\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/ping\n  method: get\n  operationId: ping\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/templates\n  method: get\n  operationId: listTemplates\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents\n  method: get\n  operationId: listDocuments\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/documents\n  method: post\n  operationId: createDocument\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/documents/{id}\n  method: get\n  operationId: getDocument\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/calculate\n  method: post\n  operationId: calculate\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/countries\n  method: get\n  operationId: listCountries\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/quotebill-com/agentic-access/quotebill-com-agentic-access.yml
summary_line: 7 operations · 1 acting
tags:
- Invoicing
- Quotations
- Templates
- Freelancers
- Accountants
---
