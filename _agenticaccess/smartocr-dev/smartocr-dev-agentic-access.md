---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 2
api_specs:
- filename: smartocr-dev-extract-api-openapi.yml
  format: yaml
  label: Smart OCR Extract API
  slug: smartocr-dev-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartocr-dev/openapi/smartocr-dev-extract-api-openapi.yml
- filename: smartocr-dev-extract-async-api-openapi.yml
  format: yaml
  label: Smart OCR Extract Async API
  slug: smartocr-dev-extract-async-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartocr-dev/openapi/smartocr-dev-extract-async-api-openapi.yml
- filename: smartocr-dev-extract-table-api-openapi.yml
  format: yaml
  label: Smart OCR Extract Table API
  slug: smartocr-dev-extract-table-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartocr-dev/openapi/smartocr-dev-extract-table-api-openapi.yml
- filename: smartocr-dev-job-api-openapi.yml
  format: yaml
  label: Smart OCR Job API
  slug: smartocr-dev-job-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartocr-dev/openapi/smartocr-dev-job-api-openapi.yml
- filename: smartocr-dev-mcp-api-openapi.yml
  format: yaml
  label: Smart OCR MCP API
  slug: smartocr-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/smartocr-dev/openapi/smartocr-dev-mcp-api-openapi.yml
consequence_counts:
  physical: 2
  read: 2
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Smart OCR Agentic Access
name_suffix: Agentic Access
notable_actions:
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/extract-async
- action_class: acting
  consequence: physical
  human_in_the_loop: conditional
  method: POST
  path: /v1/extract-table
operation_count: 6
overview: 'Smart OCR exposes 6 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read, 2 write, and 2 physical.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Smart OCR
provider_slug: smartocr-dev
slug: smartocr-dev-agentic-access
source_filename: smartocr-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/smartocr-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 4\n    connected: 2\n  by_consequence:\n    write: 2\n    physical: 2\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/extract\n  method: post\n  operationId: extractDocumentJson\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/extract-async\n  method: post\n  operationId: extractDocumentJsonAsync\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/job/{id}\n  method: get\n  operationId: getAsyncJobStatus\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/extract-table\n  method: post\n  operationId: extractDocumentTable\n  x-agentic-access:\n    action-class: acting\n    consequence: physical\n    subject: required\n    audience: null\n    token:\n      max-ttl: 300\n      exchange: true\n      purpose-required: true\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: get\n  operationId: getMcpServerInfo\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /mcp\n  method: post\n  operationId: invokeMcpJsonRpc\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/smartocr-dev/agentic-access/smartocr-dev-agentic-access.yml
summary_line: 6 operations · 4 acting
tags:
- Company
- OCR
- Document Extraction
- Invoices
- Receipts
- PDF
- JSON
- MCP
- Artificial Intelligence
---
