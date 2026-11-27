---
acting_count: 5
action_class_counts:
  acting: 5
  connected: 2
api_specs:
- filename: einvoicechecker-com-detect-api-openapi.yml
  format: yaml
  label: E-Invoice Checker Detect API
  slug: einvoicechecker-com-detect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/einvoicechecker-com/openapi/einvoicechecker-com-detect-api-openapi.yml
- filename: einvoicechecker-com-fix-api-openapi.yml
  format: yaml
  label: E-Invoice Checker Fix API
  slug: einvoicechecker-com-fix-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/einvoicechecker-com/openapi/einvoicechecker-com-fix-api-openapi.yml
- filename: einvoicechecker-com-inspect-api-openapi.yml
  format: yaml
  label: E-Invoice Checker Inspect API
  slug: einvoicechecker-com-inspect-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/einvoicechecker-com/openapi/einvoicechecker-com-inspect-api-openapi.yml
- filename: einvoicechecker-com-me-api-openapi.yml
  format: yaml
  label: E-Invoice Checker Me API
  slug: einvoicechecker-com-me-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/einvoicechecker-com/openapi/einvoicechecker-com-me-api-openapi.yml
- filename: einvoicechecker-com-parse-api-openapi.yml
  format: yaml
  label: E-Invoice Checker Parse API
  slug: einvoicechecker-com-parse-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/einvoicechecker-com/openapi/einvoicechecker-com-parse-api-openapi.yml
- filename: einvoicechecker-com-render-api-openapi.yml
  format: yaml
  label: E-Invoice Checker Render API
  slug: einvoicechecker-com-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/einvoicechecker-com/openapi/einvoicechecker-com-render-api-openapi.yml
- filename: einvoicechecker-com-validate-api-openapi.yml
  format: yaml
  label: E-Invoice Checker Validate API
  slug: einvoicechecker-com-validate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/einvoicechecker-com/openapi/einvoicechecker-com-validate-api-openapi.yml
consequence_counts:
  physical: 5
  read: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: E-Invoice Checker Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/detect
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/fix
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/inspect
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/parse
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/render
operation_count: 7
overview: 'E-Invoice Checker exposes 7 API operations that an AI agent could call, of which 5 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 5 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: E-Invoice Checker
provider_slug: einvoicechecker-com
slug: einvoicechecker-com-agentic-access
source_filename: einvoicechecker-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/einvoicechecker-com-detect-api-openapi.yml, openapi/einvoicechecker-com-fix-api-openapi.yml,\n  openapi/einvoicechecker-com-inspect-api-openapi.yml, openapi/einvoicechecker-com-me-api-openapi.yml,\n  openapi/einvoicechecker-com-parse-api-openapi.yml, openapi/einvoicechecker-com-render-api-openapi.yml,\n  openapi/einvoicechecker-com-validate-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    acting: 5\n    connected: 2\n  by_consequence:\n    physical: 5\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/detect\n  method: post\n  operationId: detectInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/fix\n  method: post\n  operationId: fixInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/inspect\n  method: post\n  operationId: inspectInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      -\
  \ abnormal\n      - high-value\n    audit: required\n- path: /v1/me\n  method: get\n  operationId: getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/parse\n  method: post\n  operationId: parseInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/render\n  method: post\n  operationId: renderInvoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n\
  \      - high-value\n    audit: required\n- path: /v1/validate\n  method: post\n  operationId: validateInvoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/einvoicechecker-com/agentic-access/einvoicechecker-com-agentic-access.yml
summary_line: 7 operations · 5 acting
tags:
- Invoicing
- EU
- Validation
- Open Source
- Free
---
