---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 3
api_specs:
- filename: invowerk-dev-account-api-openapi.yml
  format: yaml
  label: invowerk Account API
  slug: invowerk-dev-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invowerk-dev/openapi/invowerk-dev-account-api-openapi.yml
- filename: invowerk-dev-generation-api-openapi.yml
  format: yaml
  label: invowerk Generation API
  slug: invowerk-dev-generation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invowerk-dev/openapi/invowerk-dev-generation-api-openapi.yml
- filename: invowerk-dev-rendering-api-openapi.yml
  format: yaml
  label: invowerk Rendering API
  slug: invowerk-dev-rendering-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invowerk-dev/openapi/invowerk-dev-rendering-api-openapi.yml
- filename: invowerk-dev-rules-api-openapi.yml
  format: yaml
  label: invowerk Rules API
  slug: invowerk-dev-rules-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invowerk-dev/openapi/invowerk-dev-rules-api-openapi.yml
- filename: invowerk-dev-transform-api-openapi.yml
  format: yaml
  label: invowerk Transform API
  slug: invowerk-dev-transform-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invowerk-dev/openapi/invowerk-dev-transform-api-openapi.yml
- filename: invowerk-dev-validation-api-openapi.yml
  format: yaml
  label: invowerk Validation API
  slug: invowerk-dev-validation-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/invowerk-dev/openapi/invowerk-dev-validation-api-openapi.yml
consequence_counts:
  physical: 4
  read: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: invowerk Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/convert
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/generate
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
overview: 'invowerk exposes 7 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read and 4 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: invowerk
provider_slug: invowerk-dev
slug: invowerk-dev-agentic-access
source_filename: invowerk-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-12'\nmethod: generated\nsource: openapi/invowerk-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 3\n    acting: 4\n  by_consequence:\n    read: 3\n    physical: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/me\n  method: get\n  operationId: get_me\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/parse\n  method: post\n  operationId: parse_invoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n\
  \    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/convert\n  method: post\n  operationId: convert_invoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/generate\n  method: post\n  operationId: generate_invoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/explain\n  method: get\n  operationId: explain_codes\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/render\n  method: post\n  operationId: render_invoice\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/validate\n  method: post\n  operationId: validate_invoice\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/invowerk-dev/agentic-access/invowerk-dev-agentic-access.yml
summary_line: 7 operations · 4 acting
tags:
- Invoicing
- e-invoice
- PDF
- Germany
---
