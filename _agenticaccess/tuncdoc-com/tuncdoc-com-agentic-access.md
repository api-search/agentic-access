---
acting_count: 8
action_class_counts:
  acting: 8
  connected: 6
api_specs:
- filename: tuncdoc-com-docs-api-openapi.yml
  format: yaml
  label: Tunc Doc Docs API
  slug: tuncdoc-com-docs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuncdoc-com/openapi/tuncdoc-com-docs-api-openapi.yml
- filename: tuncdoc-com-storage-api-openapi.yml
  format: yaml
  label: Tunc Doc Storage API
  slug: tuncdoc-com-storage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuncdoc-com/openapi/tuncdoc-com-storage-api-openapi.yml
- filename: tuncdoc-com-tool-api-openapi.yml
  format: yaml
  label: Tunc Doc Tool API
  slug: tuncdoc-com-tool-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/tuncdoc-com/openapi/tuncdoc-com-tool-api-openapi.yml
consequence_counts:
  physical: 1
  read: 6
  safety-critical: 1
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 1
kind: agentic-access
layout: agentic-access
method: generated
name: Tunc Doc Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: safety-critical
  human_in_the_loop: required
  method: DELETE
  path: /v1/docs/{doc}
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /api/account/storage/checkout
operation_count: 14
overview: 'Tunc Doc exposes 14 API operations that an AI agent could call, of which 8 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read, 6 write, 1 physical, and 1 safety-critical.


  1 operation are classed safety-critical and should require human-in-the-loop approval at runtime.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Tunc Doc
provider_slug: tuncdoc-com
slug: tuncdoc-com-agentic-access
source_filename: tuncdoc-com-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/tuncdoc-com-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 6\n    acting: 8\n  by_consequence:\n    read: 6\n    write: 6\n    safety-critical: 1\n    physical: 1\n  human_in_the_loop_required: 1\noperations:\n- path: /v1/docs\n  method: get\n  operationId: getV1Docs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - orb.delete\n    - orb.read\n    - orb.write\n- path: /v1/docs\n  method: post\n  operationId: postV1Docs\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience:\
  \ null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - orb.delete\n    - orb.read\n    - orb.write\n- path: /v1/docs/{doc}\n  method: get\n  operationId: getV1DocsDoc\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - orb.delete\n    - orb.read\n    - orb.write\n- path: /v1/docs/{doc}\n  method: delete\n  operationId: deleteV1DocsDoc\n  x-agentic-access:\n    action-class: acting\n    consequence: safety-critical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 120\n      exchange: true\n      purpose-required: true\n      proof-of-possession: true\n    escalation:\n      human-in-the-loop: required\n    audit: required\n    scope:\n    - orb.delete\n    - orb.read\n    - orb.write\n- path: /v1/docs/{doc}/edit\n  method:\
  \ post\n  operationId: postV1DocsDocEdit\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - orb.delete\n    - orb.read\n    - orb.write\n- path: /v1/docs/{doc}/write\n  method: post\n  operationId: postV1DocsDocWrite\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - orb.delete\n    - orb.read\n    - orb.write\n- path: /v1/docs/{doc}/export\n  method: get\n  operationId: getV1DocsDocExport\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n    scope:\n    - orb.delete\n    - orb.read\n    - orb.write\n- path: /v1/docs/{doc}/art\n  method: post\n  operationId: postV1DocsDocArt\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - orb.delete\n    - orb.read\n    - orb.write\n- path: /v1/docs/{doc}/render\n  method: get\n  operationId: getV1DocsDocRender\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - orb.delete\n    - orb.read\n    - orb.write\n- path: /v1/docs/import\n  method: post\n  operationId: postV1DocsImport\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - orb.delete\n    - orb.read\n    - orb.write\n- path: /v1/tool\n  method: post\n  operationId: postV1Tool\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - orb.delete\n    - orb.read\n    - orb.write\n- path: /api/account/storage\n  method: get\n  operationId: getAccountStorage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - orb.delete\n    - orb.read\n    - orb.write\n- path: /api/catalog/storage\n  method: get\n  operationId: getStoragePrices\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n    scope:\n    - orb.delete\n    - orb.read\n    - orb.write\n- path: /api/account/storage/checkout\n  method: post\n  operationId: buyStorage\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n    scope:\n    - orb.delete\n    - orb.read\n    - orb.write\n"
source_yaml_url: https://artifacts.apis.io/tuncdoc-com/agentic-access/tuncdoc-com-agentic-access.yml
summary_line: 14 operations · 8 acting · 1 human-in-the-loop
tags:
- Company
- Documents
- Spreadsheets
- Presentations
- AI Agents
- MCP
- A2A
- Office Formats
---
