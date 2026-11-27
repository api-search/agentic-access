---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 3
api_specs:
- filename: netzhandwerker-de-document-api-openapi.yml
  format: yaml
  label: Netz Handwerker Document API
  slug: netzhandwerker-de-document-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netzhandwerker-de/openapi/netzhandwerker-de-document-api-openapi.yml
- filename: netzhandwerker-de-health-api-openapi.yml
  format: yaml
  label: Netz Handwerker Health API
  slug: netzhandwerker-de-health-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netzhandwerker-de/openapi/netzhandwerker-de-health-api-openapi.yml
- filename: netzhandwerker-de-ocr-api-openapi.yml
  format: yaml
  label: Netz Handwerker Ocr API
  slug: netzhandwerker-de-ocr-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netzhandwerker-de/openapi/netzhandwerker-de-ocr-api-openapi.yml
- filename: netzhandwerker-de-pricing-api-openapi.yml
  format: yaml
  label: Netz Handwerker Pricing API
  slug: netzhandwerker-de-pricing-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netzhandwerker-de/openapi/netzhandwerker-de-pricing-api-openapi.yml
- filename: netzhandwerker-de-readiness-api-openapi.yml
  format: yaml
  label: Netz Handwerker Readiness API
  slug: netzhandwerker-de-readiness-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/netzhandwerker-de/openapi/netzhandwerker-de-readiness-api-openapi.yml
consequence_counts:
  physical: 1
  read: 3
  write: 1
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Netz Handwerker Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /ocr
operation_count: 5
overview: 'Netz Handwerker exposes 5 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 3 read, 1 write, and 1 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Netz Handwerker
provider_slug: netzhandwerker-de
slug: netzhandwerker-de-agentic-access
source_filename: netzhandwerker-de-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-19'\nmethod: generated\nsource: openapi/netzhandwerker-de-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 5\n  by_action_class:\n    acting: 2\n    connected: 3\n  by_consequence:\n    write: 1\n    physical: 1\n    read: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /document\n  method: post\n  operationId: extract_document\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /ocr\n  method: post\n  operationId: ocr_read\n  x-agentic-access:\n    action-class: acting\n\
  \    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /health\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /readiness\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /pricing\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/netzhandwerker-de/agentic-access/netzhandwerker-de-agentic-access.yml
summary_line: 5 operations · 2 acting
tags:
- Company
- IT
- Software Development
- AI Automation
- Sensor Solutions
---
