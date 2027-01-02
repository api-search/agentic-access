---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 2
api_specs:
- filename: megalodon-group-company-pairs-sample-json-api-openapi.yml
  format: yaml
  label: Pairdock Company Pairs.sample.json API
  slug: megalodon-group-company-pairs-sample-json-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/megalodon-group/openapi/megalodon-group-company-pairs-sample-json-api-openapi.yml
- filename: megalodon-group-crm-api-openapi.yml
  format: yaml
  label: Pairdock CRM API
  slug: megalodon-group-crm-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/megalodon-group/openapi/megalodon-group-crm-api-openapi.yml
- filename: megalodon-group-markdown-api-openapi.yml
  format: yaml
  label: Pairdock Markdown API
  slug: megalodon-group-markdown-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/megalodon-group/openapi/megalodon-group-markdown-api-openapi.yml
- filename: megalodon-group-memory-api-openapi.yml
  format: yaml
  label: Pairdock Memory API
  slug: megalodon-group-memory-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/megalodon-group/openapi/megalodon-group-memory-api-openapi.yml
- filename: megalodon-group-transcription-api-openapi.yml
  format: yaml
  label: Pairdock Transcription API
  slug: megalodon-group-transcription-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/megalodon-group/openapi/megalodon-group-transcription-api-openapi.yml
consequence_counts:
  read: 2
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Pairdock Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 6
overview: 'Pairdock exposes 6 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 2 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pairdock
provider_slug: megalodon-group
slug: megalodon-group-agentic-access
source_filename: megalodon-group-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-23'\nmethod: generated\nsource: openapi/megalodon-group-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 6\n  by_action_class:\n    acting: 4\n    connected: 2\n  by_consequence:\n    write: 4\n    read: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/scrape\n  method: post\n  operationId: scrapePage\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/memory\n  method: post\n  operationId: agentMemory\n  x-agentic-access:\n    action-class: acting\n    consequence:\
  \ write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/transcribe\n  method: post\n  operationId: transcribeAudio\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/report\n  method: post\n  operationId: compareCompanies\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/company-pairs\n  method: get\n  operationId: getCompanyPairs\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /company-pairs.sample.json\n  method: get\n  operationId: sampleCompanyPairs\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/megalodon-group/agentic-access/megalodon-group-agentic-access.yml
summary_line: 6 operations · 4 acting
tags:
- Company
- CRM
- Deduplication
- Entity Resolution
- Web Scraping
- Agent Memory
- Transcription
- MCP
- A2A
- x402
- Agent-Native
---
