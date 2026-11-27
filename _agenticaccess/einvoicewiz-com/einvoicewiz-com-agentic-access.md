---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 2
api_specs:
- filename: einvoicewiz-com-facturx-api-openapi.yml
  format: yaml
  label: einvoicewiz Facturx API
  slug: einvoicewiz-com-facturx-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/einvoicewiz-com/openapi/einvoicewiz-com-facturx-api-openapi.yml
- filename: einvoicewiz-com-generate-api-openapi.yml
  format: yaml
  label: einvoicewiz Generate API
  slug: einvoicewiz-com-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/einvoicewiz-com/openapi/einvoicewiz-com-generate-api-openapi.yml
- filename: einvoicewiz-com-me-api-openapi.yml
  format: yaml
  label: einvoicewiz Me API
  slug: einvoicewiz-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/einvoicewiz-com/openapi/einvoicewiz-com-me-api-openapi.yml
- filename: einvoicewiz-com-signup-api-openapi.yml
  format: yaml
  label: einvoicewiz Signup API
  slug: einvoicewiz-com-signup-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/einvoicewiz-com/openapi/einvoicewiz-com-signup-api-openapi.yml
- filename: einvoicewiz-com-validate-api-openapi.yml
  format: yaml
  label: einvoicewiz Validate API
  slug: einvoicewiz-com-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/einvoicewiz-com/openapi/einvoicewiz-com-validate-api-openapi.yml
- filename: einvoicewiz-com-verify-api-openapi.yml
  format: yaml
  label: einvoicewiz Verify API
  slug: einvoicewiz-com-verify-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/einvoicewiz-com/openapi/einvoicewiz-com-verify-api-openapi.yml
consequence_counts:
  physical: 2
  read: 2
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: einvoicewiz Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/facturx
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/generate
operation_count: 7
overview: 'einvoicewiz exposes 7 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 3 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: einvoicewiz
provider_slug: einvoicewiz-com
slug: einvoicewiz-com-agentic-access
source_filename: einvoicewiz-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-06'\nmethod: generated\nsource: openapi/einvoicewiz-com-openapi.json\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 5\n    connected: 2\n  by_consequence:\n    write: 3\n    read: 2\n    physical: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/signup\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/me\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n\
  \      max-ttl: 3600\n    audit: none\n- path: /v1/generate\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/facturx\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/validate\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop:\
  \ conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/verify/{id}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/verify\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/einvoicewiz-com/agentic-access/einvoicewiz-com-agentic-access.yml
summary_line: 7 operations · 5 acting
tags:
- Invoicing
- e-invoice
- Conversion
- European
- Compliance
- Fintech
---
