---
acting_count: 4
action_class_counts:
  acting: 4
  connected: 10
api_specs:
- filename: starwell-dev-answer-api-openapi.yml
  format: yaml
  label: Starwell Answer API
  slug: starwell-dev-answer-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starwell-dev/openapi/starwell-dev-answer-api-openapi.yml
- filename: starwell-dev-catalog-api-openapi.yml
  format: yaml
  label: Starwell Catalog API
  slug: starwell-dev-catalog-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starwell-dev/openapi/starwell-dev-catalog-api-openapi.yml
- filename: starwell-dev-mcp-api-openapi.yml
  format: yaml
  label: Starwell MCP API
  slug: starwell-dev-mcp-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starwell-dev/openapi/starwell-dev-mcp-api-openapi.yml
- filename: starwell-dev-monitors-api-openapi.yml
  format: yaml
  label: Starwell Monitors API
  slug: starwell-dev-monitors-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starwell-dev/openapi/starwell-dev-monitors-api-openapi.yml
- filename: starwell-dev-sources-api-openapi.yml
  format: yaml
  label: Starwell Sources API
  slug: starwell-dev-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starwell-dev/openapi/starwell-dev-sources-api-openapi.yml
- filename: starwell-dev-starwell-api-api-openapi.yml
  format: yaml
  label: Starwell Starwell API
  slug: starwell-dev-starwell-api-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/starwell-dev/openapi/starwell-dev-starwell-api-api-openapi.yml
consequence_counts:
  read: 10
  write: 4
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Starwell Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Starwell exposes 14 API operations that an AI agent could call, of which 4 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 10 read and 4 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Starwell
provider_slug: starwell-dev
slug: starwell-dev-agentic-access
source_filename: starwell-dev-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-25'\nmethod: generated\nsource: openapi/starwell-dev-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 10\n    acting: 4\n  by_consequence:\n    read: 10\n    write: 4\n  human_in_the_loop_required: 0\noperations:\n- path: /v1\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/catalog\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n \
  \   subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources/{source}/datasets\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources/{source}/datasets/{datasetId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources/{source}/series/{seriesId}\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources/{source}/series/{seriesId}/observations\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources/{source}/series/{seriesId}/revisions\n  method: get\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources/{source}/series/{seriesId}/stats\n  method: get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/answer\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/monitors\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/monitors\n  method:\
  \ get\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/monitors/{id}\n  method: delete\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /mcp\n  method: post\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n"
source_yaml_url: https://artifacts.apis.io/starwell-dev/agentic-access/starwell-dev-agentic-access.yml
summary_line: 14 operations · 4 acting
tags:
- Data
- Artificial Intelligence
- Statistics
- Open Data
---
