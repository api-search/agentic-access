---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 4
api_specs:
- filename: chessdrive-io-balance-api-openapi.yml
  format: yaml
  label: ChessDrive Balance API
  slug: chessdrive-io-balance-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessdrive-io/openapi/chessdrive-io-balance-api-openapi.yml
- filename: chessdrive-io-embed-api-openapi.yml
  format: yaml
  label: ChessDrive Embed API
  slug: chessdrive-io-embed-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessdrive-io/openapi/chessdrive-io-embed-api-openapi.yml
- filename: chessdrive-io-engine-api-openapi.yml
  format: yaml
  label: ChessDrive Engine API
  slug: chessdrive-io-engine-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessdrive-io/openapi/chessdrive-io-engine-api-openapi.yml
- filename: chessdrive-io-generate-api-openapi.yml
  format: yaml
  label: ChessDrive Generate API
  slug: chessdrive-io-generate-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessdrive-io/openapi/chessdrive-io-generate-api-openapi.yml
- filename: chessdrive-io-models-api-openapi.yml
  format: yaml
  label: ChessDrive Models API
  slug: chessdrive-io-models-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessdrive-io/openapi/chessdrive-io-models-api-openapi.yml
- filename: chessdrive-io-search-api-openapi.yml
  format: yaml
  label: ChessDrive Search API
  slug: chessdrive-io-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessdrive-io/openapi/chessdrive-io-search-api-openapi.yml
- filename: chessdrive-io-study-keys-api-openapi.yml
  format: yaml
  label: ChessDrive Study keys API
  slug: chessdrive-io-study-keys-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessdrive-io/openapi/chessdrive-io-study-keys-api-openapi.yml
- filename: chessdrive-io-usage-api-openapi.yml
  format: yaml
  label: ChessDrive Usage API
  slug: chessdrive-io-usage-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/chessdrive-io/openapi/chessdrive-io-usage-api-openapi.yml
consequence_counts:
  read: 4
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: ChessDrive Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 8
overview: 'ChessDrive exposes 8 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 4 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: ChessDrive
provider_slug: chessdrive-io
slug: chessdrive-io-agentic-access
source_filename: chessdrive-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-24'\nmethod: generated\nsource: openapi/chessdrive-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 8\n  by_action_class:\n    acting: 4\n    connected: 4\n  by_consequence:\n    write: 4\n    read: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/generate\n  method: post\n  operationId: generate\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/embed\n  method: post\n  operationId: embed\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n\
  \    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/search\n  method: post\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/engine\n  method: post\n  operationId: engine\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/models\n  method: get\n  operationId: listModels\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId:\
  \ getUsage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/balance\n  method: get\n  operationId: getBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/study_keys\n  method: post\n  operationId: createStudyKey\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/chessdrive-io/agentic-access/chessdrive-io-agentic-access.yml
summary_line: 8 operations · 4 acting
tags:
- Company
- Chess
- Artificial Intelligence
- LLM
- Embeddings
- Game Analysis
- MCP
- Developer Tools
---
