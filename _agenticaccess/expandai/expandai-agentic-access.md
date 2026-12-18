---
acting_count: 3
action_class_counts:
  acting: 3
  connected: 8
api_specs:
- filename: expandai-extract-api-openapi.yml
  format: yaml
  label: Expand Extract API
  slug: expandai-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/expandai/openapi/expandai-extract-api-openapi.yml
- filename: expandai-fetch-api-openapi.yml
  format: yaml
  label: Expand Fetch API
  slug: expandai-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/expandai/openapi/expandai-fetch-api-openapi.yml
- filename: expandai-search-api-openapi.yml
  format: yaml
  label: Expand Search API
  slug: expandai-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/expandai/openapi/expandai-search-api-openapi.yml
- filename: expandai-snapshots-api-openapi.yml
  format: yaml
  label: Expand Snapshots API
  slug: expandai-snapshots-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/expandai/openapi/expandai-snapshots-api-openapi.yml
consequence_counts:
  read: 8
  write: 3
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Expand Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 11
overview: 'Expand exposes 11 API operations that an AI agent could call, of which 3 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 3 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Expand
provider_slug: expandai
slug: expandai-agentic-access
source_filename: expandai-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-16'\nmethod: generated\nsource: openapi/expandai-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 11\n  by_action_class:\n    connected: 8\n    acting: 3\n  by_consequence:\n    read: 8\n    write: 3\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/fetch\n  method: post\n  operationId: fetch.fetch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fetch/json\n  method: post\n  operationId: fetch.fetchJson\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fetch/batched\n  method: post\n  operationId:\
  \ fetch.batched\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fetch/batched/{id}\n  method: get\n  operationId: fetch.getBatched\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/fetch/batched/{id}/cancel\n  method: post\n  operationId: fetch.cancelBatched\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search\n  method: post\n  operationId: search.search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search/{searchId}\n\
  \  method: get\n  operationId: search.getSearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/extract\n  method: post\n  operationId: extract.extract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/snapshots/{snapshotId}/highlights\n  method: post\n  operationId: snapshots.highlights\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/public/snapshots/{snapshotId}\n  method: get\n  operationId: publicSnapshots.getCatalog\n\
  \  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/public/snapshots/{snapshotId}/network\n  method: get\n  operationId: publicSnapshots.getNetwork\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/expandai/agentic-access/expandai-agentic-access.yml
summary_line: 11 operations · 3 acting
tags:
- Company
- Artificial Intelligence
- AI Agents
- Web Scraping
- Web Crawling
- Markdown
- Search
- MCP
- Browser Automation
---
