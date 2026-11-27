---
acting_count: 6
action_class_counts:
  acting: 6
  connected: 8
api_specs:
- filename: linkup-so-credits-api-openapi.yml
  format: yaml
  label: Linkup Credits API
  slug: linkup-so-credits-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkup-so/openapi/linkup-so-credits-api-openapi.yml
- filename: linkup-so-fetch-api-openapi.yml
  format: yaml
  label: Linkup Fetch API
  slug: linkup-so-fetch-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkup-so/openapi/linkup-so-fetch-api-openapi.yml
- filename: linkup-so-research-api-openapi.yml
  format: yaml
  label: Linkup Research API
  slug: linkup-so-research-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkup-so/openapi/linkup-so-research-api-openapi.yml
- filename: linkup-so-search-api-openapi.yml
  format: yaml
  label: Linkup Search API
  slug: linkup-so-search-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkup-so/openapi/linkup-so-search-api-openapi.yml
- filename: linkup-so-extract-api-openapi.yml
  format: yaml
  label: Linkup Extract API
  slug: linkup-so-extract-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkup-so/openapi/linkup-so-extract-api-openapi.yml
- filename: linkup-so-responses-api-openapi.yml
  format: yaml
  label: Linkup Responses API
  slug: linkup-so-responses-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkup-so/openapi/linkup-so-responses-api-openapi.yml
- filename: linkup-so-rewind-api-openapi.yml
  format: yaml
  label: Linkup Rewind API
  slug: linkup-so-rewind-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkup-so/openapi/linkup-so-rewind-api-openapi.yml
- filename: linkup-so-tasks-api-openapi.yml
  format: yaml
  label: Linkup Tasks API
  slug: linkup-so-tasks-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/linkup-so/openapi/linkup-so-tasks-api-openapi.yml
consequence_counts:
  read: 8
  write: 6
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Linkup Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 14
overview: 'Linkup exposes 14 API operations that an AI agent could call, of which 6 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 8 read and 6 write.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Linkup
provider_slug: linkup-so
slug: linkup-so-agentic-access
source_filename: linkup-so-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-11-10'\nmethod: generated\nsource: openapi/linkup-so-credits-api-openapi.yml, openapi/linkup-so-extract-api-openapi.yml,\n  openapi/linkup-so-fetch-api-openapi.yml, openapi/linkup-so-research-api-openapi.yml, openapi/linkup-so-responses-api-openapi.yml,\n  openapi/linkup-so-rewind-api-openapi.yml, openapi/linkup-so-search-api-openapi.yml, openapi/linkup-so-tasks-api-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 14\n  by_action_class:\n    connected: 8\n    acting: 6\n  by_consequence:\n    read: 8\n    write: 6\n  human_in_the_loop_required: 0\noperations:\n- path: /credits/balance\n  method: get\n  operationId: getCreditsBalance\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject:\
  \ optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/extract\n  method: post\n  operationId: createExtract\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/extract\n  method: get\n  operationId: listExtract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/extract/{id}\n  method: get\n  operationId: getExtract\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /fetch\n  method: post\n  operationId: fetch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl:\
  \ 3600\n    audit: none\n- path: /research\n  method: post\n  operationId: createResearch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /research/{id}\n  method: get\n  operationId: getResearch\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/responses\n  method: post\n  operationId: responses\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rewind/search\n  method: post\n  operationId: rewindSearch\n  x-agentic-access:\n\
  \    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/rewind/fetch\n  method: post\n  operationId: rewindFetch\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n      max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /search\n  method: post\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks\n  method: post\n  operationId: createTasks\n  x-agentic-access:\n    action-class: acting\n    consequence: write\n    subject: required\n    audience: null\n    token:\n    \
  \  max-ttl: 900\n    escalation:\n      human-in-the-loop: conditional\n      triggers:\n      - abnormal\n      - high-value\n    audit: required\n- path: /v1/tasks\n  method: get\n  operationId: listTasks\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/tasks/{id}\n  method: get\n  operationId: getTask\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/linkup-so/agentic-access/linkup-so-agentic-access.yml
summary_line: 14 operations · 6 acting
tags:
- Artificial Intelligence
- LLM
- Web Search
- Grounding
- RAG
---
