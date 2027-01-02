---
acting_count: 0
action_class_counts:
  connected: 7
api_specs:
- filename: pandex-io-key-api-openapi.yml
  format: yaml
  label: Pandex Key API
  slug: pandex-io-key-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pandex-io/openapi/pandex-io-key-api-openapi.yml
- filename: pandex-io-law-api-openapi.yml
  format: yaml
  label: Pandex Law API
  slug: pandex-io-law-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pandex-io/openapi/pandex-io-law-api-openapi.yml
- filename: pandex-io-sources-api-openapi.yml
  format: yaml
  label: Pandex Sources API
  slug: pandex-io-sources-api
  spec_type: OpenAPI
  url: https://artifacts.apis.io/pandex-io/openapi/pandex-io-sources-api-openapi.yml
consequence_counts:
  read: 7
description: Recommended x-agentic-access execution contracts, classified heuristically from the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind audience per deployment. See research/curity/agentic-governance/.
human_in_the_loop: 0
kind: agentic-access
layout: agentic-access
method: generated
name: Pandex Agentic Access
name_suffix: Agentic Access
notable_actions: []
operation_count: 7
overview: 'Pandex exposes 7 API operations that an AI agent could call, of which 0 are state-changing ''acting'' operations. This is a recommended x-agentic-access execution contract — the scope, audience, consequence tier, short-lived token constraints, and escalation each action should carry before it is handed to an autonomous agent.


  By consequence: 7 read.


  Contracts are classified heuristically from the provider''s OpenAPI and refresh on every APIs.io network build; audience is bound per deployment. The model follows Curity''s Access Intelligence (apidays Munich 2026). Browse every provider''s agent contracts at [agentic-access.apis.io](https://apis.io/agentic-access/).'
provider_name: Pandex
provider_slug: pandex-io
slug: pandex-io-agentic-access
source_filename: pandex-io-agentic-access.yml
source_heading: Agentic Access
source_url: ''
source_yaml: "generated: '2026-12-25'\nmethod: generated\nsource: openapi/pandex-io-openapi.yml\ndescription: Recommended x-agentic-access execution contracts, classified heuristically from\n  the OpenAPI. A governance starting point for exposing this API to AI agents — review and bind\n  audience per deployment. See research/curity/agentic-governance/.\nsummary:\n  operations: 7\n  by_action_class:\n    connected: 7\n  by_consequence:\n    read: 7\n  human_in_the_loop_required: 0\noperations:\n- path: /v1/changes\n  method: post\n  operationId: get_changes\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/citations\n  method: post\n  operationId: get_citations\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/document\n  method: post\n  operationId: get_document\n  x-agentic-access:\n\
  \    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/outline\n  method: post\n  operationId: get_outline\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/search\n  method: post\n  operationId: search\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/sources\n  method: get\n  operationId: list_sources\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n- path: /v1/usage\n  method: get\n  operationId: usage\n  x-agentic-access:\n    action-class: connected\n    consequence: read\n    subject: optional\n    token:\n      max-ttl: 3600\n    audit: none\n"
source_yaml_url: https://artifacts.apis.io/pandex-io/agentic-access/pandex-io-agentic-access.yml
summary_line: 7 operations
tags:
- Legal
- Legislation
- Case Law
- Legal Research
- MCP
- AI Agents
- Open Government Data
- Compliance
---
