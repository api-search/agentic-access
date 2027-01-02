---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 5
api_specs:
- filename: extracthub-io-batch-api-openapi.yml
  format: yaml
  label: ExtractHub Batch API
  slug: extracthub-io-batch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracthub-io/openapi/extracthub-io-batch-api-openapi.yml
- filename: extracthub-io-extractor-api-openapi.yml
  format: yaml
  label: ExtractHub Extractor API
  slug: extracthub-io-extractor-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracthub-io/openapi/extracthub-io-extractor-api-openapi.yml
- filename: extracthub-io-jobs-api-openapi.yml
  format: yaml
  label: ExtractHub Jobs API
  slug: extracthub-io-jobs-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/extracthub-io/openapi/extracthub-io-jobs-api-openapi.yml
consequence_counts:
  read: 5
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ExtractHub Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 9
overview: 'ExtractHub exposes 9 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 5 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ExtractHub
provider_slug: extracthub-io
slug: extracthub-io-agentic-access
source_filename: extracthub-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/extracthub-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 9\n  by_action_class:\n    connected: 5\n    acting: 4\n  by_consequence:\n    read: 5\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /api/extractor/extract\n  method: get\n  operationId: 1-extractor-get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/extractor/extract\n  method: post\n  operationId: 2-extractor-post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/extractor/batch\n  method: post\n  operationId: 3-batch-create\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/extractor/batch/{id}\n  method: get\n  operationId: 4-batch-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/extractor/batch/{id}/results\n  method: get\n  operationId: 5-batch-results\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/extractor/batch/{id}/cancel\n  method: post\n  operationId:\
  \ 6-batch-cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /api/extractor/jobs/{id}\n  method: get\n  operationId: 7-job-status\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/extractor/jobs/{id}/result\n  method: get\n  operationId: 8-job-result\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /api/extractor/jobs/{id}/cancel\n  method: post\n  operationId: 9-job-cancel\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n\
  \      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/extracthub-io/agentic-access/extracthub-io-agentic-access.yml
summary_line: 9 operations · 4 acting
tags:
- Company
- Web Scraping
- Data Extraction
- MCP
- AI Agents
- Structured Data
- Batch Processing
---
