---
acting_count: 2
action_class_counts:
  acting: 2
  connected: 6
api_specs:
- filename: rasterly-dev-keys-api-openapi.yml
  format: yaml
  label: Rasterly Keys API
  slug: rasterly-dev-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rasterly-dev/openapi/rasterly-dev-keys-api-openapi.yml
- filename: rasterly-dev-provenance-api-openapi.yml
  format: yaml
  label: Rasterly Provenance API
  slug: rasterly-dev-provenance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rasterly-dev/openapi/rasterly-dev-provenance-api-openapi.yml
- filename: rasterly-dev-render-api-openapi.yml
  format: yaml
  label: Rasterly Render API
  slug: rasterly-dev-render-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/rasterly-dev/openapi/rasterly-dev-render-api-openapi.yml
consequence_counts:
  read: 6
  write: 2
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Rasterly Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'Rasterly exposes 8 API operations that an AI agent could call, of which 2 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 6 read and 2 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Rasterly
provider_slug: rasterly-dev
slug: rasterly-dev-agentic-access
source_filename: rasterly-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/rasterly-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    connected: 6\n    acting: 2\n  by_consequence:\n    read: 6\n    write: 2\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/screenshot\n  method: get\n  operationId: screenshot\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/pdf\n  method: get\n  operationId: pdf\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/read\n  method: get\n  operationId: read\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/extract\n  method: get\n  operationId: extract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/crawl\n  method: get\n  operationId: crawl\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/batch\n  method: post\n  operationId: batch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/keys\n  method: post\n  operationId: createKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/verify\n  method: get\n  operationId: verify\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/rasterly-dev/agentic-access/rasterly-dev-agentic-access.yml
summary_line: 8 operations · 2 acting
tags:
- Company
- Screenshots
- PDF Generation
- Web Scraping
- Markdown
- AI Agents
- Web Crawling
- Data Extraction
---
