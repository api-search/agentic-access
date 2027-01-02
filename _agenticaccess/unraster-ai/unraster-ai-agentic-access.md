---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 7
api_specs:
- filename: unraster-ai-account-api-openapi.yml
  format: yaml
  label: Unraster Account API
  slug: unraster-ai-account-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unraster-ai/openapi/unraster-ai-account-api-openapi.yml
- filename: unraster-ai-batches-api-openapi.yml
  format: yaml
  label: Unraster Batches API
  slug: unraster-ai-batches-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unraster-ai/openapi/unraster-ai-batches-api-openapi.yml
- filename: unraster-ai-conversions-api-openapi.yml
  format: yaml
  label: Unraster Conversions API
  slug: unraster-ai-conversions-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unraster-ai/openapi/unraster-ai-conversions-api-openapi.yml
- filename: unraster-ai-decks-api-openapi.yml
  format: yaml
  label: Unraster Decks API
  slug: unraster-ai-decks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unraster-ai/openapi/unraster-ai-decks-api-openapi.yml
- filename: unraster-ai-jobs-api-openapi.yml
  format: yaml
  label: Unraster Jobs API
  slug: unraster-ai-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/unraster-ai/openapi/unraster-ai-jobs-api-openapi.yml
consequence_counts:
  read: 7
  safety-critical: 1
  write: 5
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Unraster Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/conversions/{id}
operation_count: 13
overview: 'Unraster exposes 13 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read, 5 write, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Unraster
provider_slug: unraster-ai
slug: unraster-ai-agentic-access
source_filename: unraster-ai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/unraster-ai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 13\n  by_action_class:\n    acting: 6\n    connected: 7\n  by_consequence:\n    write: 5\n    read: 7\n    safety-critical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/convert\n  method: post\n  operationId: convertImage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/jobs\n  method: get\n  operationId: listJobs\n  x-agentic-access:\n    action-class: connected\n\
  \    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{id}\n  method: get\n  operationId: getJob\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/jobs/{id}\n  method: delete\n  operationId: deleteOrCancelJob\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/conversions/quote\n  method: get\n  operationId: getQuote\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conversions\n  method: get\n  operationId: listConversions\n  x-agentic-access:\n    action-class: connected\n    consequence:\
  \ read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conversions\n  method: post\n  operationId: createConversion\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/conversions/{id}\n  method: get\n  operationId: getConversion\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/conversions/{id}\n  method: delete\n  operationId: deleteConversion\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop:\
  \ required\n    audit: required\n- path: /v1/decks\n  method: post\n  operationId: createPdfDeck\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/decks/{id}\n  method: get\n  operationId: getPdfDeck\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batches\n  method: post\n  operationId: createBatch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/batches/{id}\n  method: get\n  operationId: getBatch\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/unraster-ai/agentic-access/unraster-ai-agentic-access.yml
summary_line: 13 operations · 6 acting · 1 human-in-the-loop
tags:
- Company
- Image Conversion
- PowerPoint
- SVG
- Document Conversion
- Artificial Intelligence
- MCP
- Presentations
- Vectorization
---
